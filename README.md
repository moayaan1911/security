# Smart Contract Security

My working repo for learning **smart contract security** — auditing Solidity, breaking things on purpose, and writing up everything I find along the way.

**Course:** [Cyfrin Updraft — Smart Contract Security](https://updraft.cyfrin.io/courses/security)
**Blog:** [What I Learnt From My First Smart Contract Audit](https://medium.com/@moayaan.eth/what-i-learnt-from-my-first-smart-contract-audit-42f355b53886) — Medium

---

## Progress

| Day | Section | Status | Topics | Notes |
|-----|---------|--------|--------|-------|
| 1 | Section 1 — Revision | ✅ Complete | ERC20, ERC721, OpenZeppelin install, fuzz & invariant tests, storage, constants, `fallback` & `receive`, `abi.encode` & `abi.encodePacked`, `abi.decode`, `call` & `staticCall`, `abi.encodeWithSignature`, `selfdestruct` | [**Day 1 notes →**](01-review/README.md) |
| 2 | Section 2 — Smart Contract Audits | ✅ Complete | What an audit really is, the Rekt Test, test suites & tooling (Slither, Aderyn, formal verification, symbolic execution), hack liability, top web3 hacks | [**Day 2 notes →**](02-audit_info/README.md) |
| 2–4 | Section 3 — First Audit: PasswordStore | ✅ Complete | Client onboarding, scope & commit hash, Solidity Metrics sizing, `@AUDIT` annotations, severity ratings, industry-standard finding report, final PDF | [**Section 3 notes →**](03-first_audit_passwordstore/README.md) · [**Report PDF →**](03-first_audit_passwordstore/audit_data/report.pdf) |
| 5–9 | Section 4 — Puppy Raffle Audit | ✅ Complete | Slither & Aderyn static analysis, DoS proof, ReEntrancy & CEI, weak randomness, overflow & unsafe casting, mishandling of ETH via `selfdestruct`, `@AUDIT` question tagging, competitive audit submission, 17 findings written up | [**Section 4 notes →**](04-raffle_audit/README.md) · [**Report PDF →**](04-raffle_audit/audit_data/report.pdf) |
| 10–16 | Section 5 — TSwap Audit | ✅ Complete | Client onboarding, AMMs vs order books, liquidity pools, constant product formula, LP shares & provider risk, `forge coverage`, stateless fuzzing vs invariant testing, handlers & fuzzer wiring, Slither + Aderyn triage, manual review, 22 findings (2 High, 2 Medium, 1 Low, 17 Informational), 5 PoC tests + invariant suite, full report set | [**Section 5 notes →**](05-tswap_audit/README.md) · [**Report PDF →**](05-tswap_audit/audit_data/report.pdf) |
| 17–22 | Section 6 — Thunder Loan Audit | ✅ Complete | Client onboarding, flash loans & arbitrage, upgradeable protocol, commit hash check, static analysis first (Slither: 26 contracts / 7 results, Aderyn: 2 High / 9 Low) and re-run for verification, interface + protocol manual review, failure to initialize, fee denomination bug, deposit fee inflation, upgrade storage-layout Medium, 13 findings (2 High 🔴, 1 Medium, 1 Low, 3 Questions, 6 Informational) with 5 PoC tests, full report set | [**Section 6 notes →**](06-thunder_loan/README.md) · [**Report PDF →**](06-thunder_loan/audit_data/report.pdf) |
| 23–25 | Section 7 — Boss Bridge Audit | ✅ Complete | Client onboarding, L2 ↔ L1 bridging theory (escrow on deposit, attestation on withdrawal), `audit-by-ayaan` branch cut from `main` because the listed commit hash is stale, static analysis first (Slither: 22 contracts / 13 results, Aderyn: 1 High / 10 Low), known issues reviewed, manual review, ECDSA signature verification with `v`/`r`/`s` and `ecrecover`, Poly Network hack, `create` incompatibility with ZKsync Era, arbitrary `from`, vault self-deposit infinite mint, signature replay, 10 findings (4 High 🔴, 6 Informational) with 3 PoC tests, full report set | [**Section 7 notes →**](07-bridge_audit/README.md) · [**Report PDF →**](07-bridge_audit/audit_data/report.pdf) |
| 26 | Section 8 — MEV & Governance | ✅ Complete | MEV (Maximal Extractable Value) and the mempool frontend, sandwich attacks (front-run + back-run), slippage bounds, MEV in the earlier TSwap (`M-1`) and Thunder Loan (flash loans, single oracle) audits, governance attacks via flash-loaned voting power, checkpoint/timelock/quorum defences — concepts and example code, no client repo | [**Section 8 notes →**](08-mev_governance/README.md) |

---

## Day 1 — What I learnt

Before touching real audits, Section 1 made me go back and properly re-solidify the fundamentals I'd already been using:

- **Token standards** — how ERC20 and ERC721 actually work, and why you use audited OpenZeppelin implementations instead of writing your own.
- **Testing as a security tool** — the difference between fuzz tests (random *inputs* into one function) and invariant tests (random *function sequences*, asserting a property across every reachable state).
- **Where data really lives** — storage slots vs `constant`/`immutable` in bytecode, and why that distinction is a gas *and* correctness question.
- **The special functions** — `fallback` vs `receive`, and what a contract does when it's called with calldata it doesn't recognise.
- **Encoding** — `abi.encode` vs `abi.encodePacked`, `abi.decode`, and the hash-collision class of bug hiding behind packed encoding.
- **Low-level calls** — `call` vs `staticCall`, `abi.encodeWithSignature`, and why an unchecked return value is a silent failure.
- **`selfdestruct`** — how it behaves today, and how forced ETH can break a contract's balance assumptions.

Full one-liners and comparison tables: **[Day 1 notes →](01-review/README.md)**

---

## Day 2 — What I learnt

Day 2 covered Section 2 (how reviews work) and started Section 3 — my first real audit.

### Section 2 — Smart Contract Audits

Section 2 moved from *how contracts work* to *how you review them*:

- **An audit is not a guarantee** — it's a security review. It reduces risk, but it never proves a codebase is safe, and framing it that way is the core lesson of the section.
- **The Rekt Test** — a readiness checklist for protocols: documentation, verified identity of team members, fuzz and invariant tests, automated tooling, incident response plans.
- **The auditor's tooling stack** — Foundry fuzz & invariant tests, static analyzers (Slither, Aderyn), formal verification, symbolic execution, and AI-assisted tools. Each catches different bug classes, so they're layered.
- **Liability after a hack** — auditors are one part of the security review. They aren't solely or legally responsible for a post-audit exploit; an audit is a point-in-time snapshot.
- **Where the money actually goes** — as of 2026, stolen keys beat code exploits: ~76% of stolen value comes from private-key and seed-phrase compromise, not from contract bugs.

Full one-liners and comparison tables: **[Section 2 notes →](02-audit_info/README.md)**

### Section 3 — First Audit: PasswordStore *(in progress)*

- **Onboarding is its own phase** — repo, scope, commit hash, build/test commands and metrics all get collected *before* reading any code.
- **The commit hash is the scope** — the hash you check out is exactly what you reviewed; anything committed after it is unaudited.
- **Never accept an Etherscan link** — without the repo you can't build, test, fuzz, grep or diff.
- **Sizing drives pricing** — `cloc` / Solidity Metrics give nSloc and complexity, which estimate review time and cost.
- **A missing Rekt Test is a red flag** — check it during onboarding and call it out in the report.

Full notes and the onboarding workflow: **[Section 3 notes →](03-first_audit_passwordstore/README.md)**

---

## Day 3 — What I learnt

Day 3 was the actual review pass on the PasswordStore contract — measure it with tooling, then read it line by line.

- **Solidity Metrics for sizing** — the VSCode extension reports nSLOC, comment lines and a complexity score per contract. My Day 2 hand-estimate (nSloc 20, complexity 10) matched the tool **exactly**, which is the check you want before trusting your own sizing on a paid engagement.
- **Annotate findings in the code** — every issue is tagged inline with `// @AUDIT-q::`, `// @AUDIT-HIGH::` or `// @AUDIT-info::`, so `grep -rn "@AUDIT"` pulls the entire review up at once instead of digging through a doc.
- **Findings-first workflow** — notes go into `audit_notes.md` as I find them; the final report gets assembled from those notes, not from memory.

**Findings so far — 2 High, 1 Low, 1 Minor:** the Highs are a **missing owner check** on `setPassword` (anyone can overwrite the password) and the password being stored in **plaintext on-chain** (anyone can read it).

Full notes, metrics and the findings table: **[Section 3 notes →](03-first_audit_passwordstore/README.md)**

---

## Day 4 — What I learnt

Day 4 turned the findings into an actual client deliverable — a report.

- **Notes ≠ report.** `audit_notes.md` is my private scratchpad; the client receives only the structured finding report. Keeping those two separate is deliberate, not tidiness.
- **A template enforces consistency.** `finding_layout.md` is a minimalist structure — title, description, impact, proof of concept, recommended solution — and every finding follows it in that order.
- **`audit_data/` is the client-facing folder.** What's inside it gets shared; what's outside stays mine.
- **Severity ratings.** High = breaks the protocol completely and risks user funds. Medium = partially breaks it. Low = doesn't break it but still needs fixing. Informational = a note, not a vulnerability.
- **The report is the product.** Being right about a bug matters less than communicating it in a form the client can actually act on.

**This audit:** `H-1` + `H-2` (High) and `I-1` + `I-2` (Informational). The client README suggested `pandoc` + LaTeX with the eisvogel template — I installed pandoc, but the full LaTeX stack is ~5GB and heavy for a first report, so I used an HTML-friendly template instead and produced the PDF from that.

📄 **Final report: [PasswordStore audit report (PDF) →](03-first_audit_passwordstore/audit_data/report.pdf)**

Full notes: **[Section 3 notes →](03-first_audit_passwordstore/README.md)**

---

## Day 5 — What I learnt

Day 5 started Section 4 (the Puppy Raffle audit) — my first time running automated analysis tools over a real codebase.

- **Static analyzers first.** Slither (`uv tool install slither-analyzer`) and Aderyn (`npm install @cyfrin/aderyn -g`) both scan a codebase and hand you a map of it in seconds — far more valuable as contracts grow past a few dozen lines.
- **Colour is triage, not truth.** Slither's output is red (high risk), yellow (medium) and green (informational/low). Red gets investigated immediately; green still gets read during a deep audit.
- **Aderyn writes the report for you.** Running `aderyn .` produces `report.md` — a near-ready audit report in markdown.
- **Denial of Service (DoS)** — an attacker doesn't steal anything; they make an action so gas-expensive that legitimate users can no longer use the protocol.
- **The classic DoS shape** — an unbounded loop over an array that only grows. In `DoS.sol`, every `enter()` loops over all previous entrants, so each new entry costs more gas until nobody else can afford to enter.
- **Real-world DoS** — the course showed audits where this pattern actually mattered: **GMX V2** and **Bridges Exchange**.

**One deviation from the client's README:** this time their commit hash was stale, so per the course I stayed on the latest commit and worked from a new branch (`audit-by-ayaan`) instead of checking out the hash.

Full notes: **[Section 4 notes →](04-raffle_audit/README.md)**

---

## Day 6 — What I learnt

Day 6 was about **proving** findings rather than just spotting them, plus my first taste of ReEntrancy.

- **A finding isn't a finding until you can prove it.** The DoS was visible in the code, but the gas-measuring test is what made it credible: the first 100 players cost `6,538,557` gas, the next 100 cost `19,242,109`. Nearly 3× for identical work.
- **Dependencies are part of the audit surface.** The client's pinned `forge-std` was too old — `vm.txGasPrice` needs v1.6.0+, and its legacy `console.log(string, uint)` silently emitted nothing, so the test passed with no output at all.
- **ReEntrancy is an ordering bug.** If a contract makes an external call before updating its own state, the attacker re-enters before their balance is zeroed and drains the contract in a loop.
- **The CEI pattern is the fix:** **C**hecks (validate) → **E**ffects (update state) → **I**nteractions (external calls last). Reorder the function and re-entry hits a zero balance.
- **ReentrancyGuard is the seatbelt.** [OpenZeppelin's `ReentrancyGuard`](https://docs.openzeppelin.com/contracts/3.x/api/utils#ReentrancyGuard) blocks re-entrant calls — one reason ReEntrancy is much rarer today than in early contracts.

**Findings so far:** `H-1` (DoS in `enterRaffle`) and `H-2` (ReEntrancy in `refund`), both written up in `audit_data/findings.md`, plus 3 open `// @AUDIT-q::` questions carried over from Day 5. Section 4 is still in progress — it's a big one.

Full notes: **[Section 4 notes →](04-raffle_audit/README.md)**

---

## Day 7 — What I learnt

Day 7 was the biggest finding day so far: five findings written up, four of them with working tests.

- **Weak randomness is grindable.** `keccak256(msg.sender, block.timestamp, block.difficulty)` is not random. All three inputs are public, and the block producer picks two of them, so an attacker can brute-force the timestamp until the "random" output favours them. Real fairness needs an oracle like [Chainlink VRF](https://docs.chain.link/vrf).
- **Overflow on 0.7.x is silent.** `totalFees + fee` wraps around instead of reverting, because the contract runs Solidity `0.7.6`. My PoC pushes the total past `uint64` max and shows 24 ETH of fees recording as 5.55 ETH.
- **Narrowing casts never revert.** `uint64(fee)` drops the high bits, so a 20 ETH fee records as 1.55 ETH. This still happens on Solidity 0.8+, because the built-in checks cover arithmetic but not conversions.
- **Ambiguous return values are bugs too.** `getActivePlayerIndex` returns `0` for players who never entered, which is exactly the same value as the real player sitting at index `0`.
- **A question counts as a finding.** The 80/20 winner-to-fee split is never documented anywhere, so it went in as `Q-1` rather than being assumed correct.

**Today's findings:** `H-3` (weak randomness), `M-1` (overflow), `M-2` (unsafe casting), `I-1` (index `0` collision) and `Q-1` (split percentage), all in `audit_data/findings.md`.

**Tests written:** `test_GetActivePlayerIndex_AUDIT`, `test_WeakRandomness_AUDIT`, `test_ArithmeticOverflow_AUDIT`, `test_UnsafeCasting_AUDIT`.

Full notes: **[Section 4 notes →](04-raffle_audit/README.md)**

---

## Day 8 — What I learnt

Day 8 was about annotating the contract properly, and one more High: mishandling of ETH.

- **An audit is not only a bug hunt.** Questions get tagged inline too, with `// @AUDIT-q`, even the small ones. Clearing every question with the client is what makes a bigger bug show up later.
- **Never assume, always ask.** If the intent is not written down, it is a question for the client, not something to decide yourself.
- **Mishandling of ETH.** A contract that assumes its ETH balance can only change through its own functions. `selfdestruct` proves it wrong: it force-feeds ETH without ever calling the target, so no `receive` or `fallback` can reject it.
- **Strict balance checks are a trap.** `address(this).balance == totalFees` becomes permanently false once extra ETH lands, so `withdrawFees` reverts forever. The fix is `>=`, or better, tracking what the protocol owes in its own variable.
- **Slither suppressions carry responsibility.** `// slither-disable-next-line arbitrary-send-eth` silences one detector, and only where I had verified it was a false positive (`feeAddress` is owner controlled).
- **Tag lifecycle.** Answered by the code? Remove it. Code quality? Convert it to a finding tag. Genuine design intent? Leave it as `-q` for the client.

**Today's findings:** `H-4` (mishandling of ETH, High), `L-1` (loop vs mapping, Low) and eight Informationals (`I-2` to `I-9`), plus `Q-1` rewritten as the empty players array question. Also ran `slither .` and `aderyn .` for the final automated pass.

**Tests written:** `test_MishandlingOfETH_AUDIT` (with an `ETHForcer` attacker) and `test_LoopBasedMembershipCheck_AUDIT`. Suite: 27 tests passing.

`findings.md` is now ordered **H → M → L → Q → I**, so the worst news comes first.

Full notes: **[Section 4 notes →](04-raffle_audit/README.md)**

---

## Day 9 — What I learnt

Day 9 closed out Section 4: a competitive audit submission and the final client report.

- **Competitive audits are a different game.** Many auditors review the same code, findings get deduplicated, and judges decide the final severity. Being right is not enough, the write-up has to be provable and easy to grade.
- **Only High, Medium and Low get submitted.** Competitive platforms pay for those. Informational and Question findings are good practice and belong in a QA report, not in the main submission.
- **The submission format is its own skill.** Title as Root cause + Impact, `@>` markers on the buggy lines, Risk as Likelihood × Impact, then a PoC and a mitigation diff.
- **The report is a pipeline, not a file.** `report.md` is the editable source, `report.html` is the styled version with the logo and the open code blocks, and `report.pdf` is the only artifact the client actually needs.
- **Metadata matters.** A PDF with a wrong title or no author looks unfinished, so the title, author, subject and keywords get set properly.

**Submitted:** my first competitive audit on CodeHawks, with `H-1` to `H-4`, `M-1`, `M-2` and `L-1` (7 findings). The 10 Informational and Question findings stayed out of the submission and live in `findings.md`.

**Deliverables:** `findings_competitive.md` (CodeHawks format), and the report set `report.md` → `report.html` → `report.pdf` (25 pages), all in `04-raffle_audit/audit_data/`.

📄 **Final report: [PuppyRaffle audit report (PDF) →](04-raffle_audit/audit_data/report.pdf)**

Full notes: **[Section 4 notes →](04-raffle_audit/README.md)**

---

## Day 10 — What I learnt

Day 10 started Section 5: onboarding the TSwap client and learning how AMMs actually work.

- **AMMs replaced order books.** Order books are gas-expensive and do not scale on-chain. An AMM prices trades with a formula against a pool instead of matching buyers and sellers.
- **Liquidity pools have no counterparty.** Anyone can trade against the pool at any time, with no central entity and no confirmation from other users.
- **The constant product formula** (`x * y = k`) is what sets the price: buying one token pushes its price up and the other down.
- **Liquidity providers are the other side of every trade.** They deposit both tokens and receive LP shares, which earn a cut of the trading fees.
- **Being an LP is a financial risk, not free yield.** If one token in the pool collapses, the loss can dwarf everything earned in fees.
- **Onboarding quality is a signal.** A client that fills in extensive onboarding questions properly shows professionalism, and it decides how much you can trust their docs.
- **Thin test coverage is itself a finding.** TSwap's `forge coverage` came back very low, so the existing tests prove almost nothing about the protocol.

**One deviation from the client's README, again:** the commit hash was stale, so I stayed on the latest commit and worked from a new branch `audit-by-ayaan`.

**Scope:** `src/PoolFactory.sol` and `src/TSwapPool.sol`. Section folder now has `templates/` (finding layout, report templates, onboarding questions, logo) and the client repo under `tswap/`.

Full notes: **[Section 5 notes →](05-tswap_audit/README.md)**

---

## Day 11 — What I learnt

Day 11 was testing theory: the two kinds of fuzzing Foundry gives you, and when each one is the right tool.

- **Stateless fuzzing** — the test calls one function with random inputs, and every run starts from a fresh state. Great for "does this function survive weird inputs", blind to what several calls do in sequence.
- **Stateful fuzzing (invariant testing)** — one run is a whole flow: many functions, random inputs, random senders, all against the same state. This is how you test an AMM, because the damage happens in weird *states*, not on one clean call.
- **An invariant** is a property that must hold in every reachable state, asserted after every call in the sequence.
- **`runs`** — how many random inputs a stateless test gets, or how many independent sequences an invariant test tries.
- **`depth`** — how many calls happen inside a single sequence, so how deep one shared state gets explored. Deeper means more complex states, shallower means more independent paths.
- **`fail_on_revert`** — `true` fails the run as soon as a call reverts. `false` ignores reverts and only keeps checking the invariant, which is what you want when a revert is a normal outcome of a random sequence.
- **The config section is `[invariant]`, singular**, in `foundry.toml`. The client's repo already ships `runs = 256`, `depth = 32`, `fail_on_revert = true`.

No findings yet in Section 5 — this was concepts, and the next step is writing invariant tests against the pool.

Full notes: **[Section 5 notes →](05-tswap_audit/README.md)**

---

## Day 12 — What I learnt

Day 12 was handlers and non-standard tokens, plus the first review of my own work.

- **Handlers make invariant fuzzing useful.** A handler is a wrapper contract the fuzzer calls instead of the pool, so the call sequence stays realistic. Without one, most random sequences just revert and a revert tells you nothing about the invariant.
- **Bound the inputs, then fuzz.** The handler clamps random values before passing them on, so the fuzzer spends its runs on meaningful states.
- **`targetContract`** points the invariant fuzzer at the handler, so only the handler's functions get fuzzed.
- **Weird ERC20s break integrations, not tokens.** Missing return values, fee-on-transfer, rebasing and multiple entry points all pass a normal mental check and still break accounting. TSwap does maths on two ERC20 balances, so this class matters a lot.
- **Reference list:** [`d-xo/weird-erc20`](https://github.com/d-xo/weird-erc20) is now a standing checklist for future audits.

**Submitted:** the Section 4 raffle audit to the CodeHawks **First Flight** review, on top of the competitive audit from Day 9.

Section 5 is still in progress — concepts and testing so far, no findings written up yet.

Full notes: **[Section 5 notes →](05-tswap_audit/README.md)**

---

## Day 13 — What I learnt

Day 13 was my first invariant test and the maths behind it.

- **No invariant tests is a red flag.** The client shipped unit tests only, so nothing checks the protocol across a sequence of calls. I had to write the invariant suite myself, in `test/invariant/`.
- **A handler wraps the protocol.** The fuzzer calls the handler, not the raw pool, so every action is bounded and realistic instead of a revert.
- **`bound` beats rejection.** It squashes the fuzzer's random number into a safe range, so runs are not wasted.
- **The constant product maths in one line:** the pool keeps `x * y = k` the same, price is just the ratio `y / x`, a big trade moves the ratio against you (slippage), and fees make `k` slowly grow, which is the LP's profit.
- **Write invariants from the maths, not the code.** `x * y = k` is what tells you the property to test.
- **The pool can tell you the ratio.** `getPoolTokensToDepositBasedOnWeth` keeps the handler honest instead of reimplementing the formula.

**Written:** [`test/invariant/Invariant.t.sol`](05-tswap_audit/tswap/test/invariant/Invariant.t.sol) (pool setup) and [`test/invariant/Handler.t.sol`](05-tswap_audit/tswap/test/invariant/Handler.t.sol) (the `deposit` handler). Swap handler and the invariant function come on Day 14.

**Logged so far in `audit_notes.md`:** thin test coverage, zero invariant tests, and no deadline check in `deposit` while `withdraw` and `swap` both check it. Section 5 still in progress.

Full notes: **[Section 5 notes →](05-tswap_audit/README.md)**

---

## Day 14 — What I learnt

Day 14 finished the swap handler and got the first invariant test passing after fixing the harness.

- **Fuzzer wiring is the whole trick.** `handler = new Handler(pool)` builds it, `targetSelector` says *which functions* may be called on it, and `targetContract` says the handler is the contract under test. Without that, the fuzzer hits the pool, factory and tokens directly and wastes runs on reverts.
- **`swapExactOutput` works backwards.** You ask for an exact amount out, and the pool quotes the input it needs to take.
- **Handlers should `return`, not revert.** When a run is not viable (output bigger than the pool holds, amount under the pool's minimum deposit), skipping the run keeps the budget on realistic states.
- **Handler bugs look exactly like protocol bugs.** Phase 1 broke first, and the reason was the harness reading `balanceOf(address(this))` (the handler itself) instead of the pool, so the deltas were always zero. Fixed the measurement and it passes: **256 runs, 8192 calls, 0 reverts**, both handlers exercised.
- **A passing invariant proves less than it looks.** The check compares the pool against its *own* quote function, so it only proves the transfer matches the quote. The real lead is an asymmetry: `getOutputAmountBasedOnInput` uses `1000`, while `getInputAmountBasedOnOutput` uses `10000`, so `swapExactOutput` charges roughly 10x the fair input. Phase 2 has to assert the reserves product to prove it.

**Run:** `forge test --mt invariant_constantProductFormulaStaysSame_AUDIT -vvv` → `[PASS] (runs: 256, calls: 8192, reverts: 0)`.

**Written:** the swap handler in [`Handler.t.sol`](05-tswap_audit/tswap/test/invariant/Handler.t.sol), the wiring block and phase 1 invariant in [`Invariant.t.sol`](05-tswap_audit/tswap/test/invariant/Invariant.t.sol), plus short comments in both files.

Full notes: **[Section 5 notes →](05-tswap_audit/README.md)**

---

## Day 15 — What I learnt

Day 15 was the tooling pass and triage, and the day a tool and a human each found a different thing.

- **Two tools, two answers.** Slither came back with only yellow and green (4 results, no red) on TSwap, while Aderyn returned a High that Slither missed entirely. Same code, different detectors. That is the argument for running both, every time.
- **No red is not no bug.** Slither's `incorrect-equality`, `missing-zero-check`, `pragma` and `unindexed-event-address` are triage notes, not a clean bill of health.
- **A tool's High is a lead, not a severity.** Aderyn's `H-1` is the state-change-after-external-call pattern in `PoolFactory::createPool`. Read it, then read the impact: the factory holds no funds and `createPool` is permissionless, so it went in as informational (`I-1`).
- **Manual review finds what detectors cannot.** The real bug of the day is `PoolFactory::createPool` building the LP token symbol from `name()` instead of `symbol()`, so a USDT pool mints `tsTether USD` instead of `tsUSDT`. Neither tool reported it. That is `L-1`.
- **The X and Y invariants pass here.** In the course the Y test errored, in my repo it passes, but passing only means the deltas match the pool's own quotes, not that the pool is fair.
- **Findings are now written down:** `L-1` and `I-1` in [`audit_data/findings.md`](05-tswap_audit/audit_data/findings.md), each also tagged inline in the contract with `@AUDIT-Low` / `@AUDIT-info`.

**Tooling:** `make slither` → 13 contracts, 100 detectors, 4 results, no red · `aderyn .` → `report.md` with 1 High and 5 Low.

**Status:** tooling done, manual review mostly done, findings list still being filled in. Section 5 in progress.

Full notes: **[Section 5 notes →](05-tswap_audit/README.md)**

---

## Day 16 — What I learnt

Day 16 finished Section 5: the manual review, the tests that prove the findings, and the client report.

- **Manual review is the last mile.** The tools flagged patterns, but the two bugs that mattered (the wrong fee multiplier and the swap incentive) came from reading the maths and the semantics by hand.
- **Every High, Medium and Low has a proof.** Each one is backed by a Foundry test, so the finding is demonstrated rather than described.
- **Severity follows impact, not intention.** The swap incentive is documented as a feature, but it pays `1e18` out of LP reserves every tenth swap and breaks `x * y = k`, so it is a High, not a Medium.
- **Review the write-up like you review the code.** Two adversarial review passes over the findings file found real errors in the report itself, including a wrong tool attribution and a recommended diff that would not have compiled.
- **One source, three outputs.** `findings.md` feeds `report.md`, which feeds `report.html` and `report.pdf`. Nothing is retyped, so the three cannot drift.
- **A report is a build.** Same pipeline as Section 4: markdown source, styled HTML with the logo and open code blocks, PDF with page headers, footers and metadata.

**Final shape of Section 5:** **2 High · 2 Medium · 1 Low · 17 Informational = 22 findings**, with 5 proof-of-concept tests plus the X/Y invariant suite, all passing.

📄 **Final report: [TSwap audit report (PDF) →](05-tswap_audit/audit_data/report.pdf)** (26 pages)

Full notes: **[Section 5 notes →](05-tswap_audit/README.md)**

---

## Day 17 — What I learnt

Day 17 opened Section 6: onboarding Thunder Loan and running static analysis before touching the code by hand.

- **A flash loan is atomic.** It is borrowed and repaid inside one transaction, with no collateral, and repayment is a condition of the transaction rather than a promise.
- **Arbitrage is the classic use case.** Buying where an asset is cheap and selling where it is expensive closes the price gap, and the flash loan supplies the capital for free.
- **Static analysis is the first pass, not the audit.** Slither and Aderyn map the codebase and hand you leads in seconds, and the manual review decides what is real.
- **Check the commit before reading a line of code.** The client README listed `026da6e7…`, which is stale, so I worked from `8803f851…`, whose `src/` is identical to the repository tip. Same stale-hash situation as Sections 4 and 5.
- **Upgradeable protocols add a whole category.** The repo ships `protocol/ThunderLoan.sol` and `upgradedProtocol/ThunderLoanUpgraded.sol`, so the storage layout across an upgrade is part of the audit surface.
- **Read the known issues list first.** The client already documents zero fees on tiny loans, the first depositor advantage and weird ERC20s, so those are not findings.

**Tooling:** `make slither` → 26 contracts, 101 detectors, 7 results (`reentrancy-balance`, `reentrancy-benign`, `reentrancy-events`, `events-maths`) · `aderyn .` → 2 High and 9 Low in `thunder-loan/report.md`.

**Groundwork:** branch `audit-by-ayaan` created at the audited commit, and Section 5's `templates/` folder carried over so the report can be built the same way.

Full notes: **[Section 6 notes →](06-thunder_loan/README.md)**

---

## Day 18 — What I learnt

Day 18 was a short session: the interface pass of the Thunder Loan manual review.

- **Interfaces are in scope too.** A one-line interface can hide a real mismatch with the contract that is supposed to implement it.
- **An interface nothing implements is not an ABI.** `IThunderLoan` is declared but no contract inherits it, so nothing enforces it.
- **Type differences can be invisible.** `repay(address, uint256)` in the interface and `repay(IERC20, uint256)` in the contract produce the same selector, so the mismatch never shows up on-chain and no compiler check catches it.
- **Callback interfaces need natspec.** Undocumented parameters on `executeOperation` are how integrator bugs happen, since every flash loan receiver implements it.
- **Some things are questions, not bugs.** Where the price comes from and why TSwap is the dependency are design decisions, so they went in as `Q` findings for the team rather than assumed findings.
- **Info and Question findings are descriptions.** No Impact, no proof of concept, no mitigation at that tier.

**Findings so far:** `Q-1` (single TSwap WETH price source), `Q-2` (fee maths depends on TSwap), `I-1` (unused import), `I-2` (missing natspec on the callback), `I-3` (`IThunderLoan` never implemented), all in [`audit_data/findings.md`](06-thunder_loan/audit_data/findings.md).

Full notes: **[Section 6 notes →](06-thunder_loan/README.md)**

---

## Day 19 — What I learnt

Day 19 moved the Section 6 review onto the protocol contracts, and found a real one in the deploy script.

- **Failure to initialize.** A proxy is deployed without calling `initialize`, so it runs on default state and the first caller of `initialize()` becomes the owner and configures it however they want. The teaching file is [`FailureToInitialize.sol`](06-thunder_loan/FailureToInitialize.sol), and the real example is right here: the deploy script ships `new ERC1967Proxy(address(thunderLoan), "")` with empty init data and never calls `initialize`, so anyone can take ownership of the proxy and point the oracle at a pool factory they control.
- **`_disableInitializers()` protects the implementation, not the proxy.** ThunderLoan's constructor does disable initializers on the implementation, which is correct, but the proxy still needs its own initialization in the same transaction as its deployment.
- **On an upgradeable protocol an open initializer is a takeover.** The initializer sets the owner, and the owner is the upgrade authority, so the attacker can replace the implementation entirely.
- **Deployment scripts are part of the audit surface.** The contract looked fine here, the bug was in the script that deploys it.
- **Zero address checks belong in initializers.** A wrong address stored at setup has no second chance, so the check has to be there rather than on every read.

**Today's findings:** `L-1` (unprotected `ThunderLoan::initialize`) and `I-4` (missing zero address check in `__Oracle_init`), both in [`audit_data/findings.md`](06-thunder_loan/audit_data/findings.md), which now reads `L`, `Q`, `I` in severity order.

**Reviewed today:** `protocol/ThunderLoan.sol`, `protocol/OracleUpgradeable.sol` and `protocol/AssetToken.sol`.

Full notes: **[Section 6 notes →](06-thunder_loan/README.md)**

---

## Day 20 — What I learnt

Day 20 finished the Thunder Loan manual review and found the first High of the section.

- **Denomination bugs are quiet.** `getCalculatedFee` returns the fee in **WETH** (`amount × priceInWeth × 0.3%`) but `flashloan` checks the repayment in **token units**, so the two only agree when the token is worth exactly 1 WETH.
- **The impact goes one way.** A token worth `0.01` WETH is charged 100x less than the advertised 0.3%, so the protocol and its LPs lose the fee, while a token worth more than 1 WETH is over-charged. Over-charging can be reverted by the borrower, under-charging cannot be recovered.
- **Mocks can hide bugs.** The client's `MockTSwapPool` hardcodes the price at `1e18`, which is the one value where the wrong fee is right. `vm.mockCall` let the PoC set a realistic price without writing a new mock.
- **Atomicity is a shield, not a fix.** A flash loan that is too expensive simply reverts, so the protocol can never claw back a fee it computed too low.
- **One finding per root cause.** The 38 functions missing natspec each got an inline tag, but they stay a single Informational finding.

**Proven:** `test_CalculatedFeeIsDenominatedInWeth_AUDIT` → the fee on a 10 token loan is `0.0003` tokens where it should be `0.03`, and a live flash loan accepts that reduced repayment. `L-1` also has its PoC now: the proxy is taken over, the fee is set and the implementation is replaced.

**Section 6 findings so far:** `H-1` (fee denomination), `L-1` (unprotected initializer), `Q-1`–`Q-3` and `I-1`–`I-4`, all in [`audit_data/findings.md`](06-thunder_loan/audit_data/findings.md).

Full notes: **[Section 6 notes →](06-thunder_loan/README.md)**

---

## Day 21 — What I learnt

Day 21 went back over the Thunder Loan contract and found a second High hiding in plain sight.

- **A deposit is not a flash loan.** `deposit` carried the same two lines as `flashloan` — `getCalculatedFee` then `updateExchangeRate` — where they are correct, because the borrower really pays that fee. Copy-pasted into `deposit`, they charge the depositor a fee nobody ever pays.
- **The exchange rate is a claim on the pool.** `newRate = oldRate × (totalSupply + fee) / totalSupply` credits the fee to every existing holder, so on a deposit it inflates the rate against tokens that do not exist. One plain deposit of `100e18` left `100.3e18` redeemable against `100e18` held.
- **A passing test proves nothing about the values it never reads.** The existing deposit test asserted the mint and the transfer and never called `getExchangeRate()`, so the one number that was wrong was the one number it never looked at.
- **The inflation is first in, first out.** Whoever holds asset tokens first captures it: the first depositor put in `100e18` and took out `100.45e18`, while the next depositor was left with `99.55e18` of underlying against a `100.15e18` claim and a `redeem` that reverts.
- **Fuzz is not the answer to every bug.** The bug is deterministic, so two plain deposits prove it and a fuzz test would only repeat the same path. The invariant (`totalSupply × rate ≤ balance`) is the guard for the whole class, not the proof of this instance.

**Proven:** `test_DepositChargesItsOwnFee_AUDIT` and `test_DepositExchangeRateInflationStealsFromNextDepositor_AUDIT` → the rate moves from `1e18` to `1.003e18` on a deposit with no loan in the transaction, and the next depositor's `redeem` reverts.

**Section 6 findings so far:** `H-1` and `H-2` (fee denomination, deposit fee inflation), `L-1` (unprotected initializer), `Q-1`–`Q-3` and `I-1`–`I-4`, all in [`audit_data/findings.md`](06-thunder_loan/audit_data/findings.md).

Full notes: **[Section 6 notes →](06-thunder_loan/README.md)**

---

## Day 22 — What I learnt

Day 22 closed Section 6: a fresh tool run to verify the manual audit, the Medium that came out of it, and the final report.

- **Re-running the tools is a verification step.** Slither and Aderyn went back over the same commit to check the manual audit, and neither found either High. The tools map the code; they do not reason about what a value is denominated in.
- **A tool's High is a lead, not a severity.** Aderyn's two Highs were a false positive on `repay` (it moves ERC20, not ETH) and the known reentrancy pattern in `flashloan`. Both were dismissed with a written reason instead of being passed to the client.
- **A config can hide scope.** `slither.config.json` filters `upgradedProtocol/`, which the client lists in scope, so Slither never analysed the upgrade contract. Aderyn did, and that is where the Medium was.
- **The gap you flagged is often the real one.** Day 17's note — the storage layout across an upgrade is part of the audit surface — became `M-1`: `ThunderLoanUpgraded` stops declaring `s_feePrecision`, so `s_flashLoanFee` shifts into the old `1e18` slot and the protocol charges a 100% fee after the upgrade.
- **Upgrades fail on layout, not logic.** The upgraded contract's arithmetic is the same; only the slot assignment changed.
- **A report is a build.** `findings.md` → `report.md` → `report.html` → `report.pdf`, through `pandoc` and WeasyPrint, with the logo, running headers, footers and metadata.

**Proven:** `test_UpgradeShiftsFeeToHundredPercent_AUDIT` → the fee goes from `3e15` to `1e18` the moment the proxy upgrades, and a `100e18` loan is charged `100e18`. Five PoC tests and 14 tests pass in total.

**Section 6 complete:** 13 findings — `H-1`, `H-2`, `M-1`, `L-1`, `Q-1`–`Q-3`, `I-1`–`I-6` — all in [`audit_data/findings.md`](06-thunder_loan/audit_data/findings.md).

📄 **Final report: [Thunder Loan audit report (PDF) →](06-thunder_loan/audit_data/report.pdf)** (20 pages)

Full notes: **[Section 6 notes →](06-thunder_loan/README.md)**

---

## Day 23 — What I learnt

Day 23 opened Section 7: the Boss Bridge audit, with onboarding, a first tool pass, and the theory of how a bridge actually moves value between chains.

- **A bridge links two chains that cannot see each other.** L1 locks the token in a vault and emits an event; an off-chain service watches that event and mints the matching token on L2. The contracts never talk to the other chain, so the event and the vault are the whole interface.
- **Deposits and withdrawals are not symmetric.** L1 → L2 is escrow, the real token sits in `L1Vault`. L2 → L1 is attestation, an approved payload releases that escrow. The two directions fail in different ways.
- **The signature is the authority.** `sendToL1` recovers the signer from `keccak256(message)` and only executes when the address is in `signers`, so replay protection has to come from the message itself, not from the call.
- **The event is the protocol boundary.** `Deposit` is the API the off-chain relayer reads, so what the vault holds and what the event says have to agree or the bridge is insolvent.
- **The trust model is the audit.** The owner pauses and sets signers and a centralized service mints on L2, and the client's known issues already admit the bridge is centralized. The review is about what the code still lets through.
- **A stale commit hash is not a reason to stop.** The client README lists `07af2165...`, which is outdated, so the branch was cut from `main` instead — same situation as Sections 4, 5 and 6.

**Tooling:** `make slither` → 22 contracts, 100 detectors, 13 results (`arbitrary-send-eth`, `arbitrary-send-erc20`, `low-level-calls`, `assembly`, `missing-zero-check`, `reentrancy-events`...) · `aderyn .` → `report.md` with 1 High and 10 Low.

**Status:** Section 7 in progress — onboarding and static analysis done, the manual review is next.

Full notes: **[Section 7 notes →](07-bridge_audit/README.md)**

---

## Day 24 — What I learnt

Day 24 started the Boss Bridge manual review and produced the section's first High, plus the signature mechanics behind the withdrawal path.

- **A signature is three numbers, not a boolean.** `v` is the recovery id and `r`/`s` are the two halves of the ECDSA proof; verification is just hashing the message the same way and letting `ecrecover` return the signer.
- **The check in `sendToL1` is only "is this address a signer".** It recovers the signer from `keccak256(message)` and then executes whatever the message decodes to, so the signature proves *who* approved, not *what* — the message has to pin that down itself.
- **zkSync cannot deploy arbitrary bytecode.** The operator must know the contract's code before deployment, so a deployment passes the bytecode hash to `ContractDeployer` and the bytecode travels in `factory_deps`.
- **`create` in assembly is unsafe on zkSync.** The docs use this exact snippet as their "will never work" example, and `TokenFactory` is deployed to ZKsync Era, so `deployToken` is dead on that chain — that is `H-1`.
- **Official docs are valid proof.** For a platform limitation, the documentation is stronger than a contrived test, so `H-1`'s PoC is two zkSync doc links instead of a Foundry test.
- **A known issue is not a finding.** The missing zero address check in `L1Vault` is already in the client's Known Issues, so it is logged as acknowledged rather than as a new bug.

**Section 7 findings so far:** `H-1` (zkSync `create`), `I-1` (large numeric literal) and `I-2` (zero address check, acknowledged), all in [`audit_data/findings.md`](07-bridge_audit/audit_data/findings.md).

**Status:** Section 7 in progress — `L1Vault` and `L1BossBridge` are still to be reviewed.

Full notes: **[Section 7 notes →](07-bridge_audit/README.md)**

---

## Day 25 — What I learnt

Day 25 closed Section 7: three Highs in the bridge flow, the signature-replay class, and the final report.

- **Bridges are hacked at the verification layer.** The Poly Network hack is the reference, and this bridge repeats the pattern: it trusts values it never checked.
- **A caller-supplied `from` is an authorization hole.** `depositTokensToL2` never compares `from` to `msg.sender`, so anyone can deposit another user's approved tokens and set their own L2 recipient — `H-2`.
- **Self-transfers still emit events.** The vault already approved the bridge, so `from = address(vault)` makes the transfer a no-op that still fires `Deposit`, and the relayer mints on L2 every time — `H-3`, infinite mint.
- **A signature proves who, not how many times.** `sendToL1` never marks a signature as used, so one signed withdrawal is replayed in a loop until the vault is empty — `H-4`.
- **The fix is a nonce.** EIP-712 typed data with `chainId`, a deadline and a nonce (or a used-digest map) makes a signature single-use.
- **Tool Highs need triage too.** Slither's High on the low-level `target.call` is gated by the signer check, so it went into the personal remarks instead of the findings.

**Proven:** `test_CanExploitFundsOfOtherUsers_AUDIT` (`165301` gas) → the victim's approved tokens are minted to the attacker on L2 · `test_InfiniteMintFromVault_AUDIT` (`475352` gas) → the vault self-deposit mints unlimited L2 tokens · `test_SignatureReplayAttack_AUDIT` (`1308206` gas) → one signature drains the whole vault.

**Section 7 complete:** 10 findings — `H-1` to `H-4` and `I-1` to `I-6` — three PoC tests and a 17-page report.

📄 **Final report: [Boss Bridge audit report (PDF) →](07-bridge_audit/audit_data/report.pdf)** (17 pages)

Full notes: **[Section 7 notes →](07-bridge_audit/README.md)**

---

## Day 26 — What I learnt

Day 26 closed the course with the two attacks that live above the contract: MEV and governance.

- **MEV = Maximal Extractable Value.** It is the profit a block producer or bot extracts by choosing and ordering transactions — front-running, back-running, sandwiching, censoring.
- **The MEV frontend is the mempool.** A bot sees a pending swap before it lands, buys ahead of it, lets the victim move the price, then sells after. The victim's only defence is the slippage bound on their own swap.
- **MEV was already in the audits.** TSwap's `swapExactOutput` has no `maxInputAmount` (`M-1`), so a sandwich has no upper bound, and Thunder Loan's flash loans are the working capital for exactly this kind of trade, with a single TSwap oracle (`Q-1`) as the price it moves.
- **Governance attacks buy votes.** A flash loan can supply voting power for one transaction, so a proposal path without historical snapshots plus a timelock is a takeover.
- **The defences are boring and effective.** ERC20Votes checkpoints, a timelock, a quorum and a real voting period.
- **No client repo this time.** Section 8 has no code to audit, only the concepts and the example flows.

**Course complete:** Sections 1–8 — five audits (PasswordStore, PuppyRaffle, TSwap, Thunder Loan, Boss Bridge) and the concepts around them, every finding documented with a proof.

Full notes: **[Section 8 notes →](08-mev_governance/README.md)**

---

## Repo structure

```
security/
├── 01-review/                       # Section 1 — revision notes + Foundry playground
│   └── README.md                    # concepts & comparison tables
├── 02-audit_info/                   # Section 2 — audits & tooling notes
│   └── README.md                    # concepts & comparison tables
├── 03-first_audit_passwordstore/    # Section 3 — first audit ✅
│   ├── README.md                    # full write-up: onboarding → findings → report
│   ├── audit_notes.md               # private self-notes (never shared)
│   ├── finding_layout.md            # finding template
│   ├── minimal_onboarding_questions.md
│   ├── audit_data/                  # 📤 client-facing deliverables
│   │   ├── findings.md              # industry-standard findings
│   │   ├── report.md                # report source
│   │   └── report.pdf               # ✅ final audit report
│   └── password-store/              # client repo
└── 04-raffle_audit/                 # Section 4 — puppy raffle audit ✅
    ├── README.md                    # full audit write-up (Days 5–9)
    ├── audit_notes.md               # private self-notes (never shared)
    ├── findings_layout.md           # finding template
    ├── report_template.md           # report skeleton
    ├── profile.jpeg                 # logo used on the report cover
    ├── DoS.sol                      # teaching example — denial of service
    ├── ReEntrancy.sol               # teaching example — ReEntrancy
    ├── WeakRandomness.sol           # teaching example — weak randomness
    ├── Arithmatic.sol               # teaching example — overflow / precision loss
    ├── MishandlingEth.sol           # teaching example — forced ETH / selfdestruct
    ├── audit_data/                  # 📤 client-facing deliverables
    │   ├── findings.md              # H-1…H-4, M-1, M-2, L-1, Q-1, I-1…I-9
    │   ├── findings_competitive.md  # H/M/L only, CodeHawks format
    │   ├── report.md                # report source
    │   ├── report.html              # styled single-file report
    │   └── report.pdf               # ✅ final audit report
    └── puppy-raffle/                # client repo
└── 05-tswap_audit/                  # Section 5 — TSwap audit ✅
    ├── README.md                    # full audit write-up (Days 10–16)
    ├── audit_notes.md               # private self-notes (never shared)
    ├── templates/                   # finding + report templates, onboarding questions, logo
    ├── audit_data/                  # 📤 client-facing deliverables
    │   ├── findings.md              # H-1, H-2, M-1, M-2, L-1, I-1…I-17
    │   ├── report.md                # report source
    │   ├── report.html              # styled single-file report
    │   └── report.pdf               # ✅ final audit report
    └── tswap/                       # client repo
└── 06-thunder_loan/                 # Section 6 — Thunder Loan audit ✅
    ├── README.md                    # full audit write-up (Days 17–22)
    ├── FailureToInitialize.sol      # teaching example — failure to initialize
    ├── solidity-metrics.html        # 📐 contract sizing
    ├── templates/                   # finding + report templates, onboarding questions, logo
    ├── audit_data/                  # 📤 client-facing deliverables
    │   ├── findings.md              # H-1, H-2, M-1, L-1, Q-1…Q-3, I-1…I-6
    │   ├── report.md                # report source
    │   ├── report.html              # styled single-file report
    │   └── report.pdf               # ✅ final audit report
    └── thunder-loan/                # client repo
└── 07-bridge_audit/                 # Section 7 — Boss Bridge audit ✅
    ├── README.md                    # full audit write-up (Days 23–25)
    ├── SignatureReplay.sol          # teaching example — signature replay
    ├── templates/                   # finding + report templates, onboarding questions, logo
    ├── audit_data/                  # 📤 client-facing deliverables
    │   ├── findings.md              # H-1…H-4, I-1…I-6
    │   ├── report.md                # report source
    │   ├── report.html              # styled single-file report
    │   └── report.pdf               # ✅ final audit report
    └── boss-bridge/                 # client repo
└── 08-mev_governance/               # Section 8 — MEV & governance (concepts)
    └── README.md                    # MEV, sandwich & governance notes
```

Each **section** of the course gets its own numbered folder — the number matches the *section*, not the day. Folders that contain code are Foundry projects you can build and test directly.

---

*README written with DeepSeek Harness.*
