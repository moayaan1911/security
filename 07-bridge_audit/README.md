# Section 7 — Boss Bridge Audit

**Status:** ✅ Complete &nbsp;·&nbsp; **Days:** 23–25 &nbsp;·&nbsp; **Type:** Hands-on audit
**Goal:** Audit Boss Bridge, a centralized L1 ↔ L2 token bridge — onboarding, static analysis first, then the manual review.

← Back to [Smart Contract Security](../README.md)

---

## Day 23 — Section 7 kicked off: onboarding & how bridges work

### What I learnt

| # | Concept | One-liner |
|---|---------|-----------|
| 1 | **A bridge links two chains that cannot see each other** | L1 locks the token in a vault and emits an event; an off-chain service watches that event and mints the matching token on L2. The contracts never talk to the other chain. |
| 2 | **Deposits and withdrawals are not symmetric** | L1 → L2 is escrow, the real token sits in the vault. L2 → L1 is attestation, an approved payload releases that escrow. |
| 3 | **The signature is the authority** | `sendToL1` recovers the signer from `keccak256(message)` and only executes if that address is in `signers`, so replay protection has to come from the message itself. |
| 4 | **The event is the protocol boundary** | The `Deposit` event is the API the off-chain relayer reads, so what the vault holds and what the event says have to agree. |
| 5 | **The trust model is the audit** | The owner pauses and sets signers, and a centralized service mints on L2. The client's known issues already say the bridge is centralized, so the review is about what the code still lets through. |
| 6 | **Pause is the emergency brake, not a fix** | The owner can pause deposits and sends, which stops the bleeding but trusts the owner to pull the lever in time. |

### How the bridge moves a token

| Direction | What happens | What has to be trusted |
|---|---|---|
| **L1 → L2 (deposit)** | `depositTokensToL2` pulls the token into `L1Vault` with `safeTransferFrom` and emits `Deposit(from, l2Recipient, amount)`. The off-chain service picks the event up and mints on L2. | The vault holds what the event says, and the relayer mints exactly that. |
| **L2 → L1 (withdrawal)** | A signer signs a payload, `withdrawTokensToL1` wraps it into a message and `sendToL1` recovers the signer, then executes the call, which moves the token out of the vault. | The signer set: L1 only checks that a signer signed, not what was signed. |

The L2 half of the bridge is not in this repo, so the L1 code and the off-chain signing policy are the whole auditable surface.

### The client repo & onboarding

- Cloned the client repo into [`boss-bridge/`](boss-bridge/)
- **Commit:** the client README lists `07af21653ab3e8a8362bf5f63eb058047f562375`, but that hash is outdated, so I worked from `main` instead (HEAD `d59479c`) and cut a new branch from there:

```bash
git switch -c audit-by-ayaan        # new branch straight off main
```

> The commit hash being stale is the same situation as Sections 4, 5 and 6. What matters is that the branch is cut from a known commit and the whole review stays on it.

- **Scope:** `src/L1BossBridge.sol`, `src/L1Token.sol`, `src/L1Vault.sol` and `src/TokenFactory.sol`, solc `0.8.20`
- **Deployment targets:** `L1BossBridge`, `L1Token`, `L1Vault` and `TokenFactory` on Ethereum Mainnet, `TokenFactory` also on ZKSync Era
- **Roles:** the owner (pause and unpause, set signers), the signers (authorise a token movement from L2 to L1), the vault (holds the tokens, owned by the bridge), and users (call `depositTokensToL2` for L1 → L2)
- **Known issues, so not findings:** the bridge is centralized, some zero address and input checks are skipped on purpose, magic numbers are literals, and `deployToken` is assumed to always receive a real `L1Token` copy. Weird ERC20s are explicitly out of scope
- Copied the [`templates/`](templates/) folder over from Section 6, since the report will be built from it later

### Static analysis, before manual review

| Tool | Command | Result |
|---|---|---|
| **Slither** | `make slither` | 22 contracts, 100 detectors, 13 results: `arbitrary-send-eth`, `arbitrary-send-erc20`, `low-level-calls`, `assembly`, `missing-zero-check`, `unused-return`, `pragma`, `solc-version`, `reentrancy-events`, `unindexed-event-address`, `constable-states`, `immutable-states` |
| **Aderyn** | `aderyn .` | [`boss-bridge/report.md`](boss-bridge/report.md) with 1 High and 10 Low |

Aderyn's High is `ETH transferred without address checks`. Its Lows are `L-1` centralization risk, `L-2` large numeric literal, `L-3` PUSH0, `L-4` state change without event, `L-5` address state variable set without checks, `L-6` state variable could be constant, `L-7` state variable could be immutable, `L-8` unchecked return, `L-9` unsafe ERC20 operation, `L-10` public function not used internally.

