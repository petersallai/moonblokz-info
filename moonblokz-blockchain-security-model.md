# MoonBlokz Blockchain Security Model

What the blockchain consensus guarantees, under which assumptions, and how each guarantee is established or measured (DEC-465). The guarantees are derived from the rules; the rules themselves live in the [Blockchain PRD](./moonblokz-blockchain-prd.md), which wins on any divergence. The guarantees have two layers. Node-local guarantees (§2) hold for every honest node under any timing and any adversary share. Cross-node properties (§3) hold only under stated conditions. MoonBlokz does not promise classical BFT agreement: a long partition can end in a permanent fork by design (AR-016).

## 1. Assumptions

- **Cryptography.** Creator, transaction, support and aggregate signatures are unforgeable: BIP-340 Schnorr, or BLS with a verified proof of possession per key (DEC-248). SHA-256 is collision-resistant, and the approval and twin subgroup seeds (DEC-192, DEC-276..282) behave as random-oracle outputs. The signature and aggregation model is in the [Crypto Algorithm Model](./moonblokz-crypto-algorythm.md).
- **Clocks.** Every node has a local monotonic clock. There is no shared epoch, and all clocks tick at approximately the same rate ([architecture §1.5](./moonblokz-blockchain-architecture.md)). Every time-dependent rule runs on local time ([summary §16.1](./moonblokz-blockchain-algorithm-summary.md#16-security-relevant-facts-stated-not-evaluated)). The node-local guarantees therefore do not depend on clocks; only liveness does.
- **Network.** The radio is a lossy, low-bandwidth broadcast medium with arbitrary delay, loss, duplication and partitions. The node-local guarantees assume nothing about delivery. The cross-node properties assume a *connected period*: an interval in which a message between two connected honest nodes arrives within a bounded delay. That bound is a parameter of each property, not a protocol constant.
- **Adversary.** The threat model of the [Algorithmic Risk Register](./moonblokz-algorithmic-risk-register.md#threat-model-boundary): any set of registered nodes producing well-formed but adversarial blocks, transactions and support messages, plus unregistered senders of parseable messages. Its strength is its share of the active set `A` (approval) and of accumulated vote (creator order), not its node count. Out of scope: radio flooding, physical isolation with controlled misinformation, and acquisition capture by a forged segment (AR-014).
- **Storage.** A node's durable store is intact, or its corruption is detected by the storage integrity checks ([Storage PRD](./moonblokz-storage-prd.md)). A node whose store no longer yields its chain acquires like a joiner. The head mark (DEC-467) lies outside the slot hash, so the integrity checks do not cover it: its majority reading (DEC-486) needs five flipped bits to lose a mark, and such a loss can rewind a `final` block.

## 2. Node-local guarantees

Each holds for every honest node whatever the timing, the partitions or the adversary's share.

**Local finality.** A confirmation reported `final` (FR40: at least `H` deep, not disputed, on a chain at least `W` long, DEC-468) stays on the node's active chain while the node stays Ready. It also survives a restart that resumes Ready on the node's own store, once DEC-467 is built (Story 9.7); until then it does not (AR-030).
- In Ready, a switch reaches at most `D ≥ S_head − H + 1` (FR58, I-48), and a branch diverging at or below `S_head − H` is reclaimed (DEC-208). Once the chain is matured, a switch target's tip is at least `S_head` (DEC-154), so `S_head` never falls and the bound never moves down.
- At a restart, the rebuilt tree also holds branches Ready never adopted (heavier but shorter) and branches it reclaimed, whose bytes stay until their slots are reused. FR2 alone (DEC-464) can resume on one of them and lower `S_head` or rewind below the bound (AR-030). The head marks restore the old `S_head` as the marked top, the highest marked sequence: branches forking below the block `H` below the marked top are dropped, and only heads with a tip at least the marked top compete (DEC-467), so every candidate keeps every `final` block and the bound stays where it was.
- Exception: if the restart does not resume Ready on the node's own chain (the store no longer qualifies under FR2, or the FR3 pass over it fails), the node acquires like a joiner, and its earlier `final` confirmations carry no guarantee.
- Finality is node-local. Under a permanent fork, nodes on different sides hold different `final` histories (summary §16.18).

**Ledger validity.** Every state of a Ready node's active chain satisfies the ledger rules relative to the chain's base:
- supply changes only through the [summary §12](./moonblokz-blockchain-algorithm-summary.md#12-economics-supply-flows) flows (I-16, I-18), and no balance is negative (I-17);
- a complex transaction creates no value (I-19), and each UTXO output is spent once (I-28);
- no transaction is confirmed twice, and none can be re-included after its block leaves the window (I-20, I-22, I-45; summary §16.10);
- every spend carries its owner's signature (I-21).

The base is block #0 for a genesis-anchored chain. For a window-anchored join, the state below the anchor is trusted, not verified: balances, carried obligations, below-anchor UTXO references and pre-seed checks (FR3, summary §16.13). This is the chain's weak-subjectivity point. Attacks on it are acquisition capture, outside the threat model (AR-014).

**Equivocation accountability.**
- Two validly signed twins (same creator, sequence and parent; FR70) prove that their creator equivocated. The proof is a pair of headers with their payload hashes.
- An honest node never signs a second child of a parent (FR70, DEC-275), so the proof never implicates an honest node.
- A twin fact block records the conflict and penalizes the creator (FR71, FR72; I-43, I-44), also a round opener that signs two fact blocks at one position (DEC-483).
- The FR70 hold keeps a Ready node on its adopted twin only against a candidate whose first divergent block is that twin's twin. It is judged against the current active chain and keeps no conflict state (DEC-273, DEC-470). After a switch to a non-twin sibling that outranks the adopted twin, the held twin's branch can win by FR21 without a fact block; a restart, which does not know which twin came first, can do the same. No `final` block is lost, because twins lie within the switch bound, and the node held both twins, so their confirmations were reported disputed (FR40).
- An approved fact block for the conflict lifts the hold whichever twin it proves, so with three or more twins a node on a third follows the approved side (DEC-474).
- A divergence caused by a partition or by lost messages is attributable to no one.

## 3. Cross-node properties

None of these is a proven theorem yet; each states its condition and its current evidence (§4).

**Convergence.** Two connected honest Ready nodes adopt the same head, and from then on agree on every block at least `H` deep. Conditions:
- one branch stays heaviest under FR21 during the connected period;
- every honest node receives its blocks;
- it diverges from each node's active chain at `D ≥ S_head − H + 1` of that node;
- no twin conflict between them is still unresolved (FR70 hold).

It fails when a partition outlasts `W` blocks, or when both sides advance more than `H` blocks past their divergence point (AR-016, summary §16.14). Chain selection is path-dependent: the twin hold, trigger-only re-evaluation (FR22) and the bound measured from each node's own head. So "the same block set gives the same head" is not claimed. For example, a heavier branch the hold kept out stays unadopted after a switch to another sibling until its next trigger, usually its next block (DEC-470). A twin round resolves a conflict when it is detected in time on both sides; it leaves a permanent split when one side runs past `s + H − 1` before it learns of the twin (DEC-475), or when a second conflict falls inside a round's frozen run, which only due replays fill (DEC-476, DEC-484). DEC-464 closed one counterexample at restart (AR-029), DEC-467 another (AR-030).

**Creator share** (chain quality). The share of a window's blocks created by a coalition. No general bound is proven. The vote-model analyses bound the known strategies under the default parameters: vote concentration (AR-003), private branches (AR-020) and censorship capture (AR-022). Their residual is confirmations short of `final` (AR-020).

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
| Local finality | by construction (FR58 bound, DEC-208, DEC-154, DEC-467); unit tests; formal-model invariant | bound built; restart rule 9.7 (I-56); `final` reporting 10.1 (I-48); model: holds under DEC-467 (`moonblokz-model` #1), lost under DEC-464 |
| Ledger validity | Tier 1–3 checks and the FR3 pass ([operating model §5](./moonblokz-blockchain-operating-model.md#5-invariant-catalog)); unit tests | built per the invariant catalog |
| Equivocation accountability | FR70–FR72 checks; unit tests; formal-model invariant (the hold as specified, no `final` disputed) | the twin predicate, hold and fact-block validation built (6.12, 6.13); detection, the fact block, the twin run and DEC-474, DEC-480, DEC-483, DEC-484 8.6; model: holds; DEC-277 holds for one conflict detected in time (`moonblokz-model`, twin-round increment); with DEC-483 and DEC-484 the model's fact-block twins and run padding no longer split a conflict for good or break DEC-277's bound (`moonblokz-model` #5) |
| Convergence | formal model: temporal property under the connected-period fairness | planned (DEC-466) |
| Creator share | vote-model analyses ([risk register](./moonblokz-algorithmic-risk-register.md#analysis-models)); radio simulator | estimates |
| Liveness | analyses (AR-008, AR-021); radio simulator; formal model (`lifecycle.qnt`) | estimates; model: holds with honest nodes, a twin split with no strict-majority side freezes (O-053) |
| Approval safety | hypergeometric analysis (§3) | computed |

**Formal model (DEC-466).** An abstract model of the protocol in Quint, kept in its own repository, `moonblokz-model`. It runs in two modes: `quint run` samples random executions for quick checks, and `quint verify` (Apalache or TLC) checks every state up to a step bound.
- **First scope:**
  - the block tree with Stored / Connected / Active statuses;
  - FR2 (DEC-464), the FR21 order, the FR22 triggers, the FR58 bound and its reclaim;
  - the FR59 restart over a store that keeps deleted blocks until their slots are reused, and the twin hold (FR70–FR72).
- **Abstractions:** block values are abstract numbers, an approval is an abstract event, and the radio delays, drops and duplicates arbitrarily. Signatures are unforgeable creator identities.
- **Sizes:** 3–4 nodes, one adversary, `W = 6`, `H = 3`.
- **Calibration:** with FR2's rule before DEC-464, the model must reproduce AR-029 as a counterexample.
- **First results (`blocktree.qnt`, one node):** AR-029 reproduced; DEC-464 loses a `final` block at a restart (AR-030); the head-mark rule (DEC-467) keeps finality and AR-029's fix in 900 000 random runs. With twins added, finality, AR-029's fix, the FR70 hold as specified and DEC-274 hold in 30 000 random runs and in every state up to 4 steps (Apalache); the two residuals of DEC-470 are observations, not violations. With the twin round, DEC-277 (every unapproved side at most `s + H − 1`) holds for one conflict detected in time; three twins, late detection on one side and a second conflict inside a frozen run broke it, leading to DEC-474..476. The restart cases (`moonblokz-model` #4) found that rewriting the marks after a failed switch restore lets DEC-464 rewind a `final` block and that a lost mark does the same, leading to DEC-485 and DEC-486; with them, finality and no mark above the active head hold in 6000 random runs, including a crash in the middle of the rewrite. The lifecycle model (`lifecycle.qnt`, `moonblokz-model` #6; `N` nodes, deviations, twins, rounds and retries) keeps liveness with honest nodes in 100 000 random runs; with one equivocator it freezes every side of a split that has no strict-majority side (O-053, AR-016 (5)) and extends DEC-476 to one equivocation beside an honest deviation run (AR-016 (4)); two openers at one position converge.
- **Out of the model:** probabilistic properties and ledger arithmetic.
- **Timing:** it runs before Story 8.6's create-story, so its findings can still shape the twin run and the fallback.

## Related Documents

- [`moonblokz-blockchain-prd.md`](./moonblokz-blockchain-prd.md) — the authoritative rules every guarantee is derived from.
- [`moonblokz-blockchain-algorithm-summary.md`](./moonblokz-blockchain-algorithm-summary.md) — compact rule statement and the §16 security-relevant facts cited here.
- [`moonblokz-algorithmic-risk-register.md`](./moonblokz-algorithmic-risk-register.md) — threat-model boundary, the risks behind each condition, and the analysis models behind the estimates.
- [`moonblokz-blockchain-operating-model.md`](./moonblokz-blockchain-operating-model.md) — the invariant catalog (`I-n`) the guarantees rest on, with build state.
- [`moonblokz-decision-register.md`](./moonblokz-decision-register.md) — DEC-465 (this model) and DEC-466 (the formal model).
- [`moonblokz-simulator-concept.md`](./moonblokz-simulator-concept.md) — the radio simulator that measures the timing-dependent properties.
