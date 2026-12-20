# MoonBlokz Blockchain Algorithm Model

## Purpose of This Document

This document provides a more formal, algorithm-oriented description of the MoonBlokz blockchain behavior developed across Part III, Part IV, and Part V of the MoonBlokz series. Its purpose is to capture the algorithmic flow described by the articles without turning deferred details into invented implementation rules.

This file is also the **primary knowledge-base document for the main blockchain data structures**. Detailed structure descriptions belong here because in MoonBlokz the shape of blocks, transactions, balances, and approval data directly affects algorithmic behavior.

- Use [`moonblokz-blockchain-prd.md`](./moonblokz-blockchain-prd.md) as the **authoritative source** for every FR-numbered functional requirement and Non-Functional Requirement cited in this document; FR references in the algorithm prose resolve to the canonical wording in the PRD.
- Use [`moonblokz-blockchain-concept.md`](./moonblokz-blockchain-concept.md) for the higher-level conceptual description.
- Use [`moonblokz-blockchain-implementation.md`](./moonblokz-blockchain-implementation.md) for implementation-facing implications and cautions.

## Source Basis

This document is based on:

- **MoonBlokz series part III. — Basic Algorithms** by Peter Sallai, published on Medium on March 4, 2025.
- **MoonBlokz series part IV. — snake_chain** by Peter Sallai, published on Medium on March 13, 2025.
- **MoonBlokz series part V. — Data Structures** by Peter Sallai, published on Medium on March 26, 2025.

## Scope and Limits

This file captures the algorithmic structure explicitly described or directly implied by the articles, together with current MoonBlokz planning decisions that refine the blockchain module boundary, including:

- block-tree formation,
- missing-parent recovery,
- creator selection by message-based voting,
- approval fallback,
- branch-value comparison,
- bounded active-chain retention through `snake_chain`,
- essential-state replay at the chain tail,
- UTXO carry-forward with custodian-fee reduction,
- node registration and bootstrap rules,
- lifecycle transitions between Collecting, reconstruction, and Ready operation,
- startup dominant-chain acquisition,
- storage-pressure side-branch eviction,
- block status progression,
- active-chain switching and recomputation obligations,
- block, transaction, balance, and payload structures,
- binary serialization assumptions,
- and the main failure conditions described in Parts III, IV, and V.

It does **not** define radio-layer packet formats, multi-signature construction (see the crypto documents), or flash layout (see the storage architecture). Subgroup selection is fixed by [ADR-015](./blockchain-adrs/ADR-015-approval-subgroup-selection.md) and [Blockchain PRD](./moonblokz-blockchain-prd.md) FR26 / FR9, and mempool policy by FR30–FR33 / FR43.

## Algorithmic Problem Statement

MoonBlokz must operate in a network where:

- nodes communicate over unreliable radio,
- different nodes may receive different subsets of blocks,
- bandwidth and processing power are constrained,
- nodes cannot store unbounded blockchain history,
- radio packets are much smaller than typical blocks,
- and the system cannot rely on heavyweight consensus or global clock synchronization.

The algorithm therefore has to solve five related problems:

1. nodes must recover enough of the same block-tree to reason about shared state,
2. nodes must choose one effective blockchain branch from that tree,
3. the active chain must always retain enough state to continue validating and operating,
4. tail deletion must not destroy balances, configuration, or live UTXOs,
5. and all core blockchain data must be representable compactly enough for radio transport and constrained storage.

## Runtime Lifecycle

The combined blockchain behavior is best understood as a staged runtime lifecycle rather than one uniform mode. The canonical conceptual definition of these phases belongs in [`moonblokz-blockchain-concept.md`](./moonblokz-blockchain-concept.md); this algorithm document uses the same terminology and focuses on the operational consequences of those phases.

Across the blockchain knowledge-base set, the two operating phases are **collecting** and **ready**, joined by a single validating **processing transition** (the [Blockchain PRD](./moonblokz-blockchain-prd.md) FR1 "processing transition"). Processing is a transient reconstruct-and-validate pass, not a resting phase: it promotes a candidate chain to the Ready phase only if every validation passes, and on failure the node falls back to the Collecting phase under FR5 atomic recovery.

## Blockchain Boundary at Algorithm Level

At current MoonBlokz planning level, the blockchain module is treated as a **semantic event state machine**.

That means the algorithm should be read as operating on semantic units such as:

- candidate block received,
- support-related artifact received,
- transaction received,
- local command to create genesis or a transaction,
- local query for active-chain-facing state,
- and locally timed retry or block-creation triggers.

Communication transport, fragment handling, serialization/deserialization mechanics, and cryptographic backend implementation remain outside the algorithmic blockchain boundary, even when the blockchain rules still depend on their outputs.

## Authoritative and Derived Algorithmic State

The canonical statement of the authoritative-versus-derived distinction belongs in [`moonblokz-blockchain-concept.md`](./moonblokz-blockchain-concept.md); it is normative in the [Blockchain PRD](./moonblokz-blockchain-prd.md) (FR59 durable persistence boundary, FR34 derived projections), with the archived decision rationale in [ADR-003](./blockchain-adrs/ADR-003-authoritative-vs-derived-state-in-moonblokz-blockchain.md).

Within this algorithm document, the important consequence is that algorithmic workflows operate over a deliberately small authoritative base while treating active-chain selection, balance / UTXO truth, and vote / next-creator state as maintained operational views that may need recomputation or reconciliation.

### Collecting phase

In this phase the node does not yet have an active valid chain. Its main objective is to discover and extend a dominant candidate chain quickly enough to reach an operational state.

Typical responsibilities include:

- receiving parseable blocks and storing them,
- tracking unresolved ancestry,
- requesting missing parents,
- maintaining the FR19 `chain_heads` table,
- detecting the FR2 stopping condition: a continuous segment that is either genesis-anchored or at least `W + H` blocks long (DEC-177), and that contains a chain-config block (inside one tree the FR21 order over claimed values wins, across trees the highest tip sequence, then the lowest tip hash; DEC-464) ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR2).

### Processing transition

This is a transient transition rather than a resting phase: the node has identified a candidate chain of sufficient length and now reconstructs the usable state that chain implies before it can operate. It runs as a single forward pass — not resumable across restarts (per [Blockchain PRD](./moonblokz-blockchain-prd.md) FR3 / FR59) — with two outcomes: success promotes the node to the Ready phase, while any contradiction rejects the candidate and returns the node to the Collecting phase under FR5 atomic recovery.

Typical responsibilities include:

- marking which stored blocks belong to the selected chain,
- traversing that chain in both directions as needed for reconstruction,
- rebuilding node, balance, and vote state,
- rejecting the candidate chain if contradictions appear during reconstruction.

### Ready phase

In this phase the node has an active chain and maintains it continuously.

Typical responsibilities include:

- validating new candidate blocks,
- tracking side branches,
- maintaining block status information,
- recalculating active state on active-chain switches,
- dropping retained history beyond the configured limits.

**Forward extension of the active head** (FR9, FR16, FR48). A block whose parent is the active head is judged before it is stored: the FR48 window gate when the extension would take the chain past `W`, then the per-block step against the derived state. A valid block is stored, goes Stored → Active directly, becomes the head, and advances the tail when the gate says so. An invalid one is not stored (Invalid-evidence). A local failure, such as a storage read error, stores it as Stored for a later retry. After every Ready admission the node then extends over the already-stored children of the head — orphans whose parent was just promoted, and retries — choosing among siblings by the FR21 rank at the child level — the child's value, then the larger block, then the lowest hash (Story 6.1, without the creator criterion since Story 6.2; the lowest hash alone before 6.1); a failing child is deleted with its descendants, and the node stays Ready.

The per-block step is the one the FR3 pass and node #0's genesis use. In Ready it runs in the complete context: by FR50 coverage every registered node has a seed source in the window, so an unseeded creator, initializer or balance-block entry is invalid. Every effect of the step is invertible, so a failure inverts what the block already applied and leaves the derived state unchanged. Build state: [operating model](./moonblokz-blockchain-operating-model.md) §7.2.

## Block Acceptance Pipeline

