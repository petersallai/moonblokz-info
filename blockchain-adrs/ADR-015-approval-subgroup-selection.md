# ADR-015: Approval Subgroup Selection

### Status
Accepted

### Context
The MoonBlokz approval process legitimizes deviations from the default creator-selection result (Algorithm 6 in `moonblokz-blockchain-algorythm.md`). It requires a configurable minimum number of support signatures, carried as aggregated evidence inside an approval evidence block.

Two related details had remained deferred in the article series and were called out as open gaps in `moonblokz-blockchain-implementation.md`:

- how the subgroup of nodes whose support signatures count toward an approval is chosen,
- and how the set of "active" nodes referenced by that selection is defined.

When `required_support` is at least majority of the whole active network, a subgroup concept is not needed: the approval naturally involves the whole active set. When `required_support` is below that majority, the subgroup must be chosen in a way that is deterministic across all honest nodes, independent from any single node's control, resistant to grinding attacks, and implementable under MoonBlokz's bounded embedded constraints.

### Decision

Approval subgroup selection uses a deterministic, seed-derived rendezvous-hash ordering over a well-defined active-node set, with a subgroup size chosen so that `required_support` is exactly a majority inside the subgroup.

#### Active-node set

A node is **active** at an evaluation point if, within that point's active-chain window, it created at least one block (of any payload type). Transaction initiation alone does not count (Project Lead, 2026-10-28; DEC-185): sleeping senders cannot sign and so cost approval liveness (AR-008), and an identity could join `A` for one transaction fee. Signing an approval evidence block does not count either (Project Lead, 2026-11-16; DEC-241): a signer is a subgroup member, so it was already in `A` at its own evaluation point; counting it would only prolong that membership, and would need the signer bitmap decoded again when its block leaves the window. The evaluation point is the deviation's parent `p − 1` for an approval and the twins' shared parent `P` for a twin round, so every node derives the same set (O-030 closed). With `vote_interest = 50` creation rotates, so for `N ≤ W` every voted node creates within the window and `A` covers the network; for `N > W` it is a sample of about `W` creators in which a coalition keeps about its population share.

The active set `A` is therefore derivable from active-chain state per ADR-003 and ADR-008, bounded by the `snake_chain` length, and does not require separately persisted membership state. It is kept as a per-node appearance counter, maintained as blocks enter and leave the window (Project Lead, 2026-11-10; DEC-213); Story 6.4 counts the block creators; no exclusion follows (below).

Neither penalty removes a node from `A`: the BC-FR72 equivocation penalty no longer excludes (DEC-279, amending DEC-165), and the BC-FR37 late-node penalty is a reset plus a hold at 0 with no exclusion (DEC-337, amending DEC-184 and DEC-185).

The subgroup is drawn from the **voting set** `A'` = `A` without the deviation's proposer and its originally-top node, the two parties to the decision; when `A'` is empty no approval can form (Project Lead, 2026-10-27; DEC-172).

#### Seed

```
seed = SHA-256( "MBSEED"  ‖  proposed_sequence  ‖  circulating_currency(p − 1)  ‖  proposer_node_id )
```

- `circulating_currency(p − 1)` is the money on the chain after block `p − 1` — every balance plus every available UTXO amount inside the active-chain window (DEC-304), taken as `min(total, u64::MAX)` of an exact total (DEC-387) — the Story 7.6 projection, maintained per block and identical on every node holding `p − 1` (Project Lead, 2026-10-28; DEC-192). Below the live position it is the live total minus the per-block deltas of at most `H` blocks, walked at each evaluation (DEC-317, DEC-386).
- It replaces the tail block's hash, which its creator could vary freely (transaction order, comments) and so grind for a subgroup it controls (AR-013). Within a block the total moves only through deterministic minting and burning and through registrations, whose price is burned; a creator can vary the seed only by including or leaving out pending registrations, usually one or two variants, and each sybil registration it adds for more variants costs the full registration price.
- The seed is known only once `p − 1` is fixed, where the tail hash was known `W` blocks ahead.
- `proposed_sequence` keeps proposals at different positions apart; `proposer_node_id` binds the seed to the proposer; the domain tag separates it from the twin-round seed.
- On a window-anchored FR3 candidate the pass does not maintain the total (it is not served as chain-info there, DEC-340), so subgroup checks of approval evidence blocks whose evaluation point lies in the segment's first `W` positions are trusted there, like other pre-window state (DEC-107). Once `p − W ≥ a` and the roster is known, the subgroup check is exact: `A'` comes from the segment's headers, the total is recounted at the check's own position from the window (DEC-385), and every key is seeded there by FR50 (a signer without one, possible only on a segment that breaks FR50, leaves the aggregate unchecked); the aggregate is verified with it. Only the approval evidence's vote projection (the order at `p − 1`, `supporter_vote_sum`, the late-node list) waits until, at `p − 1`, every node's vote is seeded — evaluated at run time from the pass's seed state, always by `p − 1 ≥ a + H + W − 1` (FR50 then seeds every vote above `a + H`, DEC-388) — and is trusted before, apart from the late values of nodes the pass knows (DEC-396, DEC-397). A twin round's subgroup is checked the same way under its carried round index, which its opener's form and the watermark bound (DEC-398). A genesis-anchored segment is always exact (DEC-262).
- Built in Story 7.6 (DEC-384..388): the DEC-212 fixed-value stub, which made the seed vary only with `p` and the proposer, is retired before Story 8.5 enables production emission. Until Story 9.5 binds carry-forward amounts, a creator can still steer the total through an unbound carry-forward; no working chain exists before then (DEC-392).

