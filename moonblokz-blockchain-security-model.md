# MoonBlokz Blockchain Security Model

What the blockchain consensus guarantees, under which assumptions, and how each guarantee is established or measured (DEC-465). The guarantees are derived from the rules; the rules themselves live in the [Blockchain PRD](./moonblokz-blockchain-prd.md), which wins on any divergence. The guarantees have two layers. Node-local guarantees (§2) hold for every honest node under any timing and any adversary share. Cross-node properties (§3) hold only under stated conditions. MoonBlokz does not promise classical BFT agreement: a long partition can end in a permanent fork by design (AR-016).

## 1. Assumptions

- **Cryptography.** Creator, transaction, support and aggregate signatures are unforgeable: BIP-340 Schnorr, or BLS with a verified proof of possession per key (DEC-248). SHA-256 is collision-resistant, and the approval subgroup seeds (DEC-192) behave as random-oracle outputs. The signature and aggregation model is in the [Crypto Algorithm Model](./moonblokz-crypto-algorythm.md).
- **Clocks.** Every node has a local monotonic clock. There is no shared epoch, and all clocks tick at approximately the same rate ([architecture §1.5](./moonblokz-blockchain-architecture.md)). Every time-dependent rule runs on local time ([summary §16.1](./moonblokz-blockchain-algorithm-summary.md#16-security-relevant-facts-stated-not-evaluated)). The node-local guarantees therefore do not depend on clocks; only liveness does.
- **Network.** The radio is a lossy, low-bandwidth broadcast medium with arbitrary delay, loss, duplication and partitions. The node-local guarantees assume nothing about delivery. The cross-node properties assume a *connected period*: an interval in which a message between two connected honest nodes arrives within a bounded delay. That bound is a parameter of each property, not a protocol constant.
- **Adversary.** The threat model of the [Algorithmic Risk Register](./moonblokz-algorithmic-risk-register.md#threat-model-boundary): any set of registered nodes producing well-formed but adversarial blocks, transactions and support messages, plus unregistered senders of parseable messages. Its strength is its share of the active set `A` (approval) and of accumulated vote (creator order), not its node count. Out of scope: radio flooding, physical isolation with controlled misinformation, and acquisition capture by a forged segment (AR-014).
- **Storage.** A node's durable store is intact, or its corruption is detected by the storage integrity checks ([Storage PRD](./moonblokz-storage-prd.md)). A slot whose corruption is detected is released and its block fetched again, and so is one that should hold a block and reads as empty (DEC-616); a node whose store no longer yields its chain acquires like a joiner (DEC-584). The head mark (DEC-467) lies outside the slot hash, so the integrity checks do not cover it: its majority reading needs four flipped bits of seven to lose or to gain a mark (DEC-581), and a loss can rewind a `final` block.

## 2. Node-local guarantees

Each holds for every honest node whatever the timing, the partitions or the adversary's share.

**Local finality.** A confirmation reported `final` (FR40: at least `H` deep, not disputed, on a chain at least `W` long, DEC-468) stays on the node's active chain while the node stays Ready. It also survives a restart that resumes Ready on the node's own store, by the head marks (DEC-467; built in Story 9.9; AR-030). It does not cover a fault of that store: see the exception below.
- In Ready, a switch reaches at most `D ≥ S_head − H + 1` (FR58, I-48), and a branch diverging at or below `S_head − H` is reclaimed (DEC-208). Once the chain is matured, a switch target's tip is at least `S_head` (DEC-154), so `S_head` never falls and the bound never moves down.
- At a restart, the rebuilt tree also holds branches Ready never adopted (heavier but shorter) and branches it reclaimed, whose bytes stay until their slots are reused. FR2 alone (DEC-464) can resume on one of them and lower `S_head` or rewind below the bound (AR-030). The head marks restore the old `S_head` as the marked top, the highest marked sequence: branches forking below the block `H` below the marked top are dropped, and only heads with a tip at least the marked top compete (DEC-467), so every candidate keeps every `final` block and the bound stays where it was.
- Exception: if the restart does not resume Ready on the node's own chain (the store no longer qualifies under FR2, or the FR3 pass over it fails), or a corrupt slot of the active chain sends a running node back to Collecting (DEC-584), the node acquires from the network, and its earlier `final` confirmations carry no guarantee. The head marks left still bind it as far as its marked chain is whole: below a lost slot they exclude no fork, only the height binds (DEC-588).
- Finality is node-local. Under a permanent fork, nodes on different sides hold different `final` histories (summary §16.18).

**Ledger validity.** Every state of a Ready node's active chain satisfies the ledger rules relative to the chain's base:
- supply changes only through the [summary §12](./moonblokz-blockchain-algorithm-summary.md#12-economics-supply-flows) flows (I-16, I-18), and no balance is negative (I-17);
- a complex transaction creates no value (I-19), and each UTXO output is spent once (I-28);
- no transaction is confirmed twice, and none can be re-included after its block leaves the window (I-20, I-22, I-45; summary §16.10);
- every spend carries its owner's signature (I-21).

The base is block #0 for a genesis-anchored chain. For a window-anchored join, the state below the anchor is trusted, not verified: balances, carried obligations, below-anchor UTXO references and pre-seed checks (FR3, summary §16.13). This is the chain's weak-subjectivity point. Attacks on it are acquisition capture, outside the threat model (AR-014).

**Equivocation accountability.**
- Two validly signed twins (same creator, sequence and parent; FR70) prove that their creator equivocated. The proof is a pair of headers with their payload hashes.
- An honest node never signs a second child of a parent (FR70, DEC-275), so the proof implicates an honest node only in the rare cases where it lost the record of its own block: a yielded or evicted own branch (DEC-558, DEC-563), or a block lost from the store (AR-002).
- A penalty-only twin fact block records the conflict and penalizes the creator (FR71, FR72; I-43, I-44; DEC-503, DEC-504), also a creator that signs two fact blocks at one position (DEC-483). The next creator on each branch makes it — the top, or an admitted lower rank in deviation form (DEC-505) — and it lands within the FR58 bound after one full deviation run (DEC-506; the remaining miss is AR-016's).
- Twins are ordinary siblings decided by FR21 (DEC-503): no hold and no approval round, so a single equivocator can neither freeze nor split the chain; it picks the winner only when the twins' values tie. A confirmation with a known twin at or below it within the switch bound is reported disputed (FR40, DEC-508); the flag reports a revealed twin, not a pending reversal.
- A divergence caused by a partition or by lost messages is attributable to no one.

## 3. Cross-node properties

None of these is a proven theorem yet; each states its condition and its current evidence (§4).

**Convergence.** Two connected honest Ready nodes adopt the same head, and from then on agree on every block at least `H` deep. Conditions:
- one branch stays heaviest under FR21 during the connected period;
- every honest node receives its blocks;
- it diverges from each node's active chain at `D ≥ S_head − H + 1` of that node.

It fails when a partition outlasts `W` blocks, or when both sides advance more than `H` blocks past their divergence point (AR-016, summary §16.14). Chain selection is path-dependent: trigger-only re-evaluation (FR22) and the bound measured from each node's own head. So "the same block set gives the same head" is not claimed. Twins add no condition since DEC-503: the hold-free lifecycle model converges in the tie and nested-twin cases (§4). DEC-464 closed one counterexample at restart (AR-029), DEC-467 another (AR-030).

A full block table or `chain_heads` adds residuals (Story 9.6):
- a forged Stored fragment takes Connected side branches one per block when no other Stored branch can go (DEC-556, AR-009); a lost branch can be requested again;
- a rival chain is adopted only if its lowest `2·H` blocks outweigh the node's own branch, less the slots the node's own exempt blocks hold (DEC-560, AR-016);
- an own branch lost to an extension of the active head (DEC-558), or in Collecting and at a restart (DEC-563), leaves the node without the record of its signature, so it may sign a twin (AR-002);
- in Collecting a block every tip waits for is refused until another block makes room (DEC-571).

**Creator share** (chain quality). The share of a window's blocks created by a coalition. No general bound is proven. The vote-model analyses bound the known strategies under the default parameters: vote concentration (AR-003), private branches (AR-020) and censorship capture (AR-022). Their residual is confirmations short of `final` (AR-020). A coalition holding consecutive top positions can also reverse recent blocks by a twin at its first position (DEC-503): AR-020's table gives the confirmations it overturns and the payee depth per coalition share (DEC-508), at most `H − 1`.

**Liveness.** A block is created when an includable transaction exists (FR45) and an admitted creator is reachable.
- When the expected creator is silent, fallback rank `j ≥ 1` of the creator order is admitted after `grace_period_window_ms + (j − 1)·grace_period_step_ms` of local time past the expected creation time (4 + 15(j − 1) minutes by default; DEC-186, DEC-203).
- Its deviation needs a reachable majority of its approval subgroup (FR12, ADR-015): about 40% of `A` must be reachable at `|A| = 400` (AR-008).
- Coalition members holding consecutive places in the creator order and staying silent force one grace expiry per skipped rank (AR-021, mitigated with a residual).
- No traffic means no blocks (FR45); that is not a liveness failure.

**Approval safety.** A coalition can approve a deviation without honest support only by holding `r_eff` seats of the `m`-member subgroup. With the default `r = 40`, `m = 79` and `r_eff = 40` once `|A'| ≥ 79`. The seats are drawn without replacement from `A'`, so the probability per round is hypergeometric. A coalition of `round(share·|A'|)` nodes:

| `\|A'\|` | 25 % | 30 % | 33 % | 40 % |
|---|---|---|---|---|
| 100 | 0 | 0 | 0 | 3.9·10⁻⁶ |
| 200 | 1.6·10⁻¹¹ | 3.3·10⁻⁷ | 1.9·10⁻⁵ | 9.9·10⁻³ |
| 500 | 6.0·10⁻⁸ | 2.1·10⁻⁵ | 3.1·10⁻⁴ | 2.5·10⁻² |
| 1000 | 2.6·10⁻⁷ | 4.9·10⁻⁵ | 5.5·10⁻⁴ | 3.0·10⁻² |

- At `|A'| = 100`, a coalition below 40 nodes cannot hold 40 seats.
- The seed is fixed per sequence and proposer, and grinding it is costly (DEC-192, AR-013). Each grace step opens one new round, so over `n` rounds the capture probability is at most `n` times the per-round value.
- A captured round overturns at most `H` normal blocks (AR-006), so it never reaches a `final` confirmation.

## 4. Verification

| Guarantee or property | How it is established | State |
|---|---|---|
| Local finality | by construction (FR58 bound, DEC-208, DEC-154, DEC-467); unit tests; formal-model invariant | bound and restart rule built (I-56; 9.9); `final` reporting 10.1 (I-48); model: holds under DEC-467 (`moonblokz-model` #1), lost under DEC-464 |
| Ledger validity | Tier 1–3 checks and the FR3 pass ([operating model §5](./moonblokz-blockchain-operating-model.md#5-invariant-catalog)); unit tests | built per the invariant catalog |
| Equivocation accountability | FR70–FR72 checks; unit tests; formal-model invariant (no block ever reported `final` disputed, DEC-561; before Story 9.8 the property could not fail and was no evidence) | the twin predicate and fact-block validation built (6.12, 6.13); detection, the fact block, DEC-480 and DEC-483 built (8.6); the deviation-form carrier built (8.5); the hold, rounds and retries are removed and the carrier narrowed to penalty-only by 8.7 (DEC-503..507); model: the hold-free lifecycle (`HOLD = false`, `moonblokz-model` #6) converges in the tie and nested-twin cases |
| Convergence | formal model: temporal property under the connected-period fairness | planned (DEC-466) |
| Creator share | vote-model analyses ([risk register](./moonblokz-algorithmic-risk-register.md#analysis-models)); radio simulator | estimates |
| Liveness | analyses (AR-008, AR-021); radio simulator; formal model (`lifecycle.qnt`) | estimates; model: holds with honest nodes, and with one equivocator under the hold-free rules (`HOLD = false`, `H = 5`, `LAG = 1`), where the held variant froze (O-053, resolved by DEC-503) |
| Approval safety | hypergeometric analysis (§3) | computed |

**Formal model (DEC-466).** An abstract model of the protocol in Quint, kept in its own repository, `moonblokz-model`. It runs in two modes: `quint run` samples random executions for quick checks, and `quint verify` (Apalache or TLC) checks every state up to a step bound.
- **First scope:**
  - the block tree with Stored / Connected / Active statuses;
  - FR2 (DEC-464), the FR21 order, the FR22 triggers, the FR58 bound and its reclaim;
  - the FR59 restart over a store that keeps deleted blocks until their slots are reused, and the twin hold (FR70–FR72; removed by DEC-503).
- **Abstractions:** block values are abstract numbers, an approval is an abstract event, and the radio delays, drops and duplicates arbitrarily. Signatures are unforgeable creator identities.
- **Sizes:** 3–4 nodes, one adversary, `W = 6`, `H = 3`.
- **Calibration:** with FR2's rule before DEC-464, the model must reproduce AR-029 as a counterexample.
- **First results (`blocktree.qnt`, one node):** AR-029 reproduced; DEC-464 loses a `final` block at a restart (AR-030); the head-mark rule (DEC-467) keeps finality and AR-029's fix in 900 000 random runs. With twins added, finality, AR-029's fix, the FR70 hold as specified and DEC-274 hold in 30 000 random runs and in every state up to 4 steps (Apalache); the two residuals of DEC-470 are observations, not violations. With the twin round, DEC-277 (every unapproved side at most `s + H − 1`) holds for one conflict detected in time; three twins, late detection on one side and a second conflict inside a frozen run broke it, leading to DEC-474..476. The restart cases (`moonblokz-model` #4) found that rewriting the marks after a failed switch restore lets DEC-464 rewind a `final` block and that a lost mark does the same, leading to DEC-485 and DEC-486; with them, finality and no mark above the active head hold in 6000 random runs, including a crash in the middle of the rewrite. The lifecycle model (`lifecycle.qnt`, `moonblokz-model` #6; `N` nodes, deviations, twins, rounds and retries) keeps liveness with honest nodes in 100 000 random runs; with one equivocator it freezes every side of a split that has no strict-majority side (O-053, AR-016 (5)) and extends DEC-476 to one equivocation beside an honest deviation run (AR-016 (4)); two openers at one position converge. Its hold-free variant (`HOLD = false`) converges in the tie and nested-twin cases and keeps `noPermanentSplit ∧ noFreeze` at `H = 5`, `LAG = 1`, where the held variant fails, leading to DEC-503.
- **Head marks as built and corrupt slots (`blocktree.qnt`, `moonblokz-model` #14, Story 9.9):** with the mark set at the end of the call, the rewrite only for a deleted marked block, and slots that fail and are released, finality of an intact store, no mark above the active head and the resumption rule hold in 2 × 3000 random runs on each instance, `W = 6`, `H = 3` among them. A mark in the block's own write and DEC-559's choice by hash each break a property, leading to DEC-582 and DEC-586; so does asking for earlier `final` confirmations after a lost slot of the active chain, which DEC-584 does not promise. A committed corpus of these states drives the module's restart choice (DEC-585).
- **Eviction (`blocktree.qnt`, `moonblokz-model` #11 and #12, Stories 9.8 and 9.6):** with the hold and the rounds removed, blocks arriving in any order, own blocks and bounded tables, the rules of DEC-522 and DEC-554..DEC-566 (DEC-562 is outside the model) keep local finality, AR-029's fix, no disputed `final` block (DEC-561), no refused head extension and no self-twin (but after an own block lost as DEC-563 accepts) in 2 × 3000 random runs on each of ten instances (`W = 4`, `H` 2 and 3). Without them the model finds a self-twin after an own block is evicted from `chain_heads`, a node that stops when own blocks fill the spare slots, and a restart, or an eviction in Collecting, that loses a `final` block when the last block marked at the marked top goes; the random runs did not find that last case, a directed scenario did. Rare cases (tip trimming, a yielding own branch) rest mainly on scenarios. Built in 9.6 (`api/eviction.rs`, with the scenarios' code counterparts); the marked top is not built yet (9.9).
- **Retry after a failed switch (`blocktree.qnt`, `moonblokz-model` #13, Story 9.7):** with blocks that fail Tier 3, comparing every side head again after a failure (DEC-574) keeps "no admissible connected head is heavier than the active one", finality and the head marks in 2 × 6000 random runs (`H = 2`) and 2 × 4000 (`H = 3`); DEC-193 as worded violates the first. Local read failures are outside the model.
- **Out of the model:** probabilistic properties and ledger arithmetic.
- **Timing:** it runs ahead of the stories it informs; its twin and lifecycle increments led to DEC-474..476 (Story 8.6), DEC-502 (8.5) and DEC-503 (8.7).

## Related Documents

- [`moonblokz-blockchain-prd.md`](./moonblokz-blockchain-prd.md) — the authoritative rules every guarantee is derived from.
- [`moonblokz-blockchain-algorithm-summary.md`](./moonblokz-blockchain-algorithm-summary.md) — compact rule statement and the §16 security-relevant facts cited here.
- [`moonblokz-algorithmic-risk-register.md`](./moonblokz-algorithmic-risk-register.md) — threat-model boundary, the risks behind each condition, and the analysis models behind the estimates.
- [`moonblokz-blockchain-operating-model.md`](./moonblokz-blockchain-operating-model.md) — the invariant catalog (`I-n`) the guarantees rest on, with build state.
- [`moonblokz-decision-register.md`](./moonblokz-decision-register.md) — DEC-465 (this model) and DEC-466 (the formal model).
- [`moonblokz-simulator-concept.md`](./moonblokz-simulator-concept.md) — the radio simulator that measures the timing-dependent properties.