Block intake is normative in [Blockchain PRD](./moonblokz-blockchain-prd.md) FR10. Every submitted block receives exactly one outcome: Accepted-new, Already-known (FR11), Invalid-evidence, Out-of-Snake-Chain-Window (FR60), or Deferred (the FR9 pacing soft-fail). A block is stored unless it fails an FR9 Tier 1 check, or — for a Ready direct extension of the active head — a Tier 2 or Tier 3 check (FR16). It then progresses Stored → Connected → Active as Tier 2 and Tier 3 become evaluable (FR9); a block validated at the active head goes Stored → Active directly (see [Ready phase](#ready-phase)). Unresolved ancestry is handed to FR19 parent recovery. Processing is a synchronous, transient pass that does not ingest blocks in the MVP ([OG-007](./moonblokz-open-gaps-register.md)).

This is the operational counterpart of the conceptual document’s staged-validation idea: parseability, storage worthiness, ancestry connectivity, and full semantic validity do not have to become known at the same moment.

## Core Data-Structure Design Principles

Part V makes several design principles explicit.

### Compactness is part of correctness

Block and transaction structures must be small enough to:

- fit within bounded block sizes,
- be fragmented for radio transport,
- remain cacheable in small RAM,
- and avoid unnecessary flash writes.

### Fixed-size where possible, variable-size where necessary

MoonBlokz prefers fixed-size fields and compact integer types, but uses variable-length lists when the protocol needs structural flexibility, especially in transaction blocks.

### Structure is tied to economics

Transaction fees are size-sensitive. This means data-structure choices are not only technical choices. They also shape the economic incentives of the chain.

### No timestamp dependency

The data model avoids global timestamps. Sequence-based anchoring and structural uniqueness replace conventional time-based ordering and nonce strategies.

## Main Blockchain Data Structures

## 1. Block Structure

The fundamental data structure is the block. Every block has two parts:

- a **fixed-size header**,
- and a **variable-size payload**.

### Block header fields

The header has ten fields. Signature- and key-sized fields take the build's crypto sizes, and every layout after them is derived from those (DEC-251; built in Story 6.17). Sizes below are given as Schnorr / `bls-min-sig` / `bls-min-pk`: `SIGNATURE_SIZE` 64 / 48 / 96 B, `PUBLIC_KEY_SIZE` 32 / 96 / 48 B; the header is `58 + SIGNATURE_SIZE` = 122 / 106 / 154 B, leaving a `MAX_PAYLOAD_SIZE` of 1 893 / 1 909 / 1 861 B on the 2015 B tier (DEC-419; built in Story 12.4).

1. **`version: u8`**  
   Protocol version number. Part V states the current fixed value is `1`, but the field exists for forward compatibility.

2. **`sequence: u32`**  
   Sequence number of the block, starting from zero. The original genesis blocks `0` and `1` are identified by their fixed FR54 content, not by sequence value alone. In MVP, the active chain operates strictly within the unsigned 32-bit sequence space: the highest sequence value that may legitimately appear on the active chain is `u32::MAX − 1`, and every block whose declared `sequence == u32::MAX` is rejected at intake as exact evidence of invalidity. Sequence comparisons (active-chain-window membership, `anchor_sequence` bounds, active-chain head/tail relationships, out-of-window detection) therefore use simple unsigned-integer `u32` ordering. Sequence wrap-around handling is a **post-MVP feature** — see "Sequence Wrap-Around" under Failure and Limit Cases below for the post-MVP framing. Source: the MVP no-wrap rule and the post-MVP deferral are normatively pinned by [Blockchain PRD](./moonblokz-blockchain-prd.md) FR53; the original Part III–V articles only note that "sequence numbering can restart if needed after very long time horizons" without specifying the mechanism.

3. **`creator: u32`**  
   Node identifier of the block creator.

4. **`mined_amount: u32`**  
   Reward given to miners, excluding transaction fees. Its value is fixed by the chain-config `mining_reward` parameter (ID 5, default 0), which every block's `mined_amount` must equal ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR6 / FR36 (a)). Part V explicitly stores this even though it is derivable from full history, because `snake_chain` may remove the historical blocks that would otherwise be needed for recalculation. The MoonBlokz blockchain module additionally credits the block creator with a chain-config-derived `replay_block_reward` whenever the accepted block carries a `snake_chain` essential-state replay obligation (chain-config replay, balance replay, or zero-input UTXO carry-forward); this reward is paid in addition to `mined_amount` and is not stored in the block header — it is computed from chain-config inputs at acceptance time. The `replay_block_reward` compensates the creator for fee-neutral maintenance content. Source: this addition is normatively defined by [Blockchain PRD](./moonblokz-blockchain-prd.md) FR36 (c) (chain-config parameter ID 28, [Configuration Module Specification](./moonblokz-configuration-specification.md) §4.1) and is not in the original Part III–V articles.

5. **`payload_type: u8`**  
   Current values are:
   - `1` = transaction block
   - `2` = balance block
   - `3` = chain configuration block
   - `4` = approval evidence block
   - `5` = twin fact block

6. **`consumed_votes: u32`**  
   Number of votes consumed by the creator to create the block: its accumulated vote after the block's anti-capture interest and before the block's own vote credits ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR37).

7. **`first_voted_node: u32`**  
   Node with the most votes when the block was created. In the normal case this equals the creator. If not, approval logic is involved.

8. **`consumed_votes_from_first_voted_node: u32`**  
   `0` when the creator is the first-voted node. In a deviation block it is the first-ranked node's accumulated vote at the same snapshot point as `consumed_votes`, so it can also be `0` when that node holds no vote.

9. **`previous_hash: [u8;32]`**  
   Hash of the previous block, covering both header and payload.

10. **`signature: [u8; SIGNATURE_SIZE]`**  
    Block creator signature over the header bytes before this field followed by `SHA-256(payload)` (SHA-256), so a header plus its payload hash verifies it (PRD FR70).

### Algorithmic meaning of the block header

The Part V header is not merely descriptive metadata. Several fields directly support earlier algorithms:

- `sequence` supports ordering, active-chain-window tracking, and anchor checks.
- `mined_amount` and vote-consumption fields preserve value information that could otherwise be lost when historical blocks are dropped.
- `first_voted_node` and `consumed_votes_from_first_voted_node` make approval deviations auditable.
- `previous_hash` and `signature` preserve immutable branch linkage.

### Block size bound

The total block size is bounded by the chain-config `block_size_limit` (ID 3, `u32`). A build accepts only a chain whose `block_size_limit` fits its own block capacity `MAX_BLOCK_SIZE`, the size tier the build selects (2015 B on the reference LoRa build; DEC-220, DEC-227, DEC-419); a block above that capacity is refused locally and is never exact evidence of invalidity (DEC-225). This cap is algorithmically important because it constrains:

- how many transactions fit in a block,
- how many balances can be replayed at once,
- how many UTXOs can be carried forward in a maintenance transaction,
- and how efficiently `snake_chain` preservation can be scheduled.

## 2. Payload Type Model

The payload structure depends on `payload_type`.

### Payload type `1`: transaction block

Contains a transaction list.

### Payload type `2`: balance block

Contains compact node-state entries.

### Payload type `3`: chain configuration block

Contains configuration parameters for the chain.

### Payload type `4`: approval evidence block

Contains proof that a non-default block was supported by the required majority.

### Payload type `5`: twin fact block

Records a same-parent equivocation by creator `c` at sequence `s` on parent `P` (FR70, FR71). Little-endian: the other twin's full header, signature included (its creator, sequence and `previous_hash` are `c`, `s` and `hash(P)`) ‖ that twin's payload hash (32 B) ‖ `snapshot: u32` (`c`'s accumulated vote after the block's interest step, before the reset), a fixed `HEADER_SIZE + 36` = 158 / 142 / 190 B (Schnorr / `bls-min-sig` / `bls-min-pk`; DEC-278, DEC-504). It is on-chain evidence for the FR72 penalty only: it opens no approval round (DEC-503).

## 3. Transaction Block Structure

A transaction block begins with:

- **`transaction_count: u16`**
- followed by a list of transactions.

The count is a protocol bound of `65535` transactions per block (DEC-222); it limits the count, not the block, since a signed transaction is at least a node transfer, 101 / 85 / 133 B. On the reference build `block_size_limit` is the real limiting factor.

Each transaction starts with a fixed mini-header:

- **`type: u8`**
- **`vote: u32`**

### Transaction types

Part V currently defines three transaction types:

- `1` = node transfer
- `2` = registration
- `3` = complex transaction

### Per-block registration / complex-transaction mutual-exclusivity

A transaction block (`payload_type=1`) shall not simultaneously contain at least one registration transaction (`type=2`) and at least one complex transaction (`type=3`, including the zero-input UTXO carry-forward complex transaction used for `snake_chain` maintenance per Algorithm 12). A block whose payload mixes the two kinds is structurally invalid.

The reason is per-payload-type single-replay scheduling. Registrations contained in a transaction block can become the only in-window seed source for the registered nodes' derived state, so when such a block drops out of the active-chain window it triggers balance replay (Algorithm 11). Complex-transaction UTXO outputs contained in a transaction block can remain unspent at drop time, so when such a block drops it triggers UTXO carry-forward (Algorithm 12). Allowing both kinds in the same dropping block would force a single tail advance to trigger balance replay and UTXO carry-forward simultaneously, breaking the per-payload-type single-replay invariant the head-emission rules of Algorithm 4, Algorithm 11, and Algorithm 12 rely on. Confining each transaction block to one of the two kinds keeps the multi-payload-type-per-tail-drop case structurally impossible in steady-state operation, so a single dropping tail block always triggers at most one payload-type replay obligation.

Node-transfer transactions (`type=1`) are unrestricted by this rule: a transaction block may contain node transfers alongside either registrations or complex transactions, but not registrations and complex transactions together.

### Vote field semantics

Each transaction can vote for a node and thereby increase its chance of future block creation.

At current module-boundary level, the choice of **which node gets the vote when a new transaction is accepted** is not made by the blockchain module from raw radio observations. Instead, an external **scoring module** may compute per-node scores from the senders of observed radio messages and provide the selected vote target to the caller that assembles the transaction. The blockchain module's local transaction-creation surface then receives a fully assembled signed transaction with that chosen vote target already recorded in its `vote` field, validates it, and admits it to the mempool when accepted. The blockchain **vote module** later tracks each node's accumulated vote — both votes already present in transactions and blocks and the anti-capture interest growth applied on each block acceptance — and determines the next block creator from that accumulated state.

Restriction explicitly stated by the article — a single rule (the no-self-vote rule) applied at two structural sites:

- the rule: a transaction's `vote` field shall not equal any initializer present in the transaction's structure;
- application site 1 — node transfer and registration transactions: the transaction-level `initializer` field cannot equal `vote`;
- application site 2 — complex transactions that include one or more balance inputs: every balance input's `initializer` field cannot equal `vote` (a violation at any one balance input is sufficient to invalidate the transaction);
- a complex transaction with only UTXO inputs and no balance input has no transaction-level or balance-input-level initializer; the rule has no structural application to such a transaction.

Genesis exception: the no-self-vote rule and the related vote-target validity rule (every `vote` value must reference an existing node on the active chain) do not apply to transactions in genesis block #0. At genesis time, node #0 is the only node that exists, so any vote target other than node #0 would itself violate vote-target validity, and a vote for node #0 is the only consistent choice. Accordingly, the transactions inside block #0 carry `vote == 0` (node #0 voting for itself), and this is treated as a valid genesis vote rather than as a self-vote violation.

Permanent node-#0 chain-wide exceptions: from block #2 onward both rules resume, but two narrow exceptions remain — `vote == 0` is always a valid vote target, and `initializer == 0` with `vote == 0` (a node-#0 self-vote) does not violate the no-self-vote rule while node #0 is the only registered node (DEC-190; before, the self-vote exception lasted for the lifetime of the chain). These chain-wide exceptions exist because between block #2 and the registration of the first non-genesis node, node #0 may still be the only existing node; without these exceptions, a node-#0-issued registration transaction would have no valid `vote` target and would deadlock further chain progress. From the point at which any non-genesis node has been registered, every other initializer continues to be subject to the unchanged no-self-vote and vote-target validity rules. Source: this clarification is normatively pinned by [Blockchain PRD](./moonblokz-blockchain-prd.md) FR37 / FR54 (i) / FR6; the original Part V genesis exception was confined to block #0, but algorithmic completeness requires the two narrow chain-wide exceptions above so the early-chain bootstrap deadlock is structurally avoided.

This means the transaction format itself participates in consensus state updates.

## 4. Node Transfer Transaction Structure

A node transfer is the minimal balance-to-balance transaction between nodes. Part V states that it has **fixed size: 96 bytes**; with the `type` and `vote` mini-header it is `37 + SIGNATURE_SIZE` = 101 / 85 / 133 B (18 / 22 / 13 per block).

### Fields

1. **`anchor_sequence: u32`**  
   Sequence number of the blockchain when the transaction was created. It acts as a local ordering anchor and replaces traditional account nonces. The transaction cannot be included in any block with sequence less than or equal to this value.

2. **`initializer: u32`**  
   Node that starts the transaction and pays the fee.

3. **`receiver: u32`**  
   Receiving node identifier.

4. **`amount: u64`**  
   Amount transferred.

5. **`fee: u32`**  
   Fee paid by the initializer. Part V states fee policy is configurable and may use per-byte pricing with minimum and maximum limits.

6. **`comment: u64`**  
   Free-form caller-controlled field used for reference numbers, counters, or other distinguishing data.

7. **`signature: [u8; SIGNATURE_SIZE]`**  
   Initializer signature over the whole transaction content.

### Algorithmic role of `anchor_sequence`

`anchor_sequence` does several jobs at once:

- it provides a sequence-based time surrogate without requiring clocks,
- it bars inclusion in any block with `sequence ≤ anchor_sequence` or `anchor_sequence < max(0, sequence − W)` (the window tail of the block's parent; DEC-174), and limits mempool acceptance to `anchor_sequence ≥ S_tail`, with no upper bound at block validation and an intake horizon of `S_head + W` (DEC-357; [Blockchain PRD](./moonblokz-blockchain-prd.md) FR6 / FR9 / FR14),
- it bounds the duplicate-check search to the including block's window: an earlier inclusion lies above the anchor (block #0's genesis self-transfer at it), so a duplicate check over the retained window is complete; the check scans the block's own ancestry from its parent down to one above each transaction's highest reference, never below the window, block #0 included while `s − W ≤ 0`, reading only transaction blocks, at most `W − 1` reads per block (DEC-349),
- and together with `comment` it supports uniqueness for repeated balance-style transfers.

### Transaction uniqueness rule for node transfers

The network rejects fully identical transactions. The key is `(initializer, receiver, amount, anchor_sequence, comment)`: `fee`, `vote` and the signature are left out, so a fee-bumped or re-voted re-signing of the same payment is a duplicate and the payer is debited once. If an initializer wants to send multiple otherwise-identical transactions while the anchor is unchanged, the `comment` field must differ. A complex transaction without a UTXO input is keyed the same way by its ordered balance inputs `(initializer, anchor_sequence, amount, comment)`, outputs excluded, so two distinct such spends of the same balance inputs need a different `comment` even to different receivers; one with a UTXO input is keyed by its exact bytes, because the spent UTXO bit already allows only one inclusion (DEC-354).

This is an important algorithmic alternative to classical nonce-based account transactions.

## 5. Registration Transaction Structure

Registration adds a new node identifier and public key to the network.

### Fields

1. **`anchor_sequence: u32`**  
   As in the node transfer, with the same window rules: in a block of sequence `s`, `max(0, s − W) ≤ anchor_sequence < s`; at mempool intake `anchor_sequence ≥ S_tail`. It bounds the registration's mempool lifetime (about `2W` blocks under intake's `S_head + W` horizon, DEC-357) and adds no anti-replay, which the key's uniqueness provides; block `#0`'s node-`#0` registration carries `0` (DEC-356; not in Part V).