#### Subgroup selection

For every active node `n`, compute a deterministic 64-bit ordering key:

```
node_value(n) = ( SHA-256(seed ‖ node_id(n))  mod 2³² ) · 2³²  +  node_id(n)
```

- `node_id` is a fixed 32-bit value, so the full `node_value` fits in 64 bits with a deterministic tiebreaker.
- Upper-32-bit collisions are statistically negligible at expected active-set sizes and are broken deterministically by the 32-bit `node_id`.

The subgroup is the `m` nodes of `A'` with the smallest `node_value`. Growing `m` only adds members (monotonicity), which preserves earlier selections if a wider subgroup is ever needed.

#### Subgroup size

```
r_eff = min( required_support ,  ⌊|A'| / 2⌋ + 1 )
m     = min( 2 · r_eff − 1 ,  |A'| )
```

- `r_eff` is a strict majority of the subgroup at every size, so two quorums for conflicting outcomes always share a member.
- In a large network `r_eff = required_support`, which is therefore a cap; in a shrunken network the subgroup becomes the whole voting set and the approval needs its simple majority. Before 2026-10-27 the threshold stayed `required_support` while `m` was capped at `|A|`, so no approval could form when `|A| < required_support`, and between `required_support` and `2·required_support − 1` it was a supermajority (DEC-172).

#### Encodings

SHA-256 is the hash. Integers inside a preimage are little-endian, ASCII tags carry no terminator, and `SHA-256(…) mod 2³²` reads the digest as a big-endian unsigned integer, so it is the digest's last 4 bytes, big-endian — the knowledge base's single rule for a digest as a number (Project Lead, 2026-11-11; DEC-218):

| Preimage | Layout | Bytes |
|---|---|---|
| seed | `"MBSEED"` ‖ `proposed_sequence` u32 ‖ `circulating_currency(p − 1)` u64 ‖ `proposer_node_id` u32 | 22 |
| `node_value` hash input | `seed` (32 B) ‖ `node_id` u32 | 36 |
| signed support content (BC-FR12, BC-FR26) | `"MBSUP"` ‖ `proposer` u32 ‖ `deviation_sequence` u32 ‖ `deviation_block_hash` (32 B) | 45 |

The twin-round seed follows the same rules.

#### Chain-config invariant

Only the supporters that actually sign are written into the approval evidence (exactly `r_eff`, one per subgroup rank: the proposer writes it and a validator requires it; DEC-236, DEC-347, BC-FR27), so the crypto aggregation ceiling constrains `required_support`, not `m`:

```
required_support ≤ MAX_AGGREGATED_SIGNATURES(backend)
```

`m` therefore has no direct crypto cap; it is bounded only through `required_support` and through `|A|`. `MAX_AGGREGATED_SIGNATURES` is backend-dependent (see the crypto documents).

#### Fallback when an approval cannot collect enough support

