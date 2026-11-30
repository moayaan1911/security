# Section 8 — MEV & Governance Attacks

**Status:** ✅ Complete &nbsp;·&nbsp; **Days:** 26 &nbsp;·&nbsp; **Type:** Concepts & demos
**Goal:** Understand the two attacks that sit above the contract — MEV extracted from transaction ordering, and governance takeovers.

← Back to [Smart Contract Security](../README.md)

---

## Day 26 — MEV, sandwich attacks & governance attacks

### What I learnt

| # | Concept | One-liner |
|---|---------|-----------|
| 1 | **MEV = Maximal Extractable Value** | The profit a block producer or bot can extract by choosing, ordering, inserting or censoring the transactions in a block. |
| 2 | **The frontend is the attack surface** | The MEV bot watches the public mempool, sees a pending swap and builds a bundle around it before it lands. |
| 3 | **A sandwich is front-run plus back-run** | Buy before the victim pushes the price up, let the victim trade at the worse price, then sell into the price the victim created. |
| 4 | **Slippage parameters are the defence** | `minOutputAmount` and `maxInputAmount` decide whether a sandwich is profitable; a missing one means the attacker has no upper bound. |
| 5 | **Governance attacks buy votes** | If voting power is transferable and snapshotted loosely, a flash loan is enough to vote a malicious proposal through. |
| 6 | **No client repo in this section** | There is no audit target here: it is the MEV concept, the sandwich, and the governance attack, with example code. |

### MEV, in one line

**MEV (Maximal Extractable Value)** is the profit that a block producer or a bot can extract by controlling the order of transactions in a block — front-running, back-running, sandwiching or censoring them.

### The MEV frontend and the sandwich

Most MEV starts at the frontend: the user signs a swap, the transaction sits in the public mempool, and a bot sees it before it is included. The bot does not break the contract, it only trades before and after the victim.

```
victim broadcasts a swap (visible in the mempool)
        │
        ▼
attacker front-runs: buys what the victim is about to buy   ──► price up
        │
        ▼
victim's swap executes: pays the new, worse price
        │
        ▼
attacker back-runs: sells into the price the victim pushed up ──► profit
```

```javascript
// a sandwich on an AMM, in Foundry terms
vm.startPrank(attacker);
pool.swapExactInput(poolToken, 50e18, weth, 0, deadline);   // front-run: push the price up
vm.stopPrank();

vm.prank(victim);
pool.swapExactInput(poolToken, 10e18, weth, 0, deadline);   // the victim buys at the worse price

vm.prank(attacker);
pool.swapExactInput(weth, 50e18, poolToken, 0, deadline);   // back-run: sell into the move
```

The victim's only defence is the slippage bound they put on their own swap. If `minOutputAmount` is too loose, the attacker's profit is limited only by how far they are willing to move the price.

### MEV in the protocols audited earlier

MEV is not a separate chapter from Sections 4 to 7, it is the same code seen from the transaction-ordering side.

**TSwap ([`05-tswap_audit`](../05-tswap_audit/README.md))** — `swapExactOutput` has no `maxInputAmount` (that report's `M-1`), so a caller can be sandwiched and still pay whatever the pool asks. `swapExactInput` takes `minOutputAmount`, but a user who sets it loosely is sandwichable, and the swap incentive in `_swap` (`H-2`) is itself a MEV target because anyone can be the tenth swap.

```javascript
// the TSwap pool from Section 5, M-1: no upper bound on the input
uint256 inputBefore = pool.getInputAmountBasedOnOutput(1e18, poolTokenReserve, wethReserve);
pool.swapExactInput(poolToken, 50e18, weth, 0, deadline);   // someone moves the price
uint256 inputAfter = pool.getInputAmountBasedOnOutput(1e18, poolTokenReserve, wethReserve);
pool.swapExactOutput(poolToken, weth, 1e18, deadline);      // still executes, at the worse price
```

**Thunder Loan ([`06-thunder_loan`](../06-thunder_loan/README.md))** — a flash loan is the MEV bot's working capital, borrowed and repaid inside one transaction. The fee is priced from a single TSwap pool (`Q-1`) and the exchange-rate update in `deposit` (`H-2`) is worth timing, so an attacker can borrow, move the price the protocol reads, and repay.

```javascript
// one transaction: borrow, move the price the protocol reads, repay with the fee
thunderLoan.flashloan(receiver, tokenA, hugeAmount, params);
// inside executeOperation: swap on the TSwap pool, then repay amount + fee
```

### Governance attacks, in one line

A governance attack is when someone borrows or buys enough voting power to pass a proposal that sends the treasury, or a critical parameter, to themselves — and the usual vector is a flash loan plus a proposal path that does not use historical snapshots.

```javascript
// the shape of the attack
function attack() external {
    flashLoan(governanceToken, hugeAmount);          // borrow voting power for one transaction
    governance.propose(address(vault), abi.encodeCall(Vault.drain, (attacker)));
    governance.vote(proposalId, true);               // vote with the borrowed tokens
    governance.execute(proposalId);                  // with no timelock, it is done in the same block
}
```

The defences all work by making voting power historical instead of instantaneous: ERC20Votes checkpoints a balance at a past block, a timelock gives holders time to react, and a quorum plus a real voting period makes a one-block flash loan useless.

### What I actually did

1. **Completed the Section 8 onboarding** and read the MEV notes
2. **Worked through the MEV frontend**: how a bot watches the mempool and builds a bundle around a victim's swap
3. **Wrote the sandwich flow and its example code**, then tied it back to TSwap's missing `maxInputAmount` and Thunder Loan's flash-loan and oracle surface
4. **Worked through the governance attack**, the flash-loan voting pattern and the checkpoint/timelock/quorum defences
5. **Closed out the course** — this is the final section

### Day 26 — Key takeaways

1. **MEV is ordering profit.** A contract can be correct and the transaction can still be exploited because of where it sits in the block.
2. **Slippage bounds are the user's only shield.** A missing `maxInputAmount` is a sandwich invitation.
3. **MEV was already in the earlier audits.** TSwap's `M-1` and Thunder Loan's flash loans are the same problem under a different label.
4. **Governance needs historical voting power.** Flash-loanable votes with no timelock is a hostile takeover.
5. **Course complete.** Sections 1 to 8 — five audits and the concepts around them — all documented here.

---

*Day 26 of my [smart contract security journey](../README.md). Section 8 complete — and the course is done.*