2. **`initializer: u32`**  
   Existing node that initiates the registration and pays the costs.

3. **`new_node_id: u32`**  
   Identifier of the newly registered node. Part V says it is generated when the transaction is added to a block as `max node_id + 1`. The article also notes that this value is derivable from the active chain and is stored mainly so that key-to-node binding appears explicitly in one block. Genesis exception: the registration in block `#0` carries `new_node_id == 0`, replacing the `max + 1` rule for that single registration; the post-genesis `max_known_node_id` watermark equals `0`, and the `max + 1` rule resumes from block `#2` onward (so the first post-genesis registration carries `new_node_id == 1`). See Algorithm 17 for the broader genesis bootstrap handling.

4. **`registration_price: u64`**  
   Configurable registration cost. Stored even though it is derivable from chain rules, because it simplifies later balance calculations when earlier history may have been dropped.

5. **`fee: u64`**  
   Regular transaction fee.

6. **`new_public_key: [u8; PUBLIC_KEY_SIZE]`**  
   Public key of the new node. It must be globally unique.

7. **`new_key_signature: [u8; SIGNATURE_SIZE]`**  
   Proof that the registering party possesses the corresponding private key: the crypto library's `prove_possession` by the new key (DEC-248; built in Story 6.16). For Schnorr it is a BIP-340 signature over `"MoonBlokz/pop" ‖ new_public_key`, so it is not an ordinary signature of the key itself as in Part V; see [Crypto Algorithm Model](./moonblokz-crypto-algorythm.md) §Proof of Possession.

8. **`signature: [u8; SIGNATURE_SIZE]`**  
   Signature over the full transaction content by the initializer.

The registration is `33 + PUBLIC_KEY_SIZE + 2 · SIGNATURE_SIZE` = 193 / 225 / 273 B (189 / 221 / 269 B before DEC-356), so under BLS it takes two radio packets (DEC-255).

### Algorithmic meaning

Registration is not only an identity action. It changes:

- node roster size,
- future balance-block requirements,
- consensus population,
- and economic state because registration price is absorbed by the network.

## 6. Complex Transaction Structure

Complex transactions support mixed balance and UTXO semantics. Unlike node transfers, they are variable-size structures.

### Top-level shape

A complex transaction starts with:

- **`input_count: u8`**
- **`output_count: u8`**

Then come the inputs and outputs. Each entry starts with its own **`type: u8`** tag.

The article states:

- there may be zero or more inputs,
- there must be one or more outputs,
- maximum counts are `255` each, a per-transaction protocol bound (DEC-222),
- in practice the block size limit applies, and UTXO outputs per block are additionally capped by the chain-config `max_block_utxo_output` (ID 4, ≤ the build's available-UTXO bitfield width; [Configuration Module Specification](./moonblokz-configuration-specification.md) §4.1), counted over all of a block's complex transactions and enforced at intake (PRD FR9 Tier 1; the bitfield width before the durable lock) and in the FR6 pass (PRD FR6).

A transaction with **zero inputs** is a special `snake_chain` maintenance case used to re-add surviving UTXO outputs.

### 6.1 UTXO input (`input type = 0`)

Fields:

1. **`block_sequence: u32`**  
   Sequence number of the block containing the complex transaction whose UTXO is being spent. The reference is resolved against the current active chain only; within the active-chain window the sequence uniquely identifies a stored block.

2. **`output_index: u16`**  
   Position of the referenced output in the block's UTXO-output stream: UTXO outputs only (balance outputs are not counted), transaction by transaction in block order, output by output within each transaction. This is the output's bit in the block's per-block available-UTXO bitfield (PRD FR34). `u16` matches ID 4 `max_block_utxo_output` and the widest bitfield a build can state (DEC-222); the input is `15 + SIGNATURE_SIZE` = 79 / 63 / 111 B.

3. **`amount: u64`**  
   The referenced output's amount, declared by the spender (DEC-131); it must equal the output's amount. With it every input declares its value, so the transaction's input sum and fee follow from its bytes, and the signature commits to the amount spent.

4. **`signature: [u8; SIGNATURE_SIZE]`**  
   Signature over the whole complex transaction — its serialized bytes with every input's signature field zeroed — using the private key corresponding to the referenced UTXO address (DEC-196). Every input signs the same preimage, so each signer commits to all inputs, all outputs and the `vote` field.

#### Why sequence numbers instead of transaction hashes?

For processing performance (DEC-130): a sequence reference resolves with a RAM-only ancestor walk and one block read, with no hash-keyed index and no re-hashing, is 28 bytes shorter than a hash (20 bytes net of the declared amount), and is the available-UTXO bit position itself. The cost is accepted: Part V preferred transaction-hash references because they survive branch changes, and they do — a spend whose creating transaction is re-included on the new branch after a chain switch stays valid with a hash reference, but not with a sequence reference, which then names a different output. References below the divergence point, and carry-forward across the window boundary, behave the same in both models. The decision and its consequences are recorded in [ADR-016](./blockchain-adrs/ADR-016-sequence-indexed-utxo-input-model.md).

### 6.2 Balance input (`input type = 1`)

Part V says the fields are the same as in a node transfer, except that the signature covers the balance input and all outputs. The preimage is fixed by DEC-196: the whole complex transaction with every input's signature field zeroed, signed with the `initializer`'s key, as for a UTXO input.

That implies:

- `anchor_sequence: u32`
- `initializer: u32`
- `amount: u64`
- `comment: u64`
- `signature: [u8; SIGNATURE_SIZE]`

The balance input is `25 + SIGNATURE_SIZE` = 89 / 73 / 121 B.

Notably, the article does **not** list a standalone `fee` field for the balance input, because fee emerges from input-output difference at the complex-transaction level.

### 6.3 UTXO output (`output type = 0`)

Fields:

1. **`address: [u8; PUBLIC_KEY_SIZE]`**  
   Public key of the output owner, the raw key on every scheme (DEC-253: a hash address was considered, not planned); the output is `9 + PUBLIC_KEY_SIZE` = 41 / 105 / 57 B.

2. **`amount: u64`**  
   Amount assigned to the UTXO.

### 6.4 Balance output (`output type = 1`)

Fields:

1. **`receiver: u32`**  
   Receiving node identifier.

2. **`amount: u64`**  
   Amount sent.

### Complex transaction fee rule

Part V states that a complex transaction is valid only if:

- total input amount is greater than or equal to total output amount,
- and the difference is the transaction fee.

This implies no separate fee field is needed at top level for complex transactions.

The `total input ≥ total output` rule above describes the case Part V addresses directly — complex transactions with at least one input. The zero-input `snake_chain` maintenance case noted in this section follows a separate validity regime defined by [Algorithm 12](#algorithm-12-transaction-and-utxo-preservation-on-tail-drop) and detailed in Algorithm 13's Complex transaction validity subsection: a zero-input complex transaction is permitted only as a carry-forward, the input-vs-output ordering rule does not apply to it, and its inherent fee is zero (the difference cannot be negative because Part V's fee derivation is replaced by the carry-forward's custodian-fee reduction model).

### Algorithmic meaning

Complex transactions are the bridge between the balance world and the UTXO world. They also support the `snake_chain` maintenance operation of re-materializing live UTXOs without normal spend inputs.

## 7. Balance Payload Structure

Balance blocks are much simpler than transaction blocks.

### Header fields

1. **`nodeinfo_count: u32`**  
   Number of balance entries in the block. `u32`, so a balance replay on a large block tier is never split by a count limit (DEC-222); the header is 8 B.

2. **`max_node_id: u32`**  
   The chain-global node-id watermark at this balance block's sequence — i.e., the highest node identifier registered anywhere on the active chain up to and including this block, not a per-block coverage subset count. The blockchain module's `max_known_node_id` derived projection is initialized from the earliest balance block in a candidate segment and is incremented by exactly one on every subsequent registration; any later balance block whose `max_node_id` field disagrees with the forward-traversal-tracked watermark at that block's sequence is exact evidence of invalidity. Source: the chain-global watermark interpretation is normatively pinned by [Blockchain PRD](./moonblokz-blockchain-prd.md) FR50 / FR3 / FR9 (Tier 3) / FR54 (h); the original Part V wording ("highest node identifier known in the block's balance coverage") was ambiguous about whether the field was coverage-scoped or chain-global, and the PRD resolves it as chain-global.

### NodeInfo entry structure

Each node entry contains:

1. **`owner: u32`**  
   Node identifier.

2. **`balance: u64`**  
   Current money balance for that node.

3. **`vote_count: u32`**  
   Current total votes for the node.

4. **`public_key: [u8; PUBLIC_KEY_SIZE]`**  
   Public key used to validate future signatures.

An entry is `16 + PUBLIC_KEY_SIZE` = 48 / 112 / 64 B, so a block carries 39 / 16 / 28 entries and a full 1 000-node balance replay takes 26 / 63 / 36 blocks (DEC-255).

### Algorithmic meaning of `max_node_id`

Part V highlights that `max_node_id` helps nodes verify completeness, especially when a newly joined node is collecting enough balance blocks to reconstruct an active chain. Because node identifiers are sequential, the chain-global watermark interpretation also represents node count coverage. The watermark is incremented exactly once per accepted registration transaction (transaction-by-transaction, including multiple registrations within a single block, which must form a strictly increasing `new_node_id` sequence with stride 1 starting from the pre-block watermark).

### Relationship to `snake_chain`

Balance payloads are the compact state checkpoints that let node-balance history survive the tail drop. Their structure is intentionally small so many node states can be packed efficiently into a block.

## 8. Chain Configuration Payload

Part V keeps the inner parameter catalog abstract; the current design fixes both the envelope and the catalog.

Algorithmically, a chain-configuration payload is treated as:

- first-class blockchain state,
- replayable under `snake_chain`,
- version-sensitive because configuration fields may evolve later,
- and bound to a stable content identity by a dedicated signature from node `#0`'s registering key.

The payload therefore contains:

1. the configuration-content bytes,
2. and a content-signature by node `#0` over the canonical bytes of that configuration content.

This content-signature is distinct from the ordinary block-creator signature in the block header:

- the block header proves who created the specific chain-config block instance,
- the content-signature proves that the configuration content itself is the chain's durable configuration content,
- and every replayed chain-config block reproduces the same configuration-content bytes and the same node-`#0` content-signature byte-for-byte.

The parameter catalog, the bytecode value form, and the virtual machine are specified in the [Configuration Module Specification](./moonblokz-configuration-specification.md).

### Configuration-content override-set structure

The configuration-content bytes carry an **override set**, not a full parameter dump. A chain-config payload lists only the parameters that deviate from the defaults defined in code; any parameter absent from the payload resolves to its code-defined default value. This is consistent with the fall-back-to-default behavior the concept model already assumes when a payload omits an accessor (see [Chain-config blocks concept](./moonblokz-blockchain-concept.md#3-chain-config-blocks)).

The chain-config payload is framed as a count, a contiguous run of entries, and the node-#0 content-signature trailer:

```
config_value_count : u16                        (2 B, little-endian)
config_values      : config_value_count × {
                         key_byte     : u8      (1 B)
                         value_length : u8      (1 B)
                         value        : value_length bytes
                     }
content_signature  : [u8; SIGNATURE_SIZE]       (node #0, over the content region)
```

The **content region** is the count field plus every entry. Its end is **derived** by walking the entries, never read from a fixed offset, which is what makes truncation and trailing padding detectable. The content region is the canonical byte sequence the node-#0 content-signature covers, so every rule that could alter those bytes for a given logical configuration is permanent from the moment a chain exists.

The **key byte** carries both the parameter identity and the form of the value that follows: bit 7 clear means the value is a literal, bit 7 set means it is a bytecode program for the mini virtual machine, and bits 0–6 are the parameter identifier. `0x00` and `0x80` (identifier zero in either form) are invalid, and `0xFF` is reserved as the escape introducing a multi-byte key — a recorded forward-extension path that is not implemented, and that a current decoder treats as malformed content. Identifier `127` is permanently unallocated, because its bytecode form would be `0xFF` and collide with that escape; the usable identifier range is therefore **1–126**.

For a literal, `value_length` must equal the parameter's declared width exactly, which keeps the decoder total: there is no variable-length integer parsing and no ambiguity about zero-padding, and a width mismatch is a clean rejection rather than a silent reinterpretation. For a bytecode value, `value_length` is the program length and is unconstrained by the parameter's width; the program's `u64` result is narrowed to the declared width by saturation. Because the length field is one byte, a program is at most 255 bytes; widening `value_length` to two bytes above a designated key range is a recorded forward-extension path that is not implemented, recorded alongside the multi-byte key escape for the same reason. Not every parameter admits a bytecode value. Array-typed parameters are literal-only because the virtual machine has no array-valued result form; the execution-budget parameter is, because resolving the budget must not itself require running a program; and a parameter carrying a bound that must actually hold is, because acceptance evaluates no program at all — so a declared literal is the only value that can be checked, and refusing the bytecode form is what enforces the bound. One bounded parameter is deliberately left open to a program, and its bound is advisory in consequence: the bound guards a rule rather than a representation, so an out-of-range value simply makes that rule never fire, alike on every node of the chain.

An identifier that the decoder does not know is **rejected, not skipped**: the content of a chain's configuration defines the minimum firmware capability required to participate in that chain. The alternative would let an older node substitute its own default for the unknown parameter and validate against different values than the rest of the network — a consensus split that surfaces no error anywhere.

The parameter registry — the identifier of each parameter, its type, width, default and permitted value forms (parameters take no arguments) — is a single flat key space shared by every consuming subsystem, and is **permanent wire format**: an identifier's meaning cannot change once any chain exists, identifiers are allocated densely and never reused or renumbered, and a new parameter takes the next free identifier. Its authoritative home is the configuration-module specification ([the Configuration Module Specification](./moonblokz-configuration-specification.md) §4 at the repository root), which also owns the resolution model, the acceptance checks, and the virtual-machine execution model. Currently allocated: 1–10 and 20–28 for blockchain parameters, 11–19 for radio parameters, 29 for the virtual machine's execution budget.

## 9. Approval Payload

Part V deferred the approval payload; it states that approval is represented by a multi-signature plus a list of supporting nodes. Its content is now fixed by [Blockchain PRD](./moonblokz-blockchain-prd.md) FR12 / FR21 / FR27 and [ADR-015](./blockchain-adrs/ADR-015-approval-subgroup-selection.md): `supporter_vote_sum: u64`, then the supporters as a signer bitmap over the subgroup ranks, then the aggregated support signature. The binary encoding is fixed by DEC-195 ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR27): `supporter_vote_sum u64 ‖ deviation_sequence u32 ‖ m u8 ‖ signer bitmap (⌈m/8⌉ B, subgroup ranks in ascending node_value order, rank j at bit j mod 8 of byte ⌊j/8⌋, LSB-first; DEC-241) ‖ aggregated signature (crypto-library serialization, signers in rank order) ‖ late_count u16 (DEC-242) ‖ late-node entries (node_id u32, accumulated_vote u32)`, little-endian; the signed content `"MBSUP" ‖ proposer ‖ deviation_sequence ‖ hash(d)` binds it to the deviation.

Algorithmically, this means the payload must be capable of proving:

- which block was approved,
- which nodes supported it,
- and that the approval evidence satisfies the configured majority requirement.

Subgroup selection and the supporting-node set are now defined in [ADR-015](./blockchain-adrs/ADR-015-approval-subgroup-selection.md). The approval evidence therefore only needs to carry actually signing supporters (the proposer writes exactly `r_eff`, one per subgroup rank; DEC-236), so the relevant crypto bound is `required_support ≤ MAX_AGGREGATED_SIGNATURES(backend)` rather than a bound on the full subgroup size.

The approval evidence block payload begins with a `supporter_vote_sum: u64` field, computed by the proposer at approval evidence block creation time per the closed-form formula of [Blockchain PRD](./moonblokz-blockchain-prd.md) FR12 (DEC-216): with `r_eff = min(required_support, ⌊|A'|/2⌋ + 1)` (so `r_eff = ⌊m/2⌋ + 1`), where `m = min(2·r_eff − 1, |A'|)` is the subgroup size from ADR-015, over the voting set `A'`, and `s_j` the post-interest accumulated vote at `proposed_sequence − 1` of the node at rank `j` of the creator order there (`s_0` of the originally-top node `u`, `s_k` of the proposer, `k ≥ 1`), the deviation block `d` and the approval evidence block `e` together contribute `B_k = v(d) + v(e) = r_eff·Σ_{j=0..k} (s_j + vote_scale)` with `cvf = s_0`, so `supporter_vote_sum = B_k − cv(d)`, where `cv(d) = s_k` is the deviation block's own `consumed_votes`. All inputs are projected against the candidate chain that the deviation block extends, from the creator order and votes at `proposed_sequence − 1`, never from the approval evidence block's late-node list. The field is followed by `deviation_sequence`, `m`, the signer bitmap over the subgroup ranks, the aggregated support signature and the late-node list (DEC-195). Other nodes verify the proposer's claim authoritatively at FR9 Tier 3 — on a direct extension of the active head or an already-stored child of it, at chain-switch reconciliation, or in the FR3 pass — by recomputing the formula against the candidate chain's creator order and per-node accumulated-vote projection at sequence `proposed_sequence − 1` and comparing to the recorded `supporter_vote_sum` value; a discrepancy invalidates the approval evidence block. Because the formula depends only on `m` and on the creator order and votes at `proposed_sequence − 1`, the proposer cannot vary the resulting value by choosing which subgroup-eligible signers it admits into the aggregated approval evidence beyond satisfying `r_eff`. It also guarantees that the deviation-bearing branch's combined contribution at the deviation point exceeds every normal-branch per-block contribution at the same sequence (none exceeds `cvf`) by more than `r_eff` of the largest normal blocks, so within the switch bound `H` a later normal-branch supplement cannot overtake the deviation-bearing branch under the branch-value rule, and that every later grace round adds `r_eff·(s_{k+1} + vote_scale)`, so an earlier round's approval evidence submitted late cannot divert the chain without about `r_eff` accomplices, each block worth at most its creator's post-interest vote plus `vote_scale`. Here `vote_scale` is the chain's `vote_scale` (one credit).

## 10. Serialization Rules

Part V explicitly states the blockchain uses **binary serialization**.

### Serialization assumptions

- fields are stored sequentially,
- multi-byte fields use **little-endian** encoding,
- and blocks are both stored and transferred in this binary form.

### Algorithmic significance

This matters because binary layout is not just an implementation detail in a constrained protocol:

- signature scopes depend on deterministic byte layout,
- block hashes depend on exact serialized form,
- fee policy may depend on transaction size in bytes,
- and radio fragmentation works on serialized blocks.

## 11. Radio Packetization Consequences

Part V explains that many blocks or transactions are larger than a physical radio packet, especially on LoRa-like networks where packet size is around 256 bytes.

Algorithmically, this implies:

- a block is the logical blockchain unit,
- but not the physical radio unit,
- so the radio layer must fragment and reassemble serialized block content,
- and any large transaction type must remain valid even when transmitted as multiple radio messages.

This packetization logic is outside the blockchain data model itself, but it is a direct consequence of the data-structure sizes defined here.

## Algorithm 1: Block-Tree Construction

### Objective

Maintain a tree of candidate blockchain histories instead of assuming that one chain is always globally visible.

### Core rule

When a node receives a block:

1. validate its binary structure,
2. inspect `payload_type` and parse the correct payload schema,
3. if the block is a Ready-phase direct extension of the current active head and the creator key is already derivable from that same active chain, treat creator-signature invalidity as immediate exact evidence of invalidity; otherwise defer authoritative signature invalidity decisions to the later candidate-side validation paths,
4. store it unless it is already known (FR11), outside the active-chain window (FR60), or fails a Tier 1 check (FR16),
5. link it to its parent if the parent is present,
6. otherwise index it as a Stored `chain_heads` entry for FR19 parent recovery,
7. retain side branches (FR20), subject to bounded `chain_heads` eviction (FR19) and capacity-pressure eviction (FR57) ([Blockchain PRD](./moonblokz-blockchain-prd.md)).

## Algorithm 2: Missing-Parent Detection and Recovery

### Trigger condition

A node receives a block whose parent block is not present locally.

### Recovery rule

Missing ancestry is tracked per Stored `chain_heads` entry by its tail-point. A throttled scheduler emits at most one request per tick: for the eligible head with the oldest `last_request_timestamp`, it asks for the tail-point's missing parent by hash and `tail_point.sequence − 1`, gated by the chain-config per-head retry interval. Each arriving parent moves the tail-point deeper until the branch connects or is evicted ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR19).

### Best-effort limit

If a leaf disappears without descendants and no later block reveals its absence, that leaf may remain permanently unknown. Recovery therefore aims for convergence on active and relevant branches, not guaranteed reconstruction of every historical leaf.

## Algorithm 2A: Initial Dominant-Chain Acquisition

### Objective

Before a node can operate normally, it must identify a sufficiently complete candidate chain that most likely represents the active network.

### Acquisition process

1. Track every block-tree tip as a `chain_heads` entry.
2. A throttled scheduler emits at most one parent-recovery request per tick, toward the tail-point's missing parent of the Stored head whose retry interval elapsed longest ago (ties: lowest `head_sequence`, then lowest `head_block_id`). No branch is preferred by length or value during acquisition ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR19 / FR46 / FR2).
3. Continue until one of the practical stopping conditions is reached:
   - ancestry reaches block `#0`,
   - or the chain becomes long enough to satisfy the configured active-chain-length target,

   and the candidate chain contains at least one chain-config block. A chain that names no configuration yet is not a candidate: the node keeps collecting and deletes nothing until a chain-config block on it arrives.

### Interpretation

This is a startup convergence algorithm, not yet final semantic validation. Its purpose is to reach a reconstructable candidate chain quickly.

When several candidate segments satisfy a stopping condition at once, the node selects in two steps (DEC-464). Candidates that share their earliest block lie in one tree; among them the node keeps the one first in the Ready-phase branch order — the sum of the per-block values of its header claims above the shared earliest block, then the larger tip serialized size, then the lowest tip hash — reading each block of a valued segment once, and only when a tree holds two candidates. The best of each tree then competes by the highest tip sequence, a tie going to the lowest tip block hash (big-endian): trees share no base, so their values do not compare. Both orders are total and deterministic. The tree step is needed because the Ready-phase correction is bounded: a switch reaches at most `H` below the picked head (FR58), and the Ready entry reclaims every branch whose divergence point lies at or below `S_head − H`, so a longer but lighter pick could remove the heavier branch for good — a restart over the node's own store reached this (AR-029). Across trees the pick remains a bootstrapping choice that branch value (Algorithm 8 / branch selection below) may switch away from within that bound. At a restart over a matured chain, the head marks narrow the candidates first: the marked top (the highest marked sequence) is the old `S_head`, every block off the block `H` below the marked top is dropped, and only heads with a tip at least the marked top compete (DEC-467). See `moonblokz-blockchain-prd.md` FR2 and FR59.

## Algorithm 2B: Full-Chain Reconstruction After Acquisition

### Objective

Once a sufficiently long candidate chain has been found, the node must reconstruct a usable active state from it before entering normal operation.

### Reconstruction process

1. Traverse backward from the candidate chain tip to mark which stored blocks belong to the chosen chain.
2. Before forward replay begins, preload the candidate chain-configuration content from the marked chain and reject the candidate if the in-scope chain-config blocks disagree or if no required chain-config block is present.
3. Traverse forward through the chosen chain to rebuild operational state.
4. Collect node information needed for later signature and balance validation, including per-node seed sources inside the retained segment. Each node is seeded from its earliest in-segment balance entry, or — if no such balance entry exists — from its in-segment registration.
5. Rebuild balances, votes, available-UTXO bitfields, and other active-chain state progressively.
6. When a transaction involves a node before that node's earliest in-segment seed source, apply the pre-seed rule: node-state-dependent checks for that node are temporarily auto-accepted inside the reconstruction pass, while structural, payload-level, chain-config-derived, and UTXO-reference checks that do not depend on that node's pre-state still execute normally.
7. UTXO input existence and per-block available-UTXO tracking (a block's output bits set when it is derived, cleared on spend) continue across the whole pass, including pre-seed zones, because they are resolved from the referenced outputs and the retained segment itself.
8. Validate every other invariant as soon as its prerequisite state is available.
9. If a contradiction, invalid signature, or irrecoverable missing prerequisite appears, apply the [Blockchain PRD](./moonblokz-blockchain-prd.md) FR5 atomic recovery: discard the forward-traversal working set in full and atomically, and either (a) when the offending block can be precisely identified, delete the offending block from durable storage together with every block whose only retained ancestry path runs through it — this explicitly includes the candidate-chain blocks between the offender and the pre-failure tip — or (b) when the offending block cannot be precisely identified, delete exactly one block from durable storage, the candidate chain's head. Then return the chain to Collecting phase. There is no configurable fallback depth; the single-block drop is the fixed fallback.

### Important consequence

Startup validation may therefore be a dedicated reconstruction pass rather than merely the same logic used for ordinary steady-state block extension.

## Algorithm 3: Creator Selection by Voting Over Scoring Module Input

### Objective

Select the next block creator using lightweight locally available information while keeping the scoring module outside the blockchain module boundary.

### Selection process

1. The vote target is resolved outside the blockchain module: the transaction's creator (typically consulting the radio-side scoring module) writes it into the signed `vote` field before submission. The blockchain module never consults the scoring module; it only validates the field ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR55). This radio-derived score is distinct from the per-node **accumulated vote** maintained by the blockchain vote module (see Algorithm 9).
2. Aggregate per-node **accumulated vote** inside blockchain state from the votes already present in accepted transactions and blocks, with each node named by at least one of an accepted block's transactions receiving one configured `vote_scale` credit from that block, however many transactions name it (DEC-176); zero-input carry-forward transactions credit no vote (FR37).
3. When a block should be created, select the node with the highest **accumulated vote**.
4. Break ties by ascending node identifier (FR38).
5. After successful block creation by the selected node, reset that node's **accumulated vote** to zero.
6. `H` blocks after a block it created, add `⌈vote_scale / vote_interest⌉` to that node's **accumulated vote**, so that a node left without votes resumes earning interest (liveness credit, [Blockchain PRD](./moonblokz-blockchain-prd.md) FR37, DEC-178).

### Boundary note

The original article-era framing described vote preference in terms of directly observed valid messages. The current MoonBlokz module boundary moves **vote-target selection** entirely outside the blockchain module: the transaction creator commits the vote target, and the blockchain module neither modifies it nor consults the scoring module ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR55). The vote module tracks each node's **accumulated vote** and determines the next block creator.

## Algorithm 4: Block Creation Readiness

A new transactional block is created when either:

- the currently eligible ordinary mempool transactions can fill at least a configured target percentage of `block_size_limit`,
- or the configured inter-block time has elapsed since the previous block and at least one ordinary transaction can be included.

Tail-drop preservation work is stricter: if a chain-config replay, balance replay, or UTXO carry-forward block is required to prevent loss of state, that replay block is emitted as soon as the local node is eligible to create the next block (expected creator, admitted fallback creator, or deviation proposer), without waiting for the transactional fill threshold or the ordinary inter-block timer, but never by a non-eligible node ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR45); UTXO carry-forward in particular always proceeds without waiting whenever a transaction block is about to drop.

Replay-block content rule: each replay block emitted at the head reproduces every essential-state structure contained in the corresponding dropping tail block, subject to `block_size_limit`. The replay block's payload type matches the dropping block's content category — a dropping balance block is reproduced by a balance replay block carrying NodeInfo entries, a dropping chain-config block by a chain-config replay block carrying the durable-locked configuration, and a dropping transaction block by a transaction block carrying zero-input complex transactions for unspent UTXO carry-forward (which may also carry ordinary mempool transactions up to `block_size_limit`).

Single-payload-type-per-dropping-block invariant: under the registration / complex-transaction mutual-exclusivity rule of Section 3, a dropping transaction block (`payload_type=1`) contains either registrations or complex transactions, but never both, and therefore triggers at most one of the two transaction-driven replay obligations — balance replay (Algorithm 11, when a registration in the dropping block is the only in-window seed source for the newly registered node) or UTXO carry-forward (Algorithm 12, when the dropping block contains complex-transaction UTXO outputs still unspent at drop time). A dropping balance block (`payload_type=2`) triggers balance replay only; a dropping chain-config block (`payload_type=3`) triggers chain-config replay only; a dropping approval-evidence block (`payload_type=4`) triggers no replay obligation. A single tail advance therefore requires at most one replay block at the head, so the active chain length never exceeds `W` in steady-state operation. The replay-bearing creator receives one `replay_block_reward` for the replay block they produce, and creator selection for that replay block follows the ordinary creator-order projection.

Approval-workflow exception: under the approval workflow (Algorithm 6), the deviation block's creator (the proposer) is the only authorized creator of every block on the deviation-bearing branch above the deviation block. Consequently every intervening `snake_chain` essential-state replay block required between the deviation block and the associated approval evidence block is also created by the proposer. The replay-block content rule above still applies — each replay block reproduces the essential state of the dropping block matching its payload type — and the proposer accumulates one `replay_block_reward` for each such intervening replay block they create, in addition to ordinary `mined_amount` per accepted block.

Parts IV and V add two further constraints:

- maintenance work may have to consume part of the available block capacity before ordinary traffic,
- and `block_size_limit` limits what can be packed into a single block.

Source: the per-replay-type content rules originate in Parts III–V; the always-without-wait carry-forward rule, the approval-workflow attribution, and the single-payload-type-per-dropping-block invariant follow from the registration / complex-transaction mutual-exclusivity rule of Section 3 and from the per-payload-type single-replay scheduling that Algorithm 11 and Algorithm 12 rely on.

### Mempool replenishment

To stay prepared for becoming the block creator at any later moment, the blockchain module shall periodically emit an outbound mempool-replenishment request to the network whenever its mempool does not hold enough transactions to reach the transactional fill threshold. This behavior is not gated on the local node being the currently expected creator: any node whose mempool is below that threshold solicits additional content continuously, so that if the creator role shifts to it (through normal vote progression or through grace-period expansion), it already has the transactions needed to produce a sufficiently filled block.

The request carries the hash CRC32 values of the mempool transactions the module could include in its next block — the includable set in the FR45 selection order, at most one block's worth (FR46, DEC-461) — IEEE CRC32 over each canonical transaction hash, matching the `hash_crc32` values in the compacted mempool index. Responding nodes treat any of their own mempool transactions whose `hash_crc32` matches an entry in the request as already-known to the requester and skip them; the responder returns at most one transaction the requester lacks, chosen uniformly at random, preferring candidates whose fee-per-byte beats the lowest one in the snapshot intersection; the choice is deliberately non-deterministic across nodes ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR43). CRC32 collisions across different canonical transaction hashes are accepted as benign over-exclusion at this surface (the over-excluded transaction is simply skipped on this round and may be supplied on a later replenishment exchange); no full byte comparison happens during replenishment evaluation, because `hash_crc32` is the compact mempool replenishment identifier in MoonBlokz.

- The request period is the chain-config parameter `mempool_replenishment_interval_ms` ([Configuration Module Specification](./moonblokz-configuration-specification.md) §4.1); the first request after the content drops below the threshold, or after the module enters Ready phase, waits a seeded random delay of up to one period, so the nodes one full block drops below the threshold together do not request at once (DEC-461); requests run only in Ready phase (FR46).
- Requests are emitted only while the mempool content is below the transactional fill threshold; once the threshold is reached, no replenishment traffic is generated until the mempool drops below the threshold again (for example, after a block is accepted and its transactions are removed).
- Replenishment is an ordinary first-class behavior of the blockchain module, not a radio-layer or operator-driven concern: the decision of when to ask, how often, and when to stop belongs to the blockchain module.
- The radio layer is responsible only for the transport of the request and for the delivery of responding transactions back into the module through the normal transaction-intake surface.

This closes the gap between passive mempool acceptance (radio-delivered transactions arriving on their own) and the readiness obligation that applies to every node: when the network's natural traffic is insufficient, the module actively solicits the missing content rather than waiting indefinitely and then being caught unprepared when the creator role arrives.

## Algorithm 5: Grace-Period Controlled Deviation

### Objective

Allow the network to recover when the selected creator does not produce a block.

### Grace-period expansion

The expansion is local admission: it decides when the local node may create a block and when it may support a deviation, never which received block is valid. Validity stays "the FR38 top, or any node for a deviation block" (I-10; DEC-183, DEC-404). Ranks count from 0, the top being rank 0 (DEC-408).

1. Each node takes its own expected creation time for position `p`, `t_exp = min(t_fill, max(t_accept + inter_block_interval_ms, t_first))`, from when it accepted block `p − 1` and when its own mempool first held an includable transaction and enough to reach the fill threshold (DEC-186). While its mempool holds nothing includable, no expiry is scheduled: a creator with nothing to include is not late; at a clean slot only clean transactions count (DEC-492). A due twin fact block is content: in the direct case it arms the origin too (DEC-500, DEC-501). The node records these moments when they happen and does not withdraw a set `t_exp` while the schedule lives, so a node that never held an includable transaction for `p` supports no deviation there (DEC-488). The schedule lives while the active block at `p − 1` stays the same block: a deviation at `p`, a switch between approval-less siblings and the proposer's replay blocks keep it; anything else restarts it (DEC-489).
2. Until the first expiry, `grace_period_window_ms` after `t_exp` (4 minutes by default), only the top (rank 0) may create.
3. The first expiry admits rank 1; each further expiry, one grace step (`grace_period_step_ms`, 15 minutes by default — about the time an approval takes to reach most nodes; DEC-203) after the previous, admits the next rank, so the `k`-th expiry admits rank `k`.
4. The expansion has no upper bound and continues while deviations at `p` await approval. An expiry that admits a rank re-evaluates support for the held deviation blocks of that rank, once each (a rank marker, one support per tick; DEC-491). An admitted fallback whose head is another proposer's approval-less deviation re-proposes it on `p − 1` under its own creator fields and sends it even while it stays a side block (DEC-493, DEC-494); the top does not (DEC-496). An admitted rank makes a due twin fact block itself, in deviation form, rather than an ordinary deviation, and DEC-200's sibling re-proposes it like any deviation (DEC-501, DEC-505). Because the times are local, nodes admit a rank at different moments; branch value (FR21) decides between the approved branches that result.

### Accumulated-vote reset is applied only to the first node

Grace-period expiries only widen the admitted creator prefix; they reset no accumulated vote (FR47). As a data-size optimization, **only the originally-top node's (the first node's) accumulated vote is reset to zero**, and the reset is applied when the deviation block is accepted onto the active chain, not at window expiry ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR37 / FR44 / FR47). All other nodes that are admitted in later expansion steps but still miss the chance to produce the block — the second-ranked, third-ranked, and so on — **retain their accumulated vote unchanged**. There is exactly one reset per fallback cycle, regardless of how many grace-period expansions occur before some admitted node finally produces a block.