If an approval cannot collect `r_eff` signatures in time, the subgroup is **not** widened. Instead, the existing grace-period expansion (Algorithm 5) admits the next-ranked creator candidate, which starts a new approval with its own freshly derived subgroup. Approval fallback therefore stays aligned with the existing grace-period mechanics and does not duplicate them.

### Consequences

#### Positive
- Deterministic and verifiable from active-chain state alone, without persisted membership or external randomness.
- No cheaply grindable inputs: the proposer cannot bias the subgroup, and a creator moves the seed's currency only through the registrations it includes, whose price is burned (DEC-192; AR-013).
- Self-capping for small networks: `m = |A'|` and a simple-majority threshold when the voting set is below the normal subgroup size.
- Monotonic in `m`, which keeps this ADR compatible with any future mechanism that needs to widen a deterministic ordering.
- Aligns with ADR-003 (authoritative vs. derived state), ADR-005 (Chain Knowledge Core orchestration), PRD FR55 (vote module scope vs. external `scoring_module`), and ADR-008 (active-chain-centered local queries).
- Aligns with the bounded-aggregation principle from `moonblokz-crypto-concept.md` by treating the crypto ceiling as a hard chain-config bound.

#### Trade-offs
- The "active node" definition is per-branch, so in rare multi-branch situations each branch computes its own subgroup. This is consistent with the active-chain-centered model but must be remembered when reasoning about chain switches.
- Chain-config validation must know the active crypto backend in order to reject `required_support` values that exceed that backend's `MAX_AGGREGATED_SIGNATURES`.
- A newly registered node becomes "active" only once it creates a block within the window; its registration, transactions and signatures alone do not count (DEC-185, DEC-241).

### Alternatives considered

- **Modulo-class partitioning on a seed**: cheap, but does not give a precise `m`, so the "50%+1 inside the subgroup" invariant is hard to preserve.
- **Threshold-based sortition (hash < target)**: elegant and Algorand-style, but produces a probabilistic subgroup size that conflicts with the deterministic `m`-from-`required_support` derivation.
- **Seed = SHA-256(past\_anchor ‖ proposer ‖ proposed\_block\_hash)**: rejected because the proposer can grind the proposed block's content (transaction ordering, optional fields) to bias the resulting subgroup. Including the proposed block hash in the seed opens a grind surface rather than strengthening the commitment.
- **Late-binding signature-modulo membership**: deciding subgroup membership from `support_message_signature mod N` would conceal subgroup identity until support messages arrive, raising the cost of selective targeting (jamming, isolation, DoS) against members whose identities are otherwise predictable as soon as the proposer is known. Rejected because the criterion is verifiable from each individual support message but is not reconstructible from the BLS-aggregated approval evidence block, since per-supporter signatures are absorbed by aggregation; only Schnorr `MultiSignature` evidence (which retains per-supporter signatures) preserves the audit path, at the cost of forfeiting the BLS profile's compact-evidence advantage. The scheme also yields a probabilistic `m`, sharing the precision concern of the modulo-class partitioning and threshold-based sortition variants above.
- **In-subgroup expansion fallback (widen `m` when signatures are insufficient)**: rejected because MoonBlokz already has a grace-period expansion mechanism. Duplicating it inside the subgroup concept would blur two responsibilities.

### Follow-up implications

This decision left three items to later design work. Two are settled: the approval evidence payload layout (DEC-195) and the chain-config check `required_support ≤ MAX_AGGREGATED_SIGNATURES(backend)` (§6 check 3, DEC-075, built in Story 6.4). Still open is the interaction between the subgroup rule and the detailed grace-period progression, particularly for back-to-back approvals under `snake_chain` precedence (Algorithm 18; Story 8.5).

The BC-FR71 twin round reuses this selection with a domain-separated seed bound to the conflict and the round index, `SHA-256("twin" ‖ s ‖ circulating_currency(P) ‖ c ‖ k)` (DEC-192, DEC-277), over the active set at the twins' shared parent `P`, without the equivocating creator `c`; both sides of the conflict draw the same subgroup in a round, so with `r_eff` a strict majority at most one side is approved. Because its signers are a bitmap over the subgroup positions, the active set must be bit-identical on every node; the evaluation point and membership rule above make it so (DEC-185). The round-opening fact block carries the ranked subgroup, because `A` at `P` cannot be recomputed once the head passes `s + H − 1` (DEC-278), and the round index `k`, which keys a member's one support per round (DEC-283).