Every one of these is a lead, not a severity. They get read, triaged and either written up or dropped during the manual review.

### What I actually did

1. **Cloned the client repo** into [`boss-bridge/`](boss-bridge/) and read the README, scope, roles and known issues
2. **Checked the commit hash**, found it stale, and cut the `audit-by-ayaan` branch from `main`
3. **Ran `make slither` and `make aderyn`** to get a first map of the code before reading it by hand
4. **Read the four in-scope contracts** and traced one deposit and one withdrawal end to end
5. **Worked through the bridging theory**: what each direction actually does, and which part of the system has to be trusted for it to hold
6. **Carried the `templates/` folder over** from Section 6 so the report can be built the same way

### Day 23 — Key takeaways

1. **A bridge is a trust boundary, not a contract.** The code only enforces what the two chains and the off-chain service agree on.
2. **The two directions are not symmetric.** Deposit is escrow, withdrawal is attestation, and they fail differently.
3. **The signature is the authority.** If the signer set is the only check, replay protection has to live in the signed message.
4. **Read the known issues first.** Four of the client's notes are already out of scope, which changes what is worth writing up.
5. **Static analysis is the map.** Slither and Aderyn gave leads in seconds; the manual review decides what is real.

---

## Day 24 — Manual audit, a zkSync High & how signatures verify

### What I learnt

| # | Concept | One-liner |
|---|---------|-----------|
| 1 | **A signature is three numbers** | `v` is the recovery id and `r` and `s` are the two halves of the ECDSA proof, so a signature is not a boolean. |
| 2 | **`ecrecover` is the whole check** | Hash the message exactly as the signer did, `ecrecover` returns the signer's address, and you compare it to the expected signer. |
| 3 | **The hash has to be pinned down** | `toEthSignedMessageHash` adds the prefix and hashes, so a signature over one payload cannot be reused as a signature over another. |
| 4 | **A signature proves who, not what** | It proves the signer approved the exact bytes hashed, so the message itself has to carry token, target, value, calldata and a nonce if replay matters. |
| 5 | **EraVM deploys by bytecode hash** | zkSync cannot deploy arbitrary runtime bytecode: the operator must know the code up front and the bytecode travels in `factory_deps`. |
| 6 | **`create` in assembly is unsafe on zkSync** | The docs use this exact pattern as the "will never work" example, which makes it a High when the factory is deployed to ZKsync Era. |

### How a signature is verified

A signature is three values, not a yes/no: `r` and `s` are the two halves of the ECDSA proof and `v` (27 or 28) says which of the two possible keys produced it. Verification is just the reverse of signing.

```javascript
// 1. hash the data the same way the signer did
bytes32 digest = MessageHashUtils.toEthSignedMessageHash(keccak256(message));

// 2. recover the signer from the signature halves
address signer = ECDSA.recover(digest, v, r, s);

// 3. the recovered address is the authority
if (!signers[signer]) revert L1BossBridge__Unauthorized();
```

The signing side is the mirror image: `(v, r, s) = vm.sign(privateKey, digest)` in a test, or the wallet does the same thing off-chain.

In `sendToL1` the `message` is `abi.encode(target, value, data)`, where `data` is a `transferFrom` out of the vault. So the signer approves one exact call, and the code only checks *who* signed, never *what* was signed. That is why the message has to pin down every parameter, and why replay protection cannot come from the signature alone.

### The High 🔴

`TokenFactory::deployToken` deploys whatever bytes it is handed with `create` in an assembly block:

```javascript
assembly {
    addr := create(0, add(contractBytecode, 0x20), mload(contractBytecode))
}
```

Three pieces: `mload` gives the bytecode length, `add(..., 0x20)` skips the 32-byte length prefix to point at the actual code, and `create(0, ptr, len)` deploys it with 0 ETH and returns the address.

That cannot work on zkSync. The operator must know the contract's code before deployment, so a deployment passes the bytecode **hash** to the `ContractDeployer` system contract and the bytecode travels in `factory_deps`. Bytecode handed in as a runtime argument is unknown at submission time. The client deploys `TokenFactory` to ZKsync Era, so token creation is dead on one of the two target chains.

No test is needed here: the official docs use this exact snippet as their example of code that "will never work", so the links below are the proof.

