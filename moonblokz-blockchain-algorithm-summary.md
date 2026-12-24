# MoonBlokz Blockchain Algorithm Summary

A compact, implementation-free restatement of the blockchain consensus and ledger algorithm, written as self-contained input for adversarial analysis (attack surface, weaknesses). It is **not authoritative**: on any divergence the [Blockchain PRD](./moonblokz-blockchain-prd.md) wins, then the [ADRs](./blockchain-adrs/ADR-INDEX.md), the [Configuration Module Specification](./moonblokz-configuration-specification.md) and the [Blockchain Algorithm Model](./moonblokz-blockchain-algorythm.md). Source tags: `[FRn]` = Blockchain PRD, `[ADR-n]` = blockchain ADR, `[DEC-n]` = [Decision Register](./moonblokz-decision-register.md), `[OG-n]` = [Open Gaps Register](./moonblokz-open-gaps-register.md), `[config §n]` = Configuration Module Specification, `[crypto]` = [Crypto Algorithm Model](./moonblokz-crypto-algorythm.md), `[I-n]` = [Operating Model](./moonblokz-blockchain-operating-model.md) invariant. §15 lists the open specification gaps; §16 lists security-relevant facts, stated without evaluation.

## 0. System model

- Nodes: constrained devices on lossy, low-bandwidth broadcast radio (LoRa-class); partial, delayed, conflicting knowledge; no global clock — each node has only a local monotonic clock.
- Identity by sponsorship: a node exists only after an existing node registers its key and pays `registration_price`. Node ids are contiguous, stride-1, never reused.
- Consensus class: leader-based, vote-weighted, best-effort / eventually consistent; branch selection is a heaviest-branch rule over vote-derived block values. No PoW/PoS, no BFT finality.
- Bounded history: each node retains a sliding window of `W` active-chain blocks plus a verification horizon of `H` blocks below it; essential state is re-emitted at the head before it drops (`snake_chain`).
- Explicit non-goals: radio flooding/jamming by a stronger adversary; physical isolation with controlled misinformation ([Concept](./moonblokz-blockchain-concept.md) §Security Framing); chain-internal recovery from long disconnection [FR60, OG-006].

## 1. Notation and primitives