This is sufficient for anti-capture dynamics because the originally-top node carries the full penalty; it is also sufficient for audit purposes because the subsequently admitted nodes are the ones that are given the chance to create, not penalized for inactivity in that cycle.

## Algorithm 6: Approval Process

### Objective

Legitimize deviation from the default creator-selection result and make the deviation-bearing branch competitively defensible against later normal side branches.

### Approval flow

1. An eligible node proposes and creates a deviation block after the applicable grace-period condition; this block may extend the creator's current active chain immediately; when the creator's head is another proposer's approval-less deviation at the same sequence, the block is created on their shared parent as a sibling (DEC-200).
2. Other nodes send digitally signed support messages for that proposed block when its parent lies on their active chain and they hold neither a validated approval evidence block nor a validated block by the originally-top node for that sequence (FR12, DEC-183, DEC-200, DEC-239).
3. As soon as the proposer collects the predetermined support package — the majority `r_eff = min(required_support, ⌊|A'|/2⌋ + 1)` of the deterministically selected subgroup — it creates another block containing approval evidence.
4. The branch containing that approval evidence becomes the legitimacy-bearing and branch-value-competitive branch for that deviation.

### Supporting subgroup

The set of nodes whose support signatures count toward an approval is selected deterministically by the rule defined in [ADR-015](./blockchain-adrs/ADR-015-approval-subgroup-selection.md), which also defines which nodes are considered "active" for this purpose. The approval flow above is independent from the selection mechanics, and the seed and ordering formulas are not duplicated here.