- [EVM instructions](https://docs.zksync.io/zksync-protocol/era-vm/differences/evm-instructions)
- [Contract deployment](https://docs.zksync.io/zksync-protocol/era-vm/differences/contract-deployment)

### Findings after today

| ID | Type | Finding |
|---|---|---|
| `H-1` | High 🔴 | `deployToken` deploys raw bytecode with `create`, which cannot work on ZKsync Era |
| `I-1` | Informational | `INITIAL_SUPPLY` is a large numeric literal, use `1e6` |
| `I-2` | Informational | `L1Vault` has no zero address check on the token, acknowledged in the client's known issues |

All three in [`audit_data/findings.md`](audit_data/findings.md).

### What I actually did

1. **Started the manual review** with [`TokenFactory`](boss-bridge/src/TokenFactory.sol) and found the zkSync deployment problem
2. **Confirmed it against the official zkSync docs** and used those docs as the PoC instead of writing a test
3. **Traced `withdrawTokensToL1` and `sendToL1`** to understand how `v`, `r`, `s` and `ecrecover` gate a withdrawal
4. **Tagged the contracts inline** with `@AUDIT-HIGH` and `@AUDIT-info`, then wrote `H-1`, `I-1` and `I-2` up in [`audit_data/findings.md`](audit_data/findings.md)
5. **Worked out the fix for the High**: deploy a known type with constructor args, or use zkSync's `ContractDeployer` with `factory_deps`, or keep the factory on L1 only

### Day 24 — Key takeaways

1. **Signatures prove who signed exact bytes.** If the message does not pin down what was approved, the signature is not a security boundary.
2. **`ecrecover` is the whole check.** Hash it the way the signer did, recover, compare to the expected signer.
3. **Chain-specific limits are audit surface.** The same code is correct on Ethereum and dead on zkSync.
4. **Official docs are valid proof.** For a platform limitation, the documentation beats a contrived test.
5. **Section 7 is still in progress.** `L1Vault` and `L1BossBridge` are still to be reviewed properly.

---

## Day 25 — Three Highs, signature replay & closing the section ✅

### What I learnt

| # | Concept | One-liner |
|---|---------|-----------|
| 1 | **Bridges are hacked at verification, not at the token** | The Poly Network bridge hack was a message-verification failure that let value move across chains it should never have crossed. |
| 2 | **A caller-supplied `from` is an authorization hole** | `depositTokensToL2` never compares `from` to `msg.sender`, so anyone can pull another user's approved tokens and mint them to themselves on L2. |
| 3 | **Self-transfers still emit events** | `transferFrom(vault, vault, amount)` moves nothing but still fires `Deposit`, and the relayer mints on L2 anyway, so the vault can be "deposited" forever. |
| 4 | **A signature proves who, not how many times** | Without a nonce or a used-digest check, one valid signature stays valid forever and can be replayed until the vault is empty. |
| 5 | **EIP-712 makes the payload explicit** | A typed struct with `chainId`, the verifying contract and a nonce is what stops cross-chain and same-chain replay. |
| 6 | **Three Highs, three root causes** | Two in `depositTokensToL2` and one in `sendToL1`, not one bug counted three times. |

### The Poly Network hack, in one line

The 2021 Poly Network bridge hack lost roughly `$610M` because the cross-chain message verification could be abused, not because a token was broken, which is the same class of bug as every finding below: the bridge trusts something it should have verified.

### The three Highs 🔴

**H-2 — arbitrary `from` in `depositTokensToL2`**

`from` is a parameter and `msg.sender` is never checked, so anyone can deposit another user's approved tokens and point `l2Recipient` at themselves:

```bash
forge test --mt test_CanExploitFundsOfOtherUsers_AUDIT -vvv
```

```text
[PASS] test_CanExploitFundsOfOtherUsers_AUDIT() (gas: 165301)
```

The victim's balance ends at `0`, the vault holds it, and the emitted `Deposit(user, attacker, amount)` is what mints the same amount to the attacker on L2.

**H-3 — infinite mint from the vault**

The vault already approved the bridge with `type(uint256).max`, so `from = address(vault)` turns the transfer into `transferFrom(vault, vault, amount)`, a no-op that still emits `Deposit` and mints on L2:

```bash
forge test --mt test_InfiniteMintFromVault_AUDIT -vvv
```

```text
[PASS] test_InfiniteMintFromVault_AUDIT() (gas: 475352)
```

Six calls in the PoC, six `Deposit(vault, attacker, 500e18)` events, and the vault balance never changes.

**H-4 — signature replay in `sendToL1`**

`sendToL1` recovers the signer from `keccak256(message)` and checks `signers[signer]`, but nothing marks the signature as used and the message carries no nonce:

```bash
forge test --mt test_SignatureReplayAttack_AUDIT -vvv
```

```text
[PASS] test_SignatureReplayAttack_AUDIT() (gas: 1308206)
```

The operator signs one `100e18` withdrawal, and the loop replays the same `v, r, s` until the vault is empty, leaving the attacker with `1100e18`.

### How a signature replay works

**One line:** a signature is proof that the signer approved one exact message, but it carries no "used" flag, so if the contract only checks *who* signed and never records *that this message was processed*, the same signature can be sent again and again.

```javascript
// the contract recovers the signer and executes, but keeps no record of the signature
bytes32 digest = MessageHashUtils.toEthSignedMessageHash(keccak256(message));
address signer = ECDSA.recover(digest, v, r, s);

if (!signers[signer]) revert L1BossBridge__Unauthorized();

// no nonce, no used[digest] check -> this call is valid every time it is sent
(bool success,) = target.call{value: value}(data);
```

```javascript
// the replay itself, the same v, r, s on every iteration
while (token.balanceOf(address(vault)) > 0) {
    tokenBridge.withdrawTokensToL1(attacker, amount, v, r, s);
}
```

The fix is to make each message single-use: put a nonce (plus `chainId` and a deadline) inside the signed struct, or store `used[digest] = true` before executing so the second submission reverts. The small EIP-712 example in [`SignatureReplay.sol`](SignatureReplay.sol) shows the same flaw in isolation, with a genuine signature being replayed and front-run.

### Before shipping: personal remarks

- **Put the zero address checks back.** The team marks skipped input validation as a known issue, but the check costs one comparison at deployment and prevents a permanently unusable vault.
- **Pin the compiler and the EVM target deliberately.** With ZKsync Era in the deployment list, the pragma and the EVM version should be a decision, not a default.
- **Write natspec on every external function and event.** The off-chain relayer depends on the `Deposit` event and the `sendToL1` payload, so those are interface, not comments.
- **Take these findings as fund-loss paths.** Three of the four Highs move or mint real value.
- **Definitely add invariant testing.** The suite is unit tests only; invariants over the vault balance, the deposit limit and the signer flow would state these as properties instead of one-off PoCs.
- **On the Slither High:** it flags the low-level `target.call{value: value}(data)` in `sendToL1`. That call is gated by the signer check, so it is expected signer authority rather than an independent High. The real problem in that function is the replay (`H-4`).

### Findings from this section

| ID | Type | Finding |
|---|---|---|
| `H-1` | High 🔴 | `deployToken` uses `create` on raw bytecode, dead on ZKsync Era |
| `H-2` | High 🔴 | arbitrary `from` steals another user's approved tokens |
| `H-3` | High 🔴 | `from = vault` mints unlimited tokens on L2 |
| `H-4` | High 🔴 | signature replay drains the vault with one signature |
| `I-1` | Informational | `INITIAL_SUPPLY` large literal, use `1e6` |
| `I-2` | Informational | `L1Vault` zero address check (acknowledged) |
| `I-3` | Informational | `DEPOSIT_LIMIT` should be `constant` |
| `I-4` | Informational | `Deposit` emitted after the external call (no impact) |
| `I-5` | Informational | unbounded `message` gas bomb (self-DoS) |
| `I-6` | Informational | `L1Vault.token` should be `immutable` |

All ten in [`audit_data/findings.md`](audit_data/findings.md).

### Deliverables

| File | What it is |
|---|---|
| [`audit_data/findings.md`](audit_data/findings.md) | working findings file, H → I |
| [`audit_data/report.md`](audit_data/report.md) | report source, same template as Sections 3 to 6 |
| [`audit_data/report.html`](audit_data/report.html) | styled single file, logo embedded |
| [`audit_data/report.pdf`](audit_data/report.pdf) | the final client deliverable, 17 pages |

### What I actually did

1. **Reviewed `L1BossBridge`** and found the caller-supplied `from` (`H-2`) and the vault self-deposit (`H-3`)
2. **Wrote both PoCs** and ran them with `-vvv`, `test_CanExploitFundsOfOtherUsers_AUDIT` and `test_InfiniteMintFromVault_AUDIT`
3. **Learned how ECDSA verification works** from [`SignatureReplay.sol`](SignatureReplay.sol), a small EIP-712 example that is vulnerable to replay and front-running
4. **Found the replay High** (`H-4`), wrote `test_SignatureReplayAttack_AUDIT` and proved it with `-vvv`
5. **Logged the four Informationals** (`I-3` to `I-6`) and tagged the contracts inline with `@AUDIT-HIGH` and `@AUDIT-info`
6. **Triaged the Slither High** on the low-level call as expected signer authority and put it in the personal remarks
7. **Built the report set** through the same pipeline as Section 6, including the Personal Remarks section: `findings.md` → `report.md` → `report.html` → `report.pdf`

### Day 25 — Key takeaways

1. **Bridges fail at verification.** The Poly hack and this bridge share the same shape: the contract trusts a value it never checked.
2. **Never trust a caller-supplied `from`.** Use `msg.sender` unless consent is proven in the message.
3. **A self-transfer is still a deposit.** If the transfer is a no-op but the event fires, the mint happens anyway.
4. **A signature needs a nonce.** Otherwise it is valid forever, and one small approval drains the vault.
5. **Section 7 is done.** Four Highs and six Informationals, a PoC test behind every High, and a 17-page report.

---

*Days 23–25 of my [smart contract security journey](../README.md). Section 7 complete.*