- Symbols follow the [PRD Notation section](./moonblokz-blockchain-prd.md#notation): the fixed `W`, `H`, `S_head`, `S_tail`, `D`, `a` and the mechanism legend; other letters are bound where they appear.
- Hash: SHA-256, written `SHA-256(…)`; `hash(b)` is a block's hash. Hash order in tie-breaks: digest as big-endian unsigned integer.
- `Sig` = one build-time backend (crypto notation of the [Crypto Algorithm Model](./moonblokz-crypto-algorythm.md) in the sub-bullets: `e`, `k`, `q`, `r`, `s`, `m`, `P`, `R`, `G` are BIP-340 / BLS letters there, not the legend's) (built in Story 6.16): Schnorr = BIP-340 over secp256k1 (pk = 32 B x-only, even-y; sig = `r ‖ s`, 64 B, big-endian) or BLS12-381 in the IETF proof-of-possession suite, `bls-min-sig` (pk 96 B, sig 48 B) or `bls-min-pk` (pk 48 B, sig 96 B); BLS on the chain is built in Story 6.17 (every wire layout derived from these sizes, DEC-251; the chain names its scheme, ID 33, DEC-252). `MAX_AGG = 50` aggregated signatures [crypto, DEC-235, DEC-247].
  - Schnorr sign: BIP-340 with `aux_rand = 0` (deterministic), `e = H_tag("BIP0340/challenge", r ‖ pk ‖ m) mod q`, `s = k + e·sk mod q`. Verify: BIP-340 (`R = sG − eP` not the identity, even y, `x(R) = r`).
  - Schnorr aggregate (one message `m` for all signers): `seed = H_tag("MoonBlokz/aggregate", r_1 ‖ … ‖ r_k ‖ P_1 ‖ … ‖ P_k ‖ m)`; `w_i = (H_tag("MoonBlokz/weight", seed ‖ i u32) mod (q − 1)) + 1`; `s* = Σ w_i s_i mod q`; artifact `(count u16 BE, s*, r_1..r_k)`, `34 + 32k` B, `count ≥ 1`. Verify the full point equation `s*G = Σ w_i R_i + Σ w_i e_i P_i`; signer order is part of the artifact [DEC-194, DEC-235].
  - BLS aggregate: `σ = Σ σ_i`, verified against `Σ P_i` (FastAggregateVerify), constant 50 B (min-sig) or 98 B (min-pk); rogue-key safe only with a verified proof of possession per key [DEC-248].
- `S_head`, `S_tail` (oldest active block; `0` until the chain reaches length `W`); `W` = active-chain window length (chain configuration); `H ∈ [1, W − 1]` = verification horizon and maximum switch depth, chain configuration `verification_horizon` (default 50), identical on every node; horizon blocks keep the active-path flag but lie outside the window [FR48, FR58, DEC-160, DEC-206, DEC-207].
- `max_known_node_id` watermark: node `n` exists ⇔ `n ∈ [0, max_known_node_id]`.
- `av(n)` = accumulated vote (u32, checked arithmetic); the parameters `vote_scale` and `vote_interest` are written out.
- `pk0` = node #0 public key, compiled into every node (immutable trust anchor) [FR69].

## 2. Data model (binary, little-endian)

**Block** `b = (header, payload)`, `|b| ≤ block_size_limit ≤ MAX_BLOCK_SIZE`, the build's block capacity (2015 B on the reference tier) [DEC-220, DEC-227, DEC-419].
Header: `version u8 (=1) | sequence u32 | creator u32 | mined_amount u32 | payload_type u8 | consumed_votes u32 | first_voted_node u32 | consumed_votes_from_first_voted_node u32 | previous_hash [32] | signature`; `58 + |sig|` = 122 / 106 / 154 B (Schnorr / min-sig / min-pk) [DEC-251].
- `hash(b) = SHA-256(bytes(b))`, signature bytes included.
- `signature = Sig_{sk(creator)}(header before the signature field ‖ SHA-256(payload))`, 90 bytes under every scheme [FR70].
- `sequence(b) = sequence(parent) + 1`; `sequence = u32::MAX` is always invalid; the sequence never wraps [FR53, DEC-533].
- `payload_type ∈ {1 transaction, 2 balance, 3 chain-config, 4 approval evidence, 5 twin fact block}`.

**Transaction block** (type 1): `count u16` (a protocol bound of 65 535 per block), then transactions, each starting `type u8 | vote u32`. A transaction block never holds both a registration and a complex transaction [FR6, FR9 Tier 1].

- **Node transfer** (101 / 85 / 133 B): `anchor u32, initializer, receiver, amount u64, fee u32, comment u64, sig`; `sig = Sig_{sk(initializer)}(transaction bytes, sig zeroed)`, covering `type` and `vote`.
- **Registration** (193 / 225 / 273 B): `anchor u32, initializer, new_node_id, registration_price u64, fee u64, new_pk, new_key_sig = Pop_{sk_new}(new_pk), sig = Sig_{sk(initializer)}(transaction bytes, sig zeroed, new_key_sig present)`, `Pop` the proof of possession [DEC-248]. The anchor follows the node transfer's window rules [DEC-356].
- **Complex transaction**: `in_count u8, out_count u8`, inputs, outputs (≥ 1 output; UTXO outputs per block ≤ `max_block_utxo_output`).
  - UTXO input: `(block_sequence u32, output_index u16, amount u64, sig)`. `sig` is by the key equal to the referenced output's address, over the whole transaction with every input signature zeroed [DEC-196]. `output_index` = position in block `block_sequence`'s UTXO-output stream (UTXO outputs only, transaction order, output order) [ADR-016, DEC-131].
  - Balance input: `(anchor, initializer, amount, comment, sig)`, sig "over this input and all outputs".
  - UTXO output: `(address = owner pk, amount)`, the raw key on every scheme [DEC-253]. Balance output: `(receiver u32, amount)`.
  - `fee = Σ in − Σ out ≥ 0`. Zero inputs ⇒ valid only as a `snake_chain` carry-forward (§10.3).

**Balance block** (type 2): `count u32, max_node_id u32` (= the chain-global `max_known_node_id` at this sequence), entries `NodeInfo = (owner u32, balance u64, vote_count u32, public_key)` (48 / 112 / 64 B, so 39 / 16 / 28 per block) holding the owner's state at `sequence − 1`.

**Chain-config block** (type 3): `count u16, {key u8, len u8, value}*, content_sig = Sig_{sk0}(content region)`. Key bit 7 = literal/bytecode, bits 0–6 = parameter id ∈ [1, 126]; content is an override set over code defaults; an unknown id ⇒ reject. Bytecode values run on a deterministic, fuel-bounded VM; failure falls back to default, then fallback literal. Configuration is immutable for the chain's lifetime and every chain-config block is byte-identical [FR7, FR8, FR17, config §3–§5].

**Approval evidence block** (type 4), little-endian: `supporter_vote_sum u64 ‖ deviation_sequence u32 ‖ m u8 ‖ signer bitmap (⌈m/8⌉ B over the subgroup ranks, LSB-first) ‖ aggregated signature (signers in rank order) ‖ late_count u16 ‖ late-node entries (u32 id, u32 vote)`; bound to the deviation by the signed content `"MBSUP" ‖ x ‖ p ‖ hash(d)` [FR27, DEC-195, DEC-241, DEC-242].

**Twin fact block** (type 5): the other twin's full header and payload hash (the proof; `c`, `s`, `hash(P)` are its fields); `c`'s accumulated-vote snapshot; a fixed size, no round [FR71, DEC-278, DEC-504].

**Support message** (off-chain): `(supporter_id, proposer_id, deviation_sequence, deviation_block_hash, sig)`; signed content `"MBSUP" ‖ proposer ‖ deviation_sequence ‖ deviation_block_hash` [FR12, FR26, DEC-187].


## 3. Node state

- Durable (authoritative): `node_id`, private key (outside the module), locked chain-config, retained blocks, each with a head mark set at the end of the call that makes it the active head [FR59, DEC-467, DEC-582]. A slot that fails its integrity check, or that holds a block and reads as empty, is released at the end of the call and its block fetched again; if it was on the active chain, the node goes to Collecting [DEC-584, DEC-616], and the next tick re-enters if FR2 has a pick [DEC-587]. A deleted block's bytes stay until its slot is reused, so a restart re-admits them.
- Derived (recomputable from the window, per-block invertible) [FR34]: `balance(n)`, `av(n)`, `id → pk`, `max_known_node_id`, `seed_source_sequence(n)`, and per-block available-UTXO bitfield, one bit per UTXO output of a block (1 ⇔ output exists and is unspent on the active chain) [ADR-016, DEC-132]. Creator order = sort by `(av desc, id asc)` [FR38].
- Block tree with statuses Stored / Connected / Active; bounded `chain_heads` table of all tips, with `branch_value` for Connected/Active heads [FR18, FR19].
- Mempool: non-durable, per node, randomized eviction; not consensus-relevant [FR30–FR33].

## 4. Lifecycle

`Collecting → Processing (the FR3 pass) → Ready`; a failed pass returns to Collecting; a restart always re-enters Collecting, and so does a chain switch whose restore fails [FR1–FR5, FR59, DEC-205].

- **Collecting**: store every parseable block passing Tier 1; recover missing parents (≤ 1 request per tick, to the most-overdue Stored head, under per-head retry and global minimum-emit throttles) [FR19, FR46]. Stop when a continuous segment is (genesis-anchored ∨ length ≥ `W + H`) ∧ contains a chain-config block (DEC-177); inside one tree (candidates sharing their earliest block) keep the FR21-best — branch value of the header claims above that block, then tip size, then tip hash — then choose across trees `argmax tip.sequence`, tie `argmin tip.hash` [FR2, DEC-464]. Over a matured chain the marked top (the highest marked sequence) is the old `S_head`: blocks known to fork below the block `H` below the marked top are dropped and only heads with a tip at least the marked top compete [FR59, DEC-467].
- **Config commitment**: the first chain-config block whose `content_sig` verifies against `pk0` and which the configuration module accepts is loaded tentatively; before Ready the candidate's configuration must byte-match it, then it is durably locked (set-once). Chain-config-derived failures invalidate blocks only after the lock, except the UTXO-reference `W` bound and the per-block UTXO-output cap [FR8, FR9, DEC-129, DEC-133].
- **The FR3 pass** (one forward pass, non-resumable) [FR3, FR6]: backward-mark the candidate; preload its configuration (all its chain-config blocks byte-identical); forward-rebuild all derived state; validate every block and transaction.
  - Seeding: a node is seeded from its earliest in-segment balance entry, else its in-segment registration. **Pre-seed rule**: checks depending on a node's state before its seed are auto-accepted; structural, config-derived and UTXO-reference checks still run.
  - Window-anchored candidate: replay obligations whose dropping block precedes the segment are trusted; a UTXO input referencing a block below the anchor is trusted (declared amount included) if `≤ W` back, invalid if further [FR3, FR6, DEC-129].
  - Window-anchored candidate with earliest block `a`: a node's `av` is seeded only from its first seed source at or after `a + H`, and checks that depend on its `av` are auto-accepted before it; the `W + H` length gives every node such a seed [FR3, DEC-177]. The pass evaluates the FR48 binding wherever the dropped block lies in the segment (window-anchored: from `a + W`), and a skipped replay is exact evidence of invalidity [FR3, DEC-204].
  - `max_known_node_id` starts from the earliest balance block's `max_node_id` (0 at genesis).
  - Failure ⇒ atomic discard of the working state; delete the earliest offending block and its descendants (for a check on a whole stretch: its last block, DEC-577; if unidentifiable: the candidate head only); reload a lost tentative configuration from a retained block [DEC-578]; return to Collecting [FR5].
- **Ready**: intake, extension, branch selection, block production, approval.

## 5. Block intake and validity

Outcome ∈ {Accepted-new, Already-known, Invalid-evidence, Out-of-window, Deferred} [FR10]; duplicate key `(sequence, hash)` [FR11].

- **Out-of-window** (Ready only): `S_new ≥ S_head + W`, or `S_new ≤ S_head − H` for a block not already known (outside the switch bound; covers `S_new < S_tail`) ⇒ discarded, not stored; the forward case is logged as long-disconnect [FR60, DEC-208].
- **Tier 1** (block bytes + locked configuration; failure ⇒ not stored; the list is exhaustive) [FR9, FR16]: version; payload schema; `|b| ≤ block_size_limit`; chain-config content equals the lock; Ready-phase window membership; `max(0, s − W) ≤ anchor < s` for node transfers and every balance input (the FR3 pass checks the lower bound before the lock, DEC-174); no-self-vote; complex transactions with inputs: `Σ declared in ≥ Σ out` without u64 overflow; registration / complex-transaction exclusion; `new_key_sig` valid; anchor checks (`new_node_id = 0 ⇒ new_pk = pk0`; balance entry `owner = 0 ⇒ pk = pk0`; `content_sig` valid against `pk0`); `sequence ≠ u32::MAX`; UTXO-output cap; UTXO `block_sequence < s` [DEC-196]; exact payload framing [DEC-256]; approval evidence structure (`m`, 1 to `MAX_AGG` signers, no bitmap bit `≥ m`) [FR27].
  - The creator signature is exact evidence of invalidity in Ready phase for a direct extension of the active head with a derivable key, and for any block whose creator's key is branch-independent (node 0, or seeded at or below `S_tail`). Otherwise signature checks are opportunistic (a failure does not invalidate) and the decision waits for Tier 3. A verified block is marked and not verified again [FR9, DEC-157].
  - Header vote form: `first_voted_node = c` ⇒ `consumed_votes_from_first_voted_node = 0`; otherwise `consumed_votes ≤ consumed_votes_from_first_voted_node` [FR9].
  - For a Ready-phase direct extension, also exact evidence of invalidity: a carry-forward failing §10.3 (i)–(vi); in every phase, more than one zero-input complex transaction in a block, or one with a balance output or a non-zero vote [DEC-546, DEC-547]. For any block whose parent is held: the Tier 2 run and clean-slot rules [DEC-261].
- **Tier 2** (Connected: ancestry reaches the active chain; lookups only): locked configuration at the block's sequence (fee policy, price, custodian fee, approval threshold); `mined_amount = mining_reward`; UTXO input's `block_sequence` retained, `output_index` in range, declared `amount` equals the output amount; `new_pk` unique; structural `snake_chain` checks (the `D − W` reference is retained for every switchable branch, FR58); the deviation-run rules (§9 Approval evidence) and the clean slot (§10.1), judged at intake for every block whose parent is held, at connect otherwise and in every forward step [DEC-261, DEC-265].
- **Tier 3** (Active: replay of derived state, via the FR3 pass, chain-switch replay or a Ready head extension): `consumed_votes`, `first_voted_node`, `consumed_votes_from_first_voted_node` match the projected vote state; creator credit; NodeInfo equals the state at `s − 1`, `max_node_id = max_known_node_id` and `max_node_id < max_node_count` [DEC-228]; every rule of §6; every referenced output's available-UTXO bit is 1; carry-forward state; replay presence and order; approval evidence (`m`, subgroup membership, count = `r_eff` (DEC-347), recomputed `supporter_vote_sum`, late-node list, the aggregate last; a block whose signature checks passed is marked and not re-checked) [DEC-259, DEC-263]; twin fact block (own twin and proof header, `s ≥ S_tail`, one per `(c, s)` in the window, the snapshot) [FR71, I-43]; creator entitled — top, admitted fallback or proposer [I-10].
- **Pacing soft-fail** (Ready intake, every transaction block, one carrying a carry-forward included; chain-config and balance blocks are exempt [DEC-521]): `fill(b) < θ·block_size_limit` ∧ `arrival(b) − t_accept < inter_block_interval`, where `t_accept` is the local time the parent, the active head, was accepted as head (DEC-444) ⇒ judged first, then Deferred and released by the tick after the remainder; not invalid [DEC-455, DEC-456].
- Ready-phase direct extension: validated before storing; valid ⇒ Stored → Active and becomes the head; invalid ⇒ not stored. Stored children of the new head are then applied, lowest hash first ([Algorithm Model](./moonblokz-blockchain-algorythm.md) §Ready phase, FR16).
- Invalid ⇒ the block and its descendants are deleted, only through a closed list of deletion paths [FR5, FR9, FR19].

## 6. Transaction validity (inclusion in a block at sequence `s`)

Common: every referenced id (initializer, receiver, balance-input initializer, balance-output receiver, `vote`) lies in `[0, max_known_node_id]`. No-self-vote: `vote ≠ initializer` (node transfer, registration) and `vote ≠` any balance-input initializer (complex transaction); permanent exemption `initializer = 0 ∧ vote = 0`; `vote = 0` is always a valid target; block #0 is exempt [FR6, FR37, FR54].

- Node transfer: `max(0, s − W) ≤ anchor < s`; `balance(init) ≥ amount + fee`; sig valid; key `(init, recv, amount, anchor, comment)` not already confirmed on the candidate chain — an exact scan of the block and of its ancestry down to one above its highest reference, never below the window, block #0 included while `s − W ≤ 0`, non-transaction blocks unread, a window-anchored pass stopping at its segment start [DEC-349]; `min · size ≤ fee ≤ max · size` over the integers, `size` = serialized length in the payload [FR56, DEC-181].
- Registration: `max(0, s − W) ≤ anchor < s` [DEC-356]; `balance(init) ≥ price + fee`; `new_node_id = max_known_node_id + 1`, strictly sequential within a block, and `< max_node_count` [DEC-228]; `new_pk` unique on the chain; `new_key_sig` and sig valid. Effect: `max_known_node_id += 1`, bind `id → pk`, burn `price`.
- Complex transaction with ≥ 1 input: each UTXO input `(block_sequence, output_index, amount)` has block `block_sequence` on the active chain with `s − W + 1 ≤ block_sequence < s` [DEC-196], its available-UTXO bit set, and a declared `amount` equal to the referenced output's; each balance input has `max(0, s − W) ≤ anchor < s` and sufficient balance; UTXO inputs name distinct `(block_sequence, output_index)` (Tier 1) [DEC-359]; every sig valid; `Σ in ≥ Σ out`; no negative balance; with no UTXO input, the ordered balance inputs `(init, anchor, amount, comment)` not already confirmed (outputs, `vote`, signatures excluded; a UTXO input's spent bit guards the rest) [DEC-354]. Effect: clear each referenced output's available-UTXO bit; set the block's own output bits.
- Mempool intake (Ready only) [FR14]: `anchor ≥ S_tail` (registrations too); a highest reference `> S_head + W` ⇒ Rejected [DEC-357]; UTXO `block_sequence > S_tail` [DEC-196]; unknown `vote` target below `max_node_count` ⇒ Deferred, never Rejected, any id `≥ max_node_count` ⇒ Rejected [DEC-359]; no input or more UTXO outputs than `max_block_utxo_output` ⇒ Rejected [DEC-360]; competing spends admitted. Uniqueness keys: the node-transfer tuple above; a registration's `new_pk`, whatever `new_node_id` [DEC-352], in the mempool `(new_pk, init)` [DEC-358]; a balance-only complex transaction: the ordered balance inputs, one with a UTXO input: its exact bytes [DEC-354]. First match decides: per-transaction Tier 1 at `max(S_head + 1, highest reference + 1)`, a reference `≥ S_head + 1` capping the outcome at Deferred [DEC-357], mempool key search, window duplicate scan, then the shared step dry-run for `S_head + 1` at the head's post-state, undone exactly, signatures before every deferrable check with a known key [DEC-350]; a spent UTXO with no equivalent ⇒ Deferred [DEC-353]; a UTXO amount or address-signature mismatch ⇒ Deferred if `block_sequence ≥ S_head − H + 1`, else Rejected; a registered-key signature is judged on the active chain [DEC-361]; fee or price failure ⇒ Rejected, a later-slot registration ⇒ Deferred [DEC-355]. Its block-level counterpart is `anchor ≥ max(0, s − W)`, the parent's tail, so an admitted entry stays includable in the next block [DEC-174].

## 7. Vote dynamics and creator selection

For every accepted block `b` with creator `c`, in order [FR37]:
1. `∀ n: av(n) += min(⌊av(n)·vote_interest / vote_scale⌋, vote_scale)` — anti-capture interest, `c` included.
2. `∀ n ∈ {tx.vote : tx ∈ b}`, carry-forward excluded: `av(n) += vote_scale` once, however many transactions name `n` (DEC-176), unless `n` is in an FR72 credit drop or a late-node hold at `b` (DEC-279, DEC-337).
3. `av(c) := 0`. A deviation block additionally sets `av(first_voted_node) := 0`.
4. Liveness credit: if `s ≥ H` and `vote_interest > 0`, the creator `n` of block `s − H` gains `av(n) += ⌈vote_scale/vote_interest⌉`, unless `n = c`, `n` is in a late-node hold or its FR72 credit drop, `b` is a twin fact block naming `n`, or `b` is a deviation block whose `first_voted_node` is `n` [DEC-178, DEC-279, DEC-337, DEC-342]; `n` is read from block `s − H`'s header [DEC-339].
5. Overflow of any `av` ⇒ the block is invalid.

Header snapshots: `consumed_votes(b)` is `av(c)` after step 1 and before step 2. A deviation block's `consumed_votes_from_first_voted_node` is that node's value at the same point; it is verified at Tier 3 and used to undo the penalty, but it adds no branch value. So a block's own credits never enter its value, while step 3 still wipes the credits `b` gave `c` [FR37, DEC-156].

The expected creator after block `s` is the top of the creator order; zero-vote nodes are included, so node 0 leads in the all-zero state; no node is left out [FR38, FR44, DEC-337]. An approval evidence block `e` resets its late-node list, `u` first, to 0, and those nodes stay at 0 (no step-2 or step-4 credit) for `e + 1 … e + min(H, 255)` [DEC-184, DEC-337, DEC-344]. A twin fact block also sets `av(c) := 0` for the equivocating creator, and in the `H` blocks after it, `f + 1 … f + H`, votes for `c` credit nothing [FR72, DEC-279]. The vote target is chosen outside the chain by the transaction creator (radio scoring module) and is validated only for existence and no-self-vote [FR55].

## 8. Block production

- Ordinary block when `mempool_fill ≥ θ·block_size_limit`, or `inter_block_interval` elapsed ∧ ≥ 1 includable transaction. Empty blocks are never produced; no traffic means no blocks, and the stall is not an error [FR45].
- Replay obligations (§10) are emitted as soon as the node is eligible (top, admitted fallback or proposer), without fill or timer wait, and take precedence over ordinary content and over approval evidence emission [FR45, FR49]; a carry-forward block is paced like ordinary content but made with an empty mempool too (DEC-521), and inside a run it holds the carry-forward only [DEC-548].
- Content order: replay first, then fee per byte, own transactions first, `hash_crc32`, bytes. `mined_amount = mining_reward`.

## 9. Fallback and approval

**Grace expansion** [Algorithm 5, FR44, FR47]: after `k` local expiries the admitted set is the top `k + 1` of the creator order. Expiry changes no vote and does not shift the order; the original top may still produce at any time, and its block is never lower in value than an approval-less deviation branch (equal votes tie). The first expiry fires at `t_exp + grace_period_window_ms` (4 min by default) and each further one `grace_period_step_ms` later (15 min, about one approval round; DEC-203), where `t_exp = min(t_fill, max(t_accept(p − 1) + inter_block_interval, t_first))` is the expected creation time from the local mempool, and no expiry runs while nothing is includable [DEC-186]; the expansion has no bound and continues while approvals at `p` are pending, so a slow or failed round may overlap the next, and branch value decides; an expiry re-evaluates support for the admitted rank's held candidates, once each [DEC-491]. The schedule lives while the active block at `p − 1` stays the same block [DEC-489]; a fallback whose head is another's approval-less deviation re-proposes it on `p − 1`, a twin fact block included [DEC-493, DEC-505]. Admission gates only local creation and support, never block validity [FR47, DEC-183].

**Deviation block** `d` at sequence `p` by an admitted `x ≠ u` (`u` = top at `p − 1`): `first_voted_node = u`, `consumed_votes` = `x`'s value after step 1 of §7; on acceptance `av(x) := 0` and `av(u) := 0` [FR28, FR37]. It is accepted immediately as an active extension. `u` is the top, so `av(x) ≤ av(u)`, and `v(d)` never exceeds the normal block `n` that `u` could create at `p`. An approval-less deviation branch therefore cannot overtake the normal branch, and equal votes tie [FR21, FR28, DEC-156].

**Late-node penalty** [FR27, FR37, DEC-184, DEC-337]: the approval evidence block of a deviation by `x` at `p` lists, in creator order at `p − 1`, the nodes ranked above `x`, `u` first, each with its accumulated vote, as many as fit (69 at `r = 40` with Schnorr, DEC-242; room for `u` by configuration check 20, DEC-345). Each listed node is reset to 0 (restored from its listed value on undo) and held at 0 (no credits, no liveness credit) for the `min(H, 255)` blocks after the approval evidence block, without leaving the creator order or `A`, so one approval clears a silent cluster, which cannot climb back on its own votes during the hold [DEC-337, DEC-338, DEC-344].

**Subgroup** [ADR-015, FR12], evaluated on the evaluator's local active chain:
- `A` = nodes that, within the window of `p − 1`, created a block (any type); transaction senders and approval evidence signers do not count [DEC-185, DEC-241]; neither FR72 nor the late-node hold excludes anyone [DEC-279, DEC-337].
- `seed = SHA-256("MBSEED" ‖ p ‖ currency(p − 1) ‖ x)`, `currency` = all balances plus unspent UTXO amounts after `p − 1` [DEC-192]; `node_value(n) = (SHA-256(seed ‖ n) mod 2³²)·2³² + n`.
- Voting set `A'` = `A` without `x` and `u`; `r_eff = min(r, ⌊|A'|/2⌋ + 1)` with `r = required_support ∈ [1, MAX_AGG]` (a cap), `m = min(2·r_eff − 1, |A'|)`; subgroup = the `m` members of `A'` with the smallest `node_value`; `A'` empty ⇒ no approval [DEC-172].

**Support** [FR12]: node `n` signs iff `p − 1` lies on `n`'s active chain (`d` may be a sibling of an approval-less deviation, whose signature `n` then verifies itself; DEC-200) ∧ `x` is inside `n`'s local grace window ∧ `n ∈ A'` ∧ `n ∈` subgroup ∧ `n` has not supported a different block for the same `(x, p)` ∧ `n` holds neither an approval evidence block for `p` on its active chain nor a validated block by `u` at `p` (DEC-183, DEC-239, DEC-260) ∧ `p` lies above `n`'s monotone support floor `F` (the Ready-entry head, raised to `S_head − H` at each evaluation; DEC-219) ∧ `d`'s own drop at `p` (block `p − W`) leaves no replay obligation unsatisfied (DEC-240); the signature covers the 45 B `"MBSUP" ‖ x ‖ p ‖ hash(d)` [DEC-187, DEC-218]. Relay [FR26]: Accepted iff the format is valid ∧ not an LRU duplicate, plus — when evaluable — signature valid, tuple coherent, and, if `d` is on the local active chain, supporter ∈ subgroup ∧ no approval evidence yet.

**Approval evidence** [FR27]: only the proposer `x` accumulates, exactly `r_eff` supports, one per subgroup rank (DEC-236); it then emits approval evidence `e` with
`supporter_vote_sum = B_k − cv(d)`, `B_k = r_eff·Σ_{j=0..k} (s_j + vote_scale)`, `r_eff = ⌊m/2⌋ + 1`,
where `s_j` is the accumulated vote at `p − 1`, after step 1 of §7, of the node at rank `j` of the creator order at `p − 1` (`s_0` of `u`, `s_k` of `x`, `k ≥ 1`), `cvf = s_0` and `cv(d) = s_k` [DEC-216],
independent of which `r` members signed. Only `x` may create blocks above `d` on that branch, up to `e`, which must close the run and name `p`; replays end by `p + H − 1` and `e` by `p + H`; any violation is exact evidence of invalidity [DEC-258, DEC-261]. Intervening replay blocks and `e` carry `consumed_votes = 0` and `first_voted_node = x`; replays are spaced by `deviation_replay_insertion_delay_ms`, and `e` is emitted without delay [FR29]; `x` emits no replay at `tip + 1 ≥ p + H`, complete package or not [DEC-240, DEC-258]. Insufficient support does not widen the subgroup: the next grace expiry admits the next candidate, with a fresh subgroup [ADR-015]. Contribution at `p`: `v(d) + v(e) = B_k ≥ r_eff·(cvf + 2·vote_scale)`, more than `r_eff` of the largest normal blocks at `p` (none exceeds `cvf`), so within `H` it beats any normal branch; `B_{k+1} − B_k = r_eff·(s_{k+1} + vote_scale)`, so a late earlier approval evidence needs about `r_eff` accomplice blocks to win [FR12 (a), DEC-216].

**Twin conflict** [FR70–FR72]: twins = same creator `c`, sequence `s` and parent `P`, different hash (different parents are legitimate). Honest nodes never sign a second child of a parent. Twins are ordinary siblings and FR21 decides between them [DEC-503]. A creator admitted at the head of a branch carrying a twin makes a fact block after due replays, while it still holds the other twin (`f ≤ s + H`): the top in normal form, an admitted fallback as an ordinary deviation [DEC-505]. It is evidence only — no round, no run of its own. Penalty: `av(c) := 0`, then no credit for `H` blocks. The block carries ordinary `consumed_votes` [DEC-276, DEC-279, DEC-503].

## 10. `snake_chain` (bounded window)

### 10.1 Window

Active length ≤ `W`; the tail does not advance before the chain reaches `W`. Extending past `W` drops tail block `t`; if `t` carries essential state, the new head must be or carry the matching replay, otherwise the head is invalid [FR48]. A block at `s ≡ K − 1 (mod K)`, the slot spacing `K` (`⌊H/2⌋` from `H = 6`, else `H`, so a deviation run ends within `K` positions and a twin fact block it delays still lands while the other twin is held; DEC-502, DEC-506), must be clean (approval evidence, or a transaction block with no registration and no UTXO output), so a slot never has a due replay [DEC-265, DEC-502]. Each dropping block triggers at most one replay category (the registration / complex-transaction exclusion), so one head always suffices:

| Dropping `t` | Required head content |
|---|---|
| chain-config block | byte-identical chain-config block [FR49] |
| balance block, or transaction block holding some node's only in-window seed | balance block (§10.2) |
| transaction block with unspent UTXO outputs | zero-input carry-forward transaction (§10.3), optionally with ordinary transactions (no registration) |
| approval evidence or twin fact block | nothing |

The creator of a replay-bearing block receives `replay_block_reward` [FR36 (c)].

### 10.2 Balance coverage [FR50]

Invariant: every registered node has a seed source (balance entry or registration) inside the window.
- Trigger 1: nodes with `seed_source_sequence = S_tail` ⇒ mandatory entries.
- Trigger 2, judged at `s − 1`: length = `W` ∧ nothing else due ∧ blocks since the latest balance block `> ⌈W / ⌈N_active/K_max⌉⌉` (`N_active = max_known_node_id + 1`, `K_max` = entries per block) ∧ `s` neither a clean slot nor inside a run. Trigger 2 is mandatory — any other block at `s`, a twin fact block included, is invalid; a due fact block follows at `s + 1` [DEC-543] — and the creator makes it at once, with an empty mempool too [DEC-519]. It is trigger 1's balance obligation derived from the position [DEC-544].
- A balance block stands exactly where Trigger 1 is due or Trigger 2 holds [DEC-519].
- Content, one function for both triggers: the first `min(N_active, K_max)` registered nodes strictly ascending by `(seed_source_sequence, id)` — the mandatory entries plus the bonus pack, up to `block_size_limit`; any other entry set is invalid [DEC-517]. Entries hold the state at `s − 1`.
- A window-anchored FR3 pass requires every node id up to `max_known_node_id` seeded at `s = a + W`, else the block at `a + W − 1` is deleted with its descendants [DEC-518, DEC-577].

### 10.3 UTXO carry-forward [FR51, ADR-016]

For a dropping transaction block `t` with unspent set `O = {o : U_t[o] = 1}`: one zero-input transaction at the head (1:1 with `t`, no coalescing) with outputs `(addr_o, a_o − c)` for every `o ∈ O` with `a_o > c`, in `t`'s output order [DEC-520], where `c = custodian_fee`; outputs with `a_o ≤ c` are discarded [DEC-196]. Acceptance requires (i) the tail advances by exactly one; (ii) `t` is a transaction block with UTXO outputs; (iii) the `(address, amount)` sequence equals `O` after the fee, in `t`'s output order [DEC-520]; (iv) below-fee outputs are omitted; (v) no extra outputs; (vi) at most one zero-input transaction per block [DEC-520]. Carry-forward is vote-neutral and fee-free; carried outputs get new references `(head_seq, i′)` and old references stop resolving.

## 11. Branch selection

- Per-block value: `v(b) = consumed_votes(b)` for a normal block; `v(e) = min(supporter_vote_sum, VALUE_CAP)` for approval evidence, the claim counting before Tier 3 [DEC-259, DEC-264]; `0` for replay blocks between `d` and `e` [FR21].
- For a head `t`, `BV(t) = Σ_{b ∈ (S_tail, t]} v(b)`, relative to the shared `S_tail` and maintained incrementally (a tail slide subtracts `v(tail)` from every head).
- Admissible head: Connected/Active with a continuous tip-ending segment of ≥ `W` blocks, i.e. `tip.sequence ≥ S_tail + W − 1` once matured (`S_head − S_tail + 1 ≥ W`); before maturity: the whole genesis-anchored chain [FR21, DEC-154].
- Active head = `argmax BV` over admissible heads; ties: larger tip `|b|`, then lower tip hash [DEC-155].
- Re-evaluation only when a non-active head is extended (including a new side branch) or goes Stored → Connected. Only the affected heads are compared with the active head, once per admission: the highest-ranked admissible one. If that switch fails at Tier 3, all valued side heads are compared again, and so on until a switch succeeds or none outranks the active head; a local failure ends the comparison [FR22, DEC-152, DEC-574, DEC-575].
- Switch at divergence point `D` [FR23, FR58, DEC-159]:
  - `D ≥ S_head − H + 1`, measured against the node's own head: atomic undo to `D` and forward redo with Tier 3; the mempool is reconciled per block. The walk may undo below the FR3 pass's seed points, because a seed's undo is identity and the states below it follow from the exact inverses (no completeness horizon, DEC-211); a signature pre-pass first checks branch-independent creators, and the replay's tail releases wait for the commit, so a Tier 3 failure restores the original chain in place and deletes the offending block with its descendants (no FR5); a fault during the restore re-enters Collecting over the retained tree (DEC-205). No switch trusts a block it cannot see: it runs only when every block its replay or a restore drops or references is retained, and the replay evaluates the FR48 binding of every replayed block; until Story 6.14 retains the horizon a chain at least `W` long does not switch [DEC-166..170, DEC-204, DEC-205].
  - `D ≤ S_head − H`: the branch never becomes active and is reclaimed when it leaves the bound — at the head extension, switch commit or Ready entry that moves its common ancestor to `S_head − H − 1` or below, never at the window drop; a Stored fragment whose missing parent lies at or below `S_head − H` likewise [FR58, DEC-208]; Ready phase has no full-reconstruction path.
- Storage pressure evicts exactly one side branch, the lowest `BV` (ties: lowest tip sequence, creator id, hash), back to the shared ancestor; active-chain and horizon blocks are never evicted [FR57]. In Ready phase one victim order serves both: a Stored head before any Connected one — the Stored head farthest from `S_head` — then the Connected branches in FR57's order; in Collecting the lowest `head_sequence`; with nothing evictable the block is refused as unstorable [FR19, FR57, DEC-188, DEC-522]. A branch that reaches the active chain ranks as Connected even before it is judged (DEC-562, DEC-570); a block that needs a slot and a head entry causes one eviction for both (DEC-566); for a block slot a Stored branch gives up only its tip (DEC-560). Exceptions: in Ready own blocks stay at both tables, a branch is trimmed down to its topmost own block (DEC-554, DEC-557), but for the rebuild after a released slot, where an own branch goes last (DEC-590); the incoming block's parent itself never goes; the blocks above it may, for a head entry, and so may the tip of an unconnected branch (DEC-555, DEC-560); in Collecting and at a restart FR2's pick and the FR21-best branch holding the marked top of a matured chain never go (DEC-559, DEC-586), and own branches go last (DEC-563): in Collecting those with an own tip, the foreign blocks above an own block in the ordinary order. Last resorts at a full block table in Ready: the branch that waits for the incoming block gives up its tip (DEC-560); an own branch yields to an extension of the active head (DEC-558).

## 12. Economics (supply flows)

- Genesis: node #0 self-transfer of `initial_total_network_currency` [FR54].
- Creator credit per accepted block: `mining_reward` (minted) + fees (node transfer / registration explicit `fee`, complex transaction `in − out`, carry-forward 0) + `replay_block_reward` per replay-bearing block (credited with no debit counterpart) [FR36].
- Burned: `registration_price` per registration; `custodian_fee` per carried UTXO per carry-forward; discarded below-fee UTXOs.
- Vote credit per transaction = `vote_scale`, independent of amount and fee.

## 13. Genesis and trust anchor [FR54, FR69]

Block #0 (by node 0, `previous_hash = 0³²`): registration of node 0 (`new_node_id = 0`, `new_pk = pk0`) and a self-transfer of the initial supply, `vote = 0`; it bypasses balance and fee checks and sets `max_known_node_id := 0`. Block #1: the chain-config block with `content_sig` by `sk0`. Bootstrap exceptions apply only when sequence ∈ {0, 1} ∧ the content matches. Only node 0 can initiate genesis; it locks the configuration and enters Ready directly. Any artifact asserting a node-0 key other than `pk0` is exact evidence of invalidity.

## 14. Parameters (chain-config id, default) [config §4.1, §6]

| id | parameter | default | | id | parameter | default |
|---:|---|---|---|---:|---|---|
| 1 | `inter_block_interval_ms` | 900 000 | | 20 | `block_fill_threshold_percent` (θ) | 80 |
| 2 | `grace_period_window_ms` | 240 000 | | 21 | `active_chain_length` (W) | 500 |
| 3 | `block_size_limit` | 2015 | | 22 | `mempool_replenishment_interval_ms` | 500 000 |
| 4 | `max_block_utxo_output` | 32 | | 23 | `custodian_fee` (c) | 1 |
| 5 | `mining_reward` | 0 | | 24 | `registration_price` | 100 |
| 6 | `vote_scale` | 1000 | | 25 | `tx_fee_per_byte_min` | 1 |
| 7 | `vote_interest` | 100 | | 26 | `tx_fee_per_byte_max` | 1000 |
| 8 | `parent_recovery_per_head_retry_interval_ms` | 120 000 | | 27 | `deviation_replay_insertion_delay_ms` | 300 000 |
| 9 | `parent_recovery_min_emit_interval_ms` | 10 000 | | 28 | `replay_block_reward` | 100 |
| 10 | `required_support` (r, cap of `r_eff`) | 40 (⇒ m = 79 once `\|A'\| ≥ 79`) | | 29 | VM fuel limit | its ceiling |
| | | | | 30 | `verification_horizon` (Hv) | 50 |
| | | | | 31 | `grace_period_step_ms` | 900 000 |
| | | | | 32 | `max_node_count` | 1000 |
| | | | | 33 | `signature_scheme` | 0 (`schnorr`; 1 min-sig, 2 min-pk) |

Literal-only and bound-checked at acceptance: 3, 4, 10, 21, 30, 32, 33. The others may be bytecode programs reading other parameters and chain-info (today: the registered-node count). Acceptance also checks `1 ≤ r ≤ MAX_AGG`, `vote_scale ≠ 0`, `block_size_limit ≤` build block capacity, `W ≤` build capacity, `3 ≤ H < W` with the slot spacing `K` dividing `W` [DEC-265, DEC-502], `W + 2·H ≤` block-storage capacity, `1 ≤ max_node_count ≤` build node capacity `MAX_NODES`, `signature_scheme =` the build's scheme [DEC-252], `θ ≤ 100` and `fee_min ≤ fee_max` (literals only).

## 15. Open specification gaps

Each entry is defined in the [Open Gaps Register](./moonblokz-open-gaps-register.md):

- None open within the MVP blockchain scope since DEC-196.
- Post-MVP: [OG-005] UTXO saturation / dynamic custodian fee; [OG-006] long-disconnect recovery; [OG-007] concurrent ingestion while Processing.

## 16. Security-relevant facts (stated, not evaluated)

1. Every time-dependent rule (grace admission, pacing soft-fail, support eligibility) uses the node's local clock and local event times (arrivals, the active head's acceptance `t_accept`); no time is chain-verifiable [FR46, FR9, FR12].
2. `consumed_votes(b)` excludes the vote credits of transactions inside `b` itself: it is `av(c)` after interest and before credits (§7, DEC-156). The credits `b` gives its creator are wiped by the reset, and those it gives anyone else count from then on.
3. No-self-vote forbids only `vote = initializer`; a vote for any other existing id is unrestricted. Each named node gains one `vote_scale` per block regardless of value and of how many transactions name it (DEC-176); `tx_fee_per_byte_min` defaults to 1 (DEC-181), so a node transfer pays at least 101; a coalition's fees inside its own blocks return to it.
4. Interest adds at most `vote_scale` per node per block; with defaults it is `⌊av/20⌋`, i.e. 5 % per block until `av ≥ 20·vote_scale` (derived; DEC-176).
5. Support non-conflict is scoped to `(proposer, sequence)`, so one node may support deviations by different proposers at the same sequence. `A` and the seed are evaluated per branch on the supporter's local chain.
6. The approval threshold is `r_eff = min(r, ⌊|A'|/2⌋ + 1)`, a strict majority of the subgroup at every size, so approval evidence can form whenever a majority of the subgroup signs; a small voting set approves by simple majority (DEC-172). The seed depends on `p`, `x` and the money on the chain after `p − 1`; a creator moves that total only through the registrations it includes, whose price is burned, so grinding it is costly [DEC-192].
7. `supporter_vote_sum` is a closed form of chain state, not of the signer set.
8. Schnorr aggregate weights depend on every `(r_i, P_i)` in order, the message and `i` [DEC-194, DEC-235]. Registration requires proof of possession `new_key_sig = Pop_{sk_new}(new_pk)`: for Schnorr a BIP-340 signature over `"MoonBlokz/pop" ‖ new_pk`, separated by that message prefix (no MoonBlokz message has the form); for BLS the suite's `PopProve` [DEC-248].
9. `hash(b)` covers the signature; the block signature covers the header before the signature field and `SHA-256(payload)` [FR70].
10. Block-level rules for node transfers, registrations [DEC-356] and balance inputs are `max(0, s − W) ≤ anchor < s` plus no duplicate within the retained candidate chain [DEC-349]. An earlier inclusion lies above the anchor and so inside the window: the duplicate check is complete, and a transaction cannot be included again after its block leaves the window [FR6, FR9, FR14, DEC-174].
11. UTXO references `(block_sequence, output_index)` are branch-relative: after a chain switch the same pair may name a different output, and spends of outputs re-included at another position become invalid [ADR-016].
12. Outside direct extensions and blocks whose creator key is branch-independent (DEC-157), blocks are stored before signature and state validation (opportunistic signatures, Tier 3 deferred); bounded storage is reclaimed by lowest-`BV` side-branch eviction [FR16, FR57].
13. Bootstrap acquisition ranks the qualifying segments of one tree by their claimed FR21 value and picks the highest tip sequence across trees [DEC-464]; a node with a matured chain first narrows them by its head marks [DEC-467]; the FR3 pass auto-accepts pre-seed state-dependent checks and trusts obligations and UTXO references preceding a window-anchored segment [FR2, FR3, FR6].
14. Ready nodes discard blocks with `S_new ≥ S_head + W`, and side branches with `D ≤ S_head − H` are deleted, so a partition lasting more than `W` blocks, or one whose two sides both advance more than `H` blocks past the divergence, becomes a permanent fork with operator-only recovery [FR58, FR60].
15. Same-parent twins are siblings decided by branch value; the equivocation is recorded by a twin fact block and penalized by a vote reset and an `H`-block credit drop; only the equivocating creator is provable [DEC-503]. Same-creator blocks at one sequence on different parents are legitimate and are resolved by FR21 [FR70–FR72].
16. Configuration is immutable and anchored to the compiled-in `pk0`, so any change requires a new chain; unknown configuration ids cause rejection (firmware-capability gating) [FR8, config §3.4].
17. Chain switching is local and pairwise (triggered head vs active head); `H` is chain configuration and bounds the switch depth identically on every node [FR22, FR58].
18. A confirmation at least `H` deep and not disputed is reported `final` once the chain is at least `W` long (FR40, DEC-468): no admissible switch reaches it, so it is irreversible on that node; finality is node-local under a permanent fork, and below `H` an approved deviation, an adjacent cluster or a coalition holding consecutive top positions can still overturn a confirmation [FR40, DEC-182, DEC-508].