### Fallback when support is insufficient

When an approval cannot collect enough support in time, the subgroup is not widened. The grace-period expansion in Algorithm 5 admits the next-ranked creator candidate, which starts a new approval with its own freshly derived subgroup. Later grace steps are sized to about one approval round (DEC-203), so a new round starts mainly when the previous one is slow or has failed, and a sibling deviation collects support while the earlier one is still pending (DEC-200).

### Important notes

- approval is slower and heavier than normal block creation,
- approval is exceptional, not the preferred path,
- and the approval evidence mechanism is essential because deviation must be provable later from blockchain state.

## Algorithm 7: Penalty Handling

### Trigger condition

The highest-voted node fails to create the expected block within its grace period.

### Penalty rule

Reset the accumulated vote of that first missed node to zero. The reset takes effect in the forward-extension step that accepts the deviation block, is recorded through `first_voted_node` / `consumed_votes_from_first_voted_node`, and is rolled back if a chain switch demotes that branch ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR37).

## Algorithm 8: Branch Value Calculation

### Objective

Choose the effective blockchain branch from the block-tree using local information.

### Value rules from Parts III and V

- a normal block’s value equals the spent accumulated vote associated with that block (recorded as `consumed_votes` in the block header);
- an approval block’s value equals the value carried in its `supporter_vote_sum: u64` payload field at the start of the approval evidence block’s payload (per Section 9 of this document); the proposer computes the field by the closed-form formula of [Blockchain PRD](./moonblokz-blockchain-prd.md) FR12, `supporter_vote_sum = B_k − cv(d)` with `B_k = r_eff·Σ_{j=0..k} (s_j + vote_scale)` (Section 9; DEC-216), from the creator order and post-interest votes projected against the candidate chain at sequence `proposed_sequence − 1`, and the value is validated authoritatively at FR9 Tier 3 (direct extension, stored child, chain switch or FR3 pass) by recomputing the formula and comparing — a discrepancy invalidates the approval evidence block; until then, as on a side branch, the claimed value counts, clamped per block at `VALUE_CAP` (DEC-259, DEC-264); the `consumed_votes_from_first_voted_node` field of the deviation block records the originally-top node’s post-interest, pre-credit accumulated vote (verified at Tier 3 and used to undo the penalty) and does **not** contribute to the approval evidence block’s value;
- a `snake_chain` essential-state replay block (chain-config replay per Algorithm 11, balance replay per Algorithm 11, or zero-input UTXO carry-forward per Algorithm 12) intervening between a deviation block and its associated approval evidence block contributes value zero, because such blocks carry `consumed_votes = 0` by deliberate header construction (per [Blockchain PRD](./moonblokz-blockchain-prd.md) FR27);
- and the necessary vote-consumption information for normal blocks (`consumed_votes`) and the auditable deviation-record information for deviation blocks (`first_voted_node`, `consumed_votes_from_first_voted_node`) are preserved explicitly in the block header because full history may later disappear.

### Branch selection and tie-break

The active branch is the operationally admissible candidate branch with the highest cumulative branch value. Operationally admissible means the candidate retains a continuous tip-ending segment long enough to cover the full active-chain window: once the chain has matured to length `W`, this means at least `W` blocks on that candidate branch; before the chain first reaches length `W`, the admissible bootstrap case is a genesis-anchored candidate spanning the entire currently existing chain from block `#0` to its tip. Maturity needs no stored state: the chain has matured once `S_head − S_tail + 1 ≥ W`, and a matured candidate is admissible iff its tip sequence is at least `S_tail + W − 1`. A deviation-bearing branch that does not yet contain its associated approval evidence block does not overtake the corresponding normal branch. The deviation block's own `consumed_votes` is never higher than the ordinary top-creator contribution that would have won at that same sequence: both are post-interest, pre-credit accumulated votes, and the originally-top node leads the creator-order. Equal votes tie, and approval is the mechanism that can later make the deviation branch competitive. When two or more candidate branches are tied on cumulative branch value, the tie shall be resolved deterministically in the following order: first by the **serialized size of the branch tip block in bytes** (larger size wins — under equal vote-derived branch values, the branch carrying more block content is preferred); then, if still tied, by the **lowest tip block hash** interpreted as a big-endian unsigned integer. The tip creator's node identifier is not a criterion ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR21). Collecting-phase candidate selection applies this order inside one block tree, over the header claims above the candidates' shared earliest block, and picks the highest tip sequence across trees — see Algorithm 2A and `moonblokz-blockchain-prd.md` FR2 (DEC-464).

## Algorithm 9: Anti-Capture Vote Interest

### Threat addressed

A small group may try to dominate block creation by generating many transactions and repeatedly accumulating creator rights.

### Interest rule

If a node has accumulated vote `x`, then each accepted block updates that node's accumulated vote in checked integer arithmetic as `raw_bump := floor(x × vote_interest / vote_scale)`, `interest_bump := min(raw_bump, vote_scale)`, and `x := x + interest_bump`, where `vote_scale` is the numeric value of one received vote credit, the denominator of the anti-capture rule, and the maximum per-block interest bump, while `vote_interest` is the per-block growth numerator. `floor(a / b)` here is ordinary unsigned integer division. This interest pass applies to every node, including the block creator; the creator's accumulated vote is then reset by the later FR37 creator-reset step, and the block's `consumed_votes` header records the creator's post-interest value from before the block's own vote credits, so a block's own credits never enter its branch value. The checked update does not saturate: an overflow would be invalid because it would make the FR23 reverse walk ambiguous.

## Algorithm 10: snake_chain Tail Advancement

### Objective

Maintain a bounded active chain length while preserving all information required for continued operation.

### Core rule

1. Maintain an active-chain window of configured length `W`; until the chain reaches length `W` the tail does not advance.
2. After that, every head extension that would drop a tail block carrying essential state must itself be (or carry) the preserving replay block.
3. An inbound head extension that fails to preserve the at-risk state is invalid ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR48).

## Algorithm 11: Essential Block-Type Preservation

### Chain-config rule

If a chain-config block would drop out of the active chain:

1. create a new chain-config block at the end of the chain,
2. repeat the same configuration content,
3. temporarily prioritize this maintenance action over optional work.

### Balance-block rule

If balances would be lost from the active chain:

1. identify the affected nodes,
2. take each entry's (balance, accumulated vote, public key) as of sequence `block.sequence − 1`,
3. create a balance block at the head holding the first `min(N_active, K_max)` registered nodes strictly ascending by (`seed_source_sequence`, `node_id`): the mandatory entries, which all have the smallest seed source, then the bonus pack, up to `block_size_limit` (DEC-517; the mandatory bonus-pack rule; any other entry set is invalid, [Blockchain PRD](./moonblokz-blockchain-prd.md) FR50),
4. ensure the living chain still contains balances for all affected nodes and therefore preserves full rolling-window coverage across the chain,
5. rely on the fact that this replay step fits into one balance block because a single tail advance makes only one block's worth of seed sources newly droppable and the replacement block only has to restate the nodes affected by that frontier.

## Algorithm 12: Transaction and UTXO Preservation on Tail Drop

### Objective

Allow old transaction blocks to disappear without losing live address-state.

### Rule when a transaction block is dropped

1. inspect the dropped block’s transactions,
2. discard balance outputs that no longer need preservation,
3. read the dropping block's per-block available-UTXO bitfield (per [ADR-016](./blockchain-adrs/ADR-016-sequence-indexed-utxo-input-model.md)) to classify each UTXO output as unspent (bit `1`) or not on the current active chain; a block with no set bit carries nothing forward and needs no read; a block with a set bit is read once, and an output must be carried forward only when its amount exceeds the custodian fee — when none does, the block drops with no carry-forward transaction (DEC-330),
4. create a special **complex transaction with zero inputs** whose outputs correspond to the still-unspent UTXOs identified in step 3, in the dropping block's output order (DEC-520),
5. reduce each re-added UTXO by the custodian fee,
6. discard any UTXO whose amount is at most the custodian fee (DEC-196): an output is carried only when its amount exceeds the fee, so no zero-amount output arises.

Repeated carry-forward is intentionally self-clearing: each preservation step reduces every surviving UTXO by the custodian fee, and once the remaining amount falls below that fee the UTXO disappears instead of being replayed again. The custodian fee is therefore the long-run relief mechanism that eventually clears retained carry-forward-only residue.

### Compression rule

There is no cross-block compression: each carry-forward transaction maps 1:1 to the single dropping tail block, with no coalescing across tail blocks, and a block holds at most one (DEC-520). The carrying head block may additionally hold ordinary mempool transactions (no registrations) up to `block_size_limit` ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR51 / FR45).

## Algorithm 13: Transaction Validity Rules by Structure

Part V makes several structural validation rules explicit.

Common to every structure below: each node identifier a transaction references — the initializer and receiver of a node transfer, the initializer of a registration, and each balance input's initializer and balance output's receiver of a complex transaction, alongside the `vote` field — must name a node that exists at the transaction's inclusion point. Because node identifiers are assigned with stride 1 and never reused, existence is decided by the `max_known_node_id` watermark alone (`node_id` within `[0, max_known_node_id]`), so the test holds even for a node whose balance state has not been re-derived from a within-window seed source. See [Blockchain PRD](./moonblokz-blockchain-prd.md) FR6 for the normative rule and its block-`#0` waiver.

### Node transfer validity

A node transfer is valid only if:

- the initializer has sufficient balance for amount plus fee,
- the block sequence is strictly greater than `anchor_sequence`, and `anchor_sequence ≥ max(0, block sequence − W)`,
- the signature is valid,
- and the transaction is not a duplicate of an already accepted identical transaction.

### Registration validity

A registration transaction is valid only if:

- the initializer is an existing node,
- the block sequence is strictly greater than `anchor_sequence`, and `anchor_sequence ≥ max(0, block sequence − W)` (DEC-356),
- the initializer can pay registration price plus fee,
- `new_node_id` equals `max_known_node_id + 1` at its intra-block position ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR6),
- the public key is unique,
- the `new_key_signature` proves possession of the corresponding private key (`verify_possession`, DEC-248),
- and the initializer signature is valid.

### Complex transaction validity