## Related Documents

- [`moonblokz-blockchain-prd.md`](./moonblokz-blockchain-prd.md) — authoritative wording of every FR cited here; wins on any divergence.
- [`moonblokz-blockchain-algorythm.md`](./moonblokz-blockchain-algorythm.md) — the full algorithm and data-structure model this summary compresses.
- [`moonblokz-blockchain-operating-model.md`](./moonblokz-blockchain-operating-model.md) — runtime logic by phase and event, the invariant catalog (`I-n`) and build state.
- [`blockchain-adrs/ADR-015-approval-subgroup-selection.md`](./blockchain-adrs/ADR-015-approval-subgroup-selection.md) and [`ADR-016`](./blockchain-adrs/ADR-016-sequence-indexed-utxo-input-model.md) — rationale and rejected alternatives for subgroup selection and sequence-indexed UTXO references.
- [`moonblokz-crypto-algorythm.md`](./moonblokz-crypto-algorythm.md) — the signing, verification and aggregation model behind §1.
- [`moonblokz-configuration-specification.md`](./moonblokz-configuration-specification.md) — parameter registry, acceptance checks and VM behind §2 and §14.
- [`moonblokz-open-gaps-register.md`](./moonblokz-open-gaps-register.md) — definitions of the gaps listed in §15.
- [`moonblokz-algorithmic-risk-register.md`](./moonblokz-algorithmic-risk-register.md) — the evaluation of the §16 facts: ranked risks and candidate treatments.
- [`moonblokz-glossary.md`](./moonblokz-glossary.md) — disambiguates terms used here in more than one sense (`seed`, `replay`, `score`, `head`, `tail`).