Complex transactions follow two distinct validity regimes depending on whether the transaction has any inputs. The split is dictated by the existence of the zero-input `snake_chain` maintenance case introduced in Section 6 and made operational by [Algorithm 12](#algorithm-12-transaction-and-utxo-preservation-on-tail-drop).

#### Complex transaction with at least one input

A complex transaction with at least one input is valid only if:

- every referenced UTXO input resolves against the current active chain: the block at `block_sequence` lies in the consuming block's own window, `s − W + 1 ≤ block_sequence < s` (DEC-196), and the corresponding bit in that block's available-UTXO bitfield is `1` (the output exists and is unspent; this also covers `output_index` past the block's UTXO-output stream) per [ADR-016](./blockchain-adrs/ADR-016-sequence-indexed-utxo-input-model.md),
- every balance input is valid against current balance state, with `block sequence > anchor_sequence ≥ max(0, block sequence − W)`,
- every input signature is valid over the single DEC-196 preimage — the transaction's full bytes with every input's signature field zeroed — each against its own key: a UTXO input against the referenced output's address, a balance input against its `initializer`'s key (DEC-331, DEC-332),
- total inputs are greater than or equal to total outputs,
- no resulting node balance becomes negative,
- and, with no UTXO input, its ordered balance inputs do not repeat an already accepted transaction's (DEC-354).

#### Zero-input complex transaction

A zero-input complex transaction is permitted only as a `snake_chain` UTXO carry-forward, and its validity is governed exclusively by the carry-forward rules of [Algorithm 12](#algorithm-12-transaction-and-utxo-preservation-on-tail-drop). The rules of the with-input case above — in particular the `total inputs ≥ total outputs` rule — do not apply to it: by construction a carry-forward has zero inputs and one or more positive outputs, and a complex transaction with no output is invalid in either regime (DEC-308, DEC-330). A zero-input complex transaction that does not satisfy Algorithm 12's carry-forward correctness rules — including one whose outputs do not exactly match, after custodian-fee reduction and below-fee discard, the unspent UTXOs of the single tail block that its carrying head block drops — is invalid ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR51).

## Algorithm 14: Node Registration

### Objective

Permit network growth without making Sybil-style expansion free.

### Default registration flow

1. an existing node creates a registration transaction,
2. the initiator pays the configured registration amount and transaction fee,
3. the transaction registers a new public key as a node,
4. the registration price is absorbed by the network rather than paid to a specific node; the ordinary transaction fee is a distinct amount and is handled separately.

### Self-registration only at genesis

The one self-registration is node `#0`'s own, in block `#0` (Algorithm 17, [Blockchain PRD](./moonblokz-blockchain-prd.md) FR54). The article's configurable variants — free self-signed joining and node-`#0`-only registration — are not part of the design; only the registration price is configurable, and a price of `0` makes sponsored joining free *(Project Lead decision, 2026-10-12)*.

## Algorithm 15: Balance-Block Scheduling for New Nodes

A registration is itself a valid seed source, so no balance block is needed at registration time. A balance block stands only where (1) some node's latest seed source is the dropping tail block (Trigger 1), or (2) the spacing trigger of Algorithm 16 holds (Trigger 2); a balance block anywhere else is invalid (DEC-519) ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR50).

## Algorithm 16: Balance-Block Distribution Optimization

### Objective

Keep the active chain efficient by spreading balance blocks across it rather than clustering them. This is an MVP rule ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR50 Trigger 2).

### Rule

When, at `s − 1`, the chain is at length `W`, no mandatory replay is pending, `s` is neither a clean slot nor inside a run, no twin fact block is due, and the distance since the latest balance block exceeds `expected_balance_block_spacing = ⌈W / ⌈N_active / K_max⌉⌉`, the block at `s` must be a balance block filled purely by the bonus-pack order: the trigger is mandatory, and the eligible creator makes the block at once, with an empty mempool too (DEC-519). This pushes balance blocks toward even spacing. Tail-imminent replay is never delayed, and a due twin fact block goes first.

## Algorithm 17: Genesis Initialization

Part IV defines a two-block initialization sequence.

### Genesis rule

1. **Block `#0`** is a transaction block created by node `#0`.
2. It contains:
   - a registration transaction for node `#0`,
   - and a transfer from node `#0` to itself containing the initial total network currency.
3. **Block `#1`** is the chain-config block created by node `#0`.

### Special handling

The first block is processed differently from later blocks:

- blocks `#0` and `#1` must both be signed with node `#0`'s registering key, and the bootstrap exceptions apply only to a block at sequence 0 or 1 whose content matches the fixed genesis description ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR54),
- it bypasses normal balance checks,
- it bypasses normal fee calculations,
- the no-self-vote rule and the vote-target validity rule (Section 3 above and Algorithm 13) do not apply to its transactions: at genesis time node `#0` is the only existing node, so its registration transaction and self-transfer carry `vote == 0` (node `#0` votes for itself), and this is the only consistent choice; from block `#2` onward both rules resume in the ordinary way for every other initializer, but two narrow chain-wide exceptions remain in force for the lifetime of the chain — `vote == 0` is always accepted as a valid vote target, and `initializer == 0` with `vote == 0` (a node-`#0` self-vote) never violates the no-self-vote rule, so node `#0` retains a valid vote choice even while it is the only registered node and can therefore issue further registration transactions before any non-genesis node exists,
- the `max_known_node_id` watermark is initialized to `0` directly at genesis (no balance block exists in the genesis segment to seed it from), the `new_node_id == max_known_node_id + 1` rule of registration validity is replaced for the block `#0` registration by the explicit invariant `new_node_id == 0`, and the watermark is not incremented by the block `#0` registration (post-genesis the watermark equals `0`, matching the highest-known-node-id semantics of `max_node_id` in balance-block payloads),
- and block `#1` carries a content-signature by node `#0`'s registering key over the canonical configuration-content bytes, distinct from the ordinary block signature in the header.

## Algorithm 18: Approval and snake_chain Precedence

### Conflict addressed

Two rules may compete:

- dropped chain-config, balance, or unspent-UTXO state must be replayed at the head of the chain,
- and approval deviations require an approval evidence block to be added.

### Precedence rule

The stronger rule is the `snake_chain` repeat-block rule.

### Consequences

1. essential state-preservation blocks may be inserted before the approval evidence block,
2. multiple blocks may appear between the deviation block and its approval evidence block,
3. those intervening replay blocks remain part of the same proposer-controlled deviation-bearing branch and do not by themselves start a fresh approval cycle for the already-pending deviation,
4. intervening replay blocks are spaced by the chain-config `deviation_replay_insertion_delay_ms`, which also applies after the deviation block ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR29); while the support package is incomplete the proposer emits none that would close `p` (FR27, DEC-240),
5. once the required support package is complete, the proposer may emit the approval evidence block immediately; this step is not gated by ordinary transactional block-fill thresholds, ordinary inter-block timer conditions, or the presence of ordinary mempool transactions.

## Algorithm 19: Chain-Part Maintenance

Branch bookkeeping is the FR19 `chain_heads` table; no separate chain-part structure exists. The article-era chain-part idea (partial chains tracked by start and end references) is superseded as follows: branch tracking is **tip-oriented** through the FR19 `chain_heads` table (every block-tree tip indexed with per-head metadata: head_block_id, head_sequence, connected flag, tail-point cache for Stored heads, connection-point cache for Connected/Active heads, and `last_request_timestamp` for Stored heads, and `branch_value` for Connected/Active heads). Common ancestors are not separately enumerated; they are implicit in the block-tree graph. Block-level shared-ancestry membership is captured by the per-block `head_ref_count` field (FR18 / FR19), maintained as a **branch-count / out-degree** — the number of distinct child-edges of the block that lead toward a head (DEC-043; *not* a path-count of "how many chain_heads entries' ancestry passes through the block", which would make the eviction back-walk leak shared trunk blocks — see FR19's branching-mutation and eviction rules) — this is sufficient for bounded eviction without explicit common-ancestor tracking. The chain_heads table is bounded by `chain_heads_max_capacity` and supports a deterministic eviction discipline (smallest non-active `head_sequence` wins; head_ref_count protects shared blocks). See FR19 and FR20 for the full normative rules.

## Algorithm 20: Storage-Pressure Branch Eviction

### Objective

When bounded block storage or the bounded `chain_heads` table is exhausted, the node must free space without losing the most operationally valuable branch information.

### Eviction rule

1. Examine the retained side-branch heads.
2. Select the retained side branch whose tip has the lowest cumulative branch value.
3. Break ties by lowest tip sequence, then by lowest tip creator node identifier, then by the lowest tip block hash interpreted as a big-endian unsigned integer.
4. Delete blocks backward from that branch tip until reaching a shared ancestor or divergence point that must remain.
5. Refresh the branch bookkeeping after the eviction.

### Interpretation

Each block-storage pressure event evicts exactly one side branch, never active-chain or verification-horizon blocks (FR57). In Ready phase a Stored branch goes before any Connected one (the one farthest from `S_head` first), and the rule above ranks the Connected ones; overflow of the `chain_heads` table uses the same order, and in Collecting both evict the lowest `head_sequence`, walking back by `head_ref_count` (FR19, FR57, DEC-188, DEC-522). With nothing evictable the incoming block is refused as unstorable. Independently, side branches whose divergence point left FR58's switch bound (`D ≤ S_head − H`) are reclaimed as soon as the head moves them out (FR58) ([Blockchain PRD](./moonblokz-blockchain-prd.md)).

## Algorithm 21: Block Status Progression

### Objective

Represent the fact that a known block can move through several operational states before it is trusted or used by the active chain.

### Status model

Blocks carry one of three statuses: **Stored** (parsed, passed Tier 1), **Connected** (ancestry reaches the active chain, passed Tier 2), and **Active** (on the active chain, verified at Tier 3). Transitions are Stored → Connected → Active; Stored → Active in one step via the FR3 pass; and Active → Connected on chain-switch demotion. Invalid is a terminal classification that triggers deletion, not a status. Missing ancestry keeps a block Stored ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR9).

## Algorithm 22: Active-Chain Switch and Recomputation

### Objective

When a side branch overtakes the current active branch, the node must move every dependent active-state projection to the new branch.

### Switch rule

1. A switch is triggered only when a non-active head's `branch_value` exceeds the active head's (FR21 tie-break), re-evaluated after a head extension or a Stored → Connected transition (FR22).
2. The switch is one atomic step-wise walk: undo blocks back to the common ancestor, then apply the new branch forward. Every projection — including the mempool — is updated per block, with no separate mempool phase, and the demoted blocks become Connected (FR23; [architecture](./moonblokz-blockchain-architecture.md) §4.2 `reconciliation.rs`).
3. Only a branch that diverges within `H` blocks of the node's own head (`D ≥ S_head − H + 1`) may become active; a deeper one is reclaimed, and Ready phase has no full-reconstruction path ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR21–FR23, FR58).
4. Same-parent twins — the creator's two signed children of one parent — are ordinary siblings: branch value decides between them like any other (DEC-503). A twin fact block on a branch resets the equivocating creator's accumulated vote and drops its credits for `H` blocks ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR70–FR72).

### Interpretation

This algorithm clarifies that an active-chain switch is not only a pointer change. It is a state recomputation event.

## Algorithm 23: Effective-Chain Determination Under snake_chain

A node determines the effective blockchain by:

1. storing the known block-tree,
2. recovering missing ancestors when possible,
3. tracking creator-selection and approval outcomes through vote-derived value,
4. preserving chain configuration, balances, and live UTXOs within the active-chain window,
5. selecting, among operationally admissible Connected/Active heads, the one with the highest branch value, using the FR21 tie-break (preservation is a validity condition, not a value term; [Blockchain PRD](./moonblokz-blockchain-prd.md) FR21 / FR48),
6. following the branch whose structure, value, and retained active state make it the winning effective chain.

## Algorithm 24: Efficiency Estimation

Part IV provides explicit efficiency formulas.

### Balance-only efficiency

Given:

- `chain_length` = active chain length in blocks,
- `node_count` = total number of nodes,
- `balance_per_block` = number of balances per block,

then:

- `number_of_balance_blocks = node_count / balance_per_block`
- `number_of_non_transaction_blocks = node_count / balance_per_block + 1`
- `efficiency = (chain_length - number_of_non_transaction_blocks) / chain_length`
- equivalently `efficiency = 1 - node_count / (balance_per_block * chain_length) - 1 / chain_length`

The article’s examples indicate that balance-related `snake_chain` loss is typically below 5% in normal setups.

### UTXO-related efficiency

For re-added UTXOs, the same general pressure applies, but the cost can become much worse because the number of UTXOs is not naturally capped by node count.

## Algorithm 25: Serialization and Fragmentation Boundary

Part V adds an important boundary rule.

### Logical rule

The blockchain validates and stores **whole serialized blocks**.

### Physical transport rule

The radio layer may split those serialized blocks into smaller packets because physical packets are smaller than blocks.

### Consequence

Any transport design must preserve:

- deterministic reconstruction of the original byte stream,
- stable hash and signature verification after reassembly,
- and bounded handling of partial or missing fragments.

The exact packet format is outside the scope of the article, but the boundary itself is explicit.

## Algorithm 26: Local Active-Chain Query Surface

### Objective

Expose a practical local-facing blockchain truth surface without requiring full internal branch observability.

### Query model

1. A transaction query returns exactly one of Unknown, In-mempool, or Confirmed; Confirmed also carries the active-chain depth (FR40).
2. A node-balance query returns the current balance and accumulated vote, optionally with depth; an address query returns the address's UTXOs (FR41).
3. Block queries resolve only against the current active chain, and only in Ready phase (FR42); in Collecting phase these queries report not-ready (FR1) ([Blockchain PRD](./moonblokz-blockchain-prd.md)).

### Interpretation

This query surface is intentionally product-facing and active-chain-centered. It does not deny the existence of side branches internally, but it avoids turning the default local interface into a full branch-inspection API.

## Failure and Limit Cases

### Majority-loss stall condition

As already described in Part III, approval may fail if too many active nodes disappear too quickly.

### UTXO saturation stall

If re-added live UTXOs occupy all available block capacity, the chain may temporarily stall because no additional transactions can fit. The blockchain module performs no special saturation detection, status reporting, log emission, mempool admission backpressure, or replay deferral: ordinary block creation continues against whatever pending replay obligations exist, producing a sequence of replay-bearing blocks that admit no ordinary mempool transactions. The condition self-clears across many tail-advance cycles because the fixed custodian fee reduces every surviving carried-forward UTXO at each carry-forward step until UTXOs whose amount is at most the custodian fee are discarded under FR51's below-fee rule (DEC-196), eventually freeing block capacity for ordinary mempool transactions again. The mempool continues to accept new transactions normally throughout. Source: this no-special-handling rule is normatively pinned by [Blockchain PRD](./moonblokz-blockchain-prd.md) FR52 / FR51 (MVP stance tracked as [OG-005](./moonblokz-open-gaps-register.md)).

### Sequence Wrap-Around

**MVP rule.** In MVP, the `sequence: u32` field is a strictly increasing unsigned 32-bit value with a hard ceiling at `u32::MAX − 1`. The blockchain module shall not create or accept any block whose declared `sequence == u32::MAX`: block creation suspends structurally once the active-chain head reaches `sequence == u32::MAX − 1`, and every inbound block with `sequence == u32::MAX` is exact evidence of invalidity at intake regardless of its `previous_hash` linkage. Within the MVP sequence space the chain never wraps, and every sequence comparison (active-chain-window membership, `anchor_sequence` bounds, head/tail ordering, out-of-window detection per Algorithms 2A / 10 / 13, branch-value admissibility per Algorithm 8) is interpreted with simple unsigned-integer ordering of `u32` values. Reserving `u32::MAX` as an always-rejected sentinel avoids any boundary-condition ambiguity at the ceiling — no legitimate `u32::MAX` block exists to which a wrap-around continuation could attempt to link. This is a deliberate MVP scope decision: any realistic embedded-LoRa deployment is expected to remain far below `2^32 ≈ 4.29 billion blocks` over the project's intended lifetime.

**Post-MVP framing (deferred, not implemented in MVP).** A future revision is expected to introduce sequence wrap-around handling so that the chain can grow indefinitely across the `u32` boundary. The current planning direction (not yet binding) anticipates:

- a circular sequence space modulo `2^32`, in which a newly created head block whose predecessor (resolved by `previous_hash`) has `sequence == u32::MAX` carries `sequence == 0` and forward extension continues from there;
- a wrap-block-vs-genesis discrimination rule based on content match — the original genesis blocks remain pinned by their FR54 content (block `#0`: a node `#0` registration with `new_public_key == node_zero_public_key` plus a node `#0` self-transfer carrying the chain's `initial_total_network_currency`; block `#1`: the chain-config block whose content matches the durable-locked configuration), and the bootstrap-only validation exceptions of Algorithm 17 apply only to those original genesis blocks identified by content match, never to wrap-blocks;
- ancestry-based sequence-comparison rules so that active-chain-window membership, `anchor_sequence` bounds, head/tail ordering, and out-of-window detection remain consistent across the wrap point; an implementation may still use the modular distance `(S_head − target) mod 2^32 < W` as an equivalent fast check while the chain is fully in window, falling back to ancestry traversal when an ambiguity arises;
- re-scoping of genesis-anchored bootstrap clauses (Algorithm 2A genesis-anchored stopping condition, Algorithm 8 genesis-anchored admissibility) so they refer exclusively to the original genesis identified by content match — once the chain has wrapped at least once, the original genesis has long since left the active-chain window and only the active-length-satisfying clauses apply.

None of this post-MVP behavior is implemented in MVP; it is tracked as [OG-010](./moonblokz-open-gaps-register.md). FR53's MVP rejection of `u32::MAX` keeps the wrap surface closed until that work is taken up.

Source: the MVP no-wrap rule and the post-MVP deferral are normatively pinned by [Blockchain PRD](./moonblokz-blockchain-prd.md) FR53 (and the Project Scoping § Post-MVP Extensions section that lists sequence wrap-around as a deferred feature). The original Part III–V articles only note that "sequence numbering can restart if needed after very long time horizons" without specifying the mechanism.

### Long-disconnection permanent fork

Resynchronization works only while disconnected nodes still share a common block with the active chain.

If the active-chain window moves entirely beyond the last shared block, the disconnected node cannot rejoin and a permanent fork results.

Long-disconnect detection and permanent-fork entry are **not two separate states**; they are the same event viewed from two angles. In Ready phase, any inbound block with `S_new ≥ S_head + W` triggers it ([Blockchain PRD](./moonblokz-blockchain-prd.md) FR60). The node:

- discards that block as Out-of-Snake-Chain-Window (it is not stored),
- continues its ordinary operation against its local active chain — including own block creation, mempool handling, and creator-role behavior,
- and emits a diagnostic `long-disconnect-detected` log record (suppressed in Collecting phase).

Because the local node keeps operating and producing blocks against its own active chain while the rest of the network does the same against theirs, the two chains evolve independently from that moment onward. The detection rule describes the observable trigger; the permanent fork describes the structural outcome. No further automatic reconciliation is possible from chain state alone, and the current model does not define a recovery path beyond external operator action; the post-MVP concept is tracked as [OG-006](./moonblokz-open-gaps-register.md).

### Verification-horizon tradeoff under the tail drop

If a branch remains only partially covered by still-retained history, the node may be able to classify it as stored or connected without being able to fully verify every rule immediately.

That means MoonBlokz may face a tradeoff between:

- retaining more history so later active-chain switches can be validated cheaply,
- or retaining less history and accepting that some active-chain switches may require broader recomputation or full revalidation.

This tradeoff is algorithmically important because it affects how aggressively the implementation can drop history while still keeping future branch changes manageable.

The MoonBlokz blockchain module pins this tradeoff with an explicit verification-horizon parameter `H` of additional retained prior active-chain blocks beyond the active-chain window of length `W`, with the constraints `1 ≤ H < W`, `H ≥ 3` and the FR48 clean-slot spacing `K` (`⌊H/2⌋` from `H = 6`, else `H`) dividing `W` (DEC-265, DEC-502, DEC-506) and a default of 50. `H` is chain configuration, identical on every node, because it also bounds which chain switches a node accepts: only branches diverging within `H` blocks of the node's own head, always validated in place, so no switch needs a full recomputation. A larger `H` admits deeper chain switches at the cost of storage. Source: the parameter and its bounds are normatively defined by [Blockchain PRD](./moonblokz-blockchain-prd.md) FR58 and the [Configuration Module Specification](./moonblokz-configuration-specification.md) §4.1 (DEC-159, DEC-160); the original Part III–V articles describe the tradeoff but do not pin a default.

### Deferred formal details

Parts III, IV, and V left several details for later work. They are now specified elsewhere:

- communication protocol — the radio message model ([Radio Algorithm](./moonblokz-radio-algorythm.md) Section C) and the whole-block boundary (FR61),
- approval messaging and approval evidence content — FR26 / FR27 and Section 9 above, including the approval-evidence-payload byte encoding (DEC-195),
- multi-signature efficiency — Schnorr vs. BLS per-supporter cost ([architecture](./moonblokz-blockchain-architecture.md) §6.5) and the backend's `MAX_AGGREGATED_SIGNATURES`, above which `required_support` is refused at acceptance ([Configuration Module Specification](./moonblokz-configuration-specification.md) §6 check 3),
- chain-configuration schema — the parameter registry (Configuration Module Specification §4),
- mutable future configuration — none: configuration is locked for the lifetime of the chain (FR8; Configuration Module Specification §1),
- subgroup selection and active-node window — [ADR-015](./blockchain-adrs/ADR-015-approval-subgroup-selection.md) ([Blockchain PRD](./moonblokz-blockchain-prd.md)).

## Business Analyst View: Why This Algorithm Exists

From a business and product perspective, the combined algorithm tries to balance:

- low-resource operability,
- predictable progress,
- protection against double spending,
- bounded device storage,
- radio-compatible payload sizes,
- economic reward for useful participation,
- and survivability under imperfect communication.

The Part V data structures matter because the blockchain is only useful if its rules can still fit the physical and economic constraints of the target platform.

## Architect View: Structural Interpretation

Architecturally, Parts III, IV, and V imply that the full algorithm has at least these layers:

1. **observation layer** — receiving blocks and messages,
2. **reconstruction layer** — building the block-tree and recovering missing ancestors,
3. **selection layer** — choosing a preferred creator by accumulated vote,
4. **recovery layer** — approval-based fallback when normal selection fails,
5. **retention layer** — preserving balances, configuration, and live UTXOs as the tail advances,
6. **valuation layer** — assigning branch value so later reconciliation remains deterministic,
7. **structure layer** — keeping every logical unit compact, serializable, and fragmentation-tolerant.

## Related Documents

- [`moonblokz-blockchain-algorithm-summary.md`](./moonblokz-blockchain-algorithm-summary.md) — compact, implementation-free restatement of this model with math notation, for adversarial analysis (non-authoritative).
- [`moonblokz-blockchain-operating-model.md`](./moonblokz-blockchain-operating-model.md) — the current runtime logic at a glance (phases × events, block statuses, build state), consolidated from the PRD.
- [MoonBlokz Configuration Module Specification](./moonblokz-configuration-specification.md) — authoritative for the parameter registry whose identifiers and defaults §8 references, and for the resolution model and virtual machine behind the values the algorithms consume.
- [`moonblokz-blockchain-concept.md`](./moonblokz-blockchain-concept.md) — the conceptual role and design philosophy of the blockchain subsystem.
- [`moonblokz-blockchain-implementation.md`](./moonblokz-blockchain-implementation.md) — code-level crate structure, APIs, and engineering cautions.
