# MoonBlokz Blockchain Architecture Decision Document

## Authoritative Source Notice

This document is the **authoritative source** for the architecture of the `moonblokz-blockchain` crate and its sibling sub-crates (`moonblokz-mempool`, `moonblokz-vote`, `moonblokz-node-runtime`, and the future `moonblokz-configuration`).

When other knowledge-base files (concept, algorithm, implementation, ADR) describe data structures, module boundaries, public API surfaces, RAM/stack budgets, the const-generic catalog, or the crate-split layout, the canonical wording lives in this file. If any other knowledge-base text appears to diverge from the content here, the divergence must be flagged explicitly per the rule in [`AGENTS.md`](./AGENTS.md), and resolution must be left to the Project Lead.

The behavioral requirements (FR1–FR72) remain anchored in [`moonblokz-blockchain-prd.md`](./moonblokz-blockchain-prd.md); this architecture document specifies how those requirements are realized in code shape.

## Provenance

- Originating workflow: BMAD `bmad-create-architecture`, eight steps completed (Steps 1–8) between 2026-05-19 and 2026-06-17.
- Source artifact: `_bmad-output/planning-artifacts/architecture.md`.
- Imported into the `moonblokz-info` knowledge base on 2026-06-17.
- Frontmatter from the originating workflow output was stripped during import; the body below is otherwise byte-identical to the source artifact at import time.
- **2026-10-10 single source:** `_bmad-output/planning-artifacts/architecture.md` is now a symbolic link to this file, so BMAD workflows read and edit it directly and no separate copy is kept. The two copies had drifted in both directions; they were merged by keeping this file's English wording, `MAX_NODES` roster note, mempool `own_node_id`, 72 B `ChainHeadEntry`, RAM budget and decision row 24, and taking from the BMAD copy the Story 5.10 init model (single `init`, `initialize_from_storage(&mut self, now) -> InitOutcome`), `NextCall` without `Immediate`, the `connected`-only `flags` note, and the as-built FR59 restart stack row — each checked against `moonblokz-blockchain/src`.

## Related Knowledge-Base Documents

- [`moonblokz-blockchain-prd.md`](./moonblokz-blockchain-prd.md) — authoritative FR1–FR72 functional requirements and NFR1–NFR26 Non-Functional Requirements that this architecture realizes.
- [`moonblokz-blockchain-concept.md`](./moonblokz-blockchain-concept.md) — operating-model background and conceptual framing.
- [`moonblokz-blockchain-algorythm.md`](./moonblokz-blockchain-algorythm.md) — formal algorithm description that this architecture implements.
- [`moonblokz-blockchain-implementation.md`](./moonblokz-blockchain-implementation.md) — supplementary engineering cautions, source-article bridging notes, and items deferred to later design work. This document defers to `moonblokz-blockchain-architecture.md` for all data-structure, module-boundary, public API, and RAM/stack-budget specifics.
- [`blockchain-adrs/ADR-INDEX.md`](./blockchain-adrs/ADR-INDEX.md) — architecture decisions consumed by this architecture document.

---

## Architecture Decision Document — `moonblokz-blockchain` and Related Crates

_Workflow: BMAD `bmad-create-architecture`. Steps 1-8 complete (2026-05-19 → 2026-06-17); the step-by-step working artifacts are listed in Appendix A._

## Workflow Inputs Summary

**Project:** moonblokz — `moonblokz-blockchain` Rust crate as the authoritative blockchain interpretation boundary under constrained embedded and radio-network conditions.

**Source PRD frontmatter:** `projectType: developer_tool`, `domain: fintech`, `complexity: high`, `projectContext: greenfield`.

**Authoritative knowledge base:** `moonblokz-info/` (per WORKING-ARTIFACTS-MAP, this is the integrated KB; `_bmad-output/adr-drafts/separate/` are older drafts and are superseded). The KB contains 16 accepted ADRs covering 6 subsystems: blockchain, crypto, radio, storage, simulator, telemetry.

**Anchoring constraints carried in from inputs:**
- Constrained embedded environment (microcontroller-class, RP2040-grade), bounded memory and storage
- Best-effort, low-bandwidth radio network with delayed/partial/conflicting block delivery
- No global time assumptions
- Snake-chain bounded retention; chain switches are rare but mandatory
- Single-threaded, synchronous, deterministic core (ADR-006)
- Same crate semantics for runtime AND simulator embedding (host + embedded)
- Compile-time backend selection across crypto / storage / radio backends
- Out-of-band telemetry (logs, commands, OTA) must NOT distort the LoRa mesh
- Bounded aggregation: `MAX_AGGREGATED_SIGNATURES = 50` (Schnorr default); affects approval subgroup sizing per ADR-015

**Subsystem boundary picture (from KB):**
- `moonblokz-blockchain` (this crate) — semantic event state machine, owns chain truth
- `moonblokz-crypto-lib` — replaceable signature backends (Schnorr default, BLS alt)
- `moonblokz-radio-lib` — bounded best-effort LoRa propagation with stateful relay
- `moonblokz-storage` + `moonblokz-chain-types` — narrow indexed persistence contract
- `moonblokz-radio-simulator` — multi-mode desktop tool reusing the real radio + blockchain libs
- Telemetry stack (Probe, HUB, Collector, CLI, Update Server) — out-of-band ops surface

---

## 1. Framework & Hard Constraints (Steps 1-4)

### 1.1 User-declared hard constraints

The architecture work was reframed from the BMAD default deliverables (generic technology choices, scalable patterns, service diagrams) to a focused set of 4 deliverables driven by the constrained-embedded reality:

- **`no_std` Rust without `alloc`** — every collection must be fixed-capacity (heapless / arrays / const-generic). No `Box`, `Vec`, `String`, `BTreeMap`.
- **Already-given dependencies** that the crate must consume, not reinvent: `moonblokz-crypto-lib`, `moonblokz-storage`, `moonblokz-chain-types`, `moonblokz-radio-lib`. All `no_std`, already shipping.
- **Target: RP2040-LoRa.** When sized properly, the binding constraint is **RAM**, not flash or CPU (264 KB SRAM, shared with crypto buffers, radio queues, storage page buffer, Embassy task stacks).
- **Fully synchronous core** — the public API exposes only synchronous methods callable from radio task / local API / timer handler. The radio crate owns the async runtime; the blockchain crate is pure functions.

### 1.2 Architecture deliverables (4 items)

1. **Public API definition** (sync, narrow) — see §2.
2. **In-memory data structure budget** — sized for ~600 durable blocks (RP2040 figure: 2 MB flash − code − control plane ÷ 4 KB page × 2 slots/page) and up to ~1000 nodes — see §3 + §4.
3. **Internal module structure** — see §5.
4. **Vote management and mempool extracted into separate library crates** alongside `moonblokz-blockchain` — see §2.

### 1.3 The single-outcome scheduling-pull API pattern

Every state-changing call returns **at most ONE outcome** (one semantic effect: one outbound, one classification, one phase transition) and a `NextCall` deadline (`At(absolute_monotonic_ms)` / `Idle`) telling the node runtime when to call back.

If the blockchain has more work pending (e.g., a queued parent-recovery request after relaying a block), it returns `NextCall::At(now)` (the caller-supplied monotonic time — any now-or-past instant fires immediately) and emits the second outcome on the next call. Read-only queries do **not** change scheduling and do **not** carry a `NextCall`.

**Why:**
1. Radio outgoing queue overflow prevention — many FRs specify required delays between protocol actions; one-outcome-per-call lets the blockchain self-regulate its outbound rate naturally.
2. Simpler API surface — no `BoundedOutboundList`, no batch-drain helpers, no list-of-effects enum variants.
3. Node-runtime simplicity — the node runtime's `embassy::select` loop only needs one `Timer::at(next_due)` arm.

### 1.4 Node runtime = `moonblokz-node-runtime`

The radio↔blockchain integration lives in a **separate, hardware-independent node-runtime crate** (`moonblokz-node-runtime`), not inside the blockchain. It provides the embassy tasks (on `embassy-sync` / `embassy-time` / `embassy-futures` only), generic over the radio device, the storage backend and the crypto scheme, so the RP2040 firmware and the radio simulator run the same node runtime. The board binary (`moonblokz-node-rp2040`) owns the executor, the core assignment, the peripherals, the stacks and the capacity profile, and spawns the runtime's tasks (DEC-288). The runtime exposes one generic `async fn run`, which holds the `Blockchain` slot in the calling task's future; the board loads the key and constructs the crypto instance (DEC-290). The node runtime handles:
- Translating `RadioMessage` enum variants (from `moonblokz-radio-lib`) into blockchain semantic calls (`receive_block`, `receive_transaction`, `receive_support`).
- Translating outcome variants back into radio outgoing messages via `MessageProcessingResult` (radio crate's existing enum, FR66).
- Scheduling: a single `embassy::select` loop with one `Timer::at(NextCall)` arm.
- Two-core split (placed by the board binary, DEC-289): Core 0 hosts the blockchain task **including the `moonblokz-blockchain` crate, the `moonblokz-mempool` sub-crate, the `moonblokz-vote` sub-crate, and the `moonblokz-configuration` sub-crate**, and owns the storage; Core 1 hosts the real-time radio and the local-UI (USB console) tasks. On the RP2040 only Core 0 may erase or program flash (`embassy-rp` 0.8 `flash.rs` `in_ram` returns `InvalidCore` elsewhere and pauses Core 1 during the operation), and the blockchain is the only flash writer; the isolation of multi-second verification from the radio holds by core, as before (until Story 12.1 the split was the mirror image). Embassy channels bridge cores.
- Liveness on the board (DEC-322, DEC-431, DEC-432, built in Story 12.4): Core 0's `SysTick` exception feeds the watchdog (8 s) every 100 ms while Core 1's heartbeat is fresh and Core 0's executor has not stalled for 12 h in Ready or 100 h outside it, because one blockchain call runs for minutes (a join's pass for days; a DEC-205 re-entry's pass that outlasts the Ready bound costs one restart, accepted); a `HardFault` resets the chip like a panic. The runtime calls the board's `after_call(ready)` after every blockchain call. A boot-loop counter in watchdog scratch 2 counts the resets since the last settled boot — 10 s after the first `after_call` (once `initialize_from_storage`'s outcome is logged) or the provisioning wait — and after 3 the boot stays in safe mode (no blockchain; console and watchdog running) until `/RS`, a reflash or a power cycle.

### 1.5 Local clock assumption

Across the mesh, no shared epoch is assumed, but local clocks tick at **approximately the same rate**. All FR-defined timing (block-creation intervals, grace-period windows, parent-recovery retries) operates on local monotonic `u64` ms. This assumption is required for all timing-driven protocols to converge.

---

## 2. Crate-split architecture (Step 5)

### 2.1 Final crate structure

```mermaid
graph TB
    subgraph ChainLib["moonblokz-blockchain (this crate)"]
        BC["Blockchain&lt;C, S, X, const generics...&gt;"]
    end
    subgraph Mempool["moonblokz-mempool (new sub-crate)"]
        MP["Mempool&lt;COMPACT_BYTES, MAX_ENTRIES&gt;"]
    end
    subgraph Vote["moonblokz-vote (new sub-crate)"]
        VE["VoteEngine&lt;MAX_NODES&gt;"]
    end
    subgraph Runtime["moonblokz-node-runtime (new node-runtime crate)"]
        BR["select! { radio_msg | timer | local_api }"]
    end
    subgraph Types["moonblokz-chain-types (extended)"]
        T1["Block (Owned)"]
        T2["BlockView&lt;'_&gt; (borrow)"]
        T3["BlockBuilder (mut)"]
        T4["Transaction / TransactionView / TransactionBuilder"]
    end
    subgraph Existing["Existing dependencies"]
        Crypto["moonblokz-crypto-lib (PK 32 / 96 / 48 B: Schnorr / BLS min-sig / min-pk)"]
        Storage["moonblokz-storage (flash page management)"]
        Radio["moonblokz-radio-lib (LoRa mesh, M.P.R. enum)"]
        Config["moonblokz-configuration (registry, resolution, FR8 state)"]
        Vm["moonblokz-vm (bytecode engine)"]
    end

    BC --> MP
    BC --> VE
    BC --> Types
    BC -.trait.-> Crypto
    BC -.trait.-> Storage
    BC -.trait.-> Config
    Config --> Vm
    BR --> BC
    BR --> Radio
    BR --> Types
```

**New crates introduced by this architecture:**
1. `moonblokz-mempool` — extracted from blockchain per FR30 (mempool is separate module)
2. `moonblokz-vote` — extracted as its own concern (vote engine is separate from the radio-side scoring module per PRD FR55)
3. `moonblokz-node-runtime` — hardware-independent node runtime: the embassy tasks and the radio↔blockchain glue; the board binary `moonblokz-node-rp2040` owns the executor, the cores and the peripherals (DEC-288)
4. `moonblokz-configuration` — holds chain-config state, the shared parameter registry, the code-baked defaults, and content acceptance per FR7 / FR8 / FR17 / FR56 (FR49's replay is the blockchain's, DEC-512)
5. `moonblokz-vm` — the bytecode execution engine the configuration crate drives for computed parameters (FR56 mini-VM); a self-contained crate that depends on no MoonBlokz crate and interprets none of the identifiers it passes, so the post-MVP smart-contract runtime can build on it

Both are specified in [Configuration Module Specification](./moonblokz-configuration-specification.md) and are `no_std`, no-alloc, and free of `embassy` / `alloc` — the dependency-graph gate that keeps `moonblokz-blockchain` host-testable without an async runtime applies transitively to both.

**Extensions to existing crates:**
- `moonblokz-chain-types` — adds the three-type model (Owned / View / Builder) per FR61 and the Step 5 refactor
- `moonblokz-radio-lib` — getter API additions to expose radio-derived score input cleanly to vote crate (per the `scoring_module` boundary in PRD FR55)

### 2.2 Three-type model (Owned + View + Builder)

For every on-chain wire-format payload (Block, Transaction, … ) `moonblokz-chain-types` exposes:

| Type | Purpose | Lifetime | Size |
|---|---|---|---|
| `Block` (Owned) | Returned by storage reads; passes through hot paths by value (NRVO-friendly) | `'static` | ~2 KB on stack |
| `BlockView<'_>` | Borrow into existing bytes (radio buffer / a caller's read buffer / storage page) | bound to source | ~16 B (pointer + len) |
| `BlockBuilder` | Mutation surface for block construction (FR45 creator) | scope of construction | ~2 KB internal buffer |

Outcomes stay small and carry no owned block: a created or pacing-released block is referenced by `StoredBlock { idx, hash }` and the node runtime reads it into its own buffer through `stored_block`, which returns a `BlockView<'_>` into that buffer (DEC-447, DEC-457); no blockchain-owned emit buffer exists.

Support messages are off-chain and have no chain-types type: the inbound `SupportView<'a>` and the outbound `SupportMessage` are the blockchain's own, in `approval.rs` (DEC-229, DEC-215; §3.1, §3.2).

### 2.3 Node seed and sub-seed derivation (FR63)

```mermaid
graph TB
    Key["Private key, loaded at boot (FR68)"]
    Rosc["RoscRng: 32 bytes per boot"]
    Harness["Test, simulator or harness: any known seed"]
    Seed["node_seed: [u8; 32]<br/>Blockchain::init parameter, never stored, never logged"]
    Mempool["mempool<br/>FR33 eviction stream (Mempool)"]
    Dedupe["support-dedupe<br/>FR26 relay-dedupe salt (first 8 bytes)"]
    Redis["redissemination<br/>FR13 choice stream (Blockchain)"]
    Exchange["exchange<br/>FR43 responder stream (Story 10.4)"]
    ExchangeLimit["exchange-limit<br/>FR43 request-key salt (first 8 bytes)"]
    Replenish["replenishment<br/>FR46 request jitter (Blockchain)"]

    Key -->|"node_seed(): SHA-256(node-seed/v1 ‖ key ‖ entropy)"| Seed
    Rosc --> Seed
    Harness --> Seed
    Seed -->|"derive_subseed(label)"| Mempool
    Seed -->|"derive_subseed(label)"| Dedupe
    Seed -->|"derive_subseed(label)"| Redis
    Seed -->|"derive_subseed(label)"| Exchange
    Seed -->|"derive_subseed(label)"| ExchangeLimit
    Seed -->|"derive_subseed(label)"| Replenish
```

The blockchain takes one 32-byte construction seed, `node_seed`, as a parameter of `Blockchain::init` and stores no root (DEC-377). Every randomized consumer owns its own stream (DEC-310's principle), seeded from `derive_subseed(&node_seed, label) = SHA-256("MoonBlokz/subseed/v1" ‖ node_seed ‖ label)` through the linked `calculate_hash`. The derivation is one-way and domain-separated: Xoshiro's state is recoverable in principle from enough observed draws, and eviction and FR13 choices are observable, so a recovered stream must reveal neither the seed nor a sibling — the secret FR26 salt included. A Xoshiro256PlusPlus stream is seeded `from_seed` with the full 256-bit sub-seed. No stream is reseeded at a DEC-205 re-entry.

| Label | Consumer | Holder |
|---|---|---|
| `mempool` | FR33 random eviction (DEC-090) | `Mempool` (`init` takes the `[u8; 32]` sub-seed) |
| `support-dedupe` | FR26 relay-dedupe salt, the sub-seed's first 8 bytes (DEC-230) | `SupportDedupe` |
| `redissemination` | FR13 re-dissemination choice (DEC-310, DEC-376) | `Blockchain`, a 32 B Xoshiro256PlusPlus |
| `exchange` | FR43 replenishment responder: the choice of the transaction to send (DEC-603) | `Blockchain`, a 32 B Xoshiro256PlusPlus |
| `exchange-limit` | FR43 replenishment responder: the salt of the keys of answered requests, the sub-seed's first 8 bytes (DEC-618) | `RecentAnswers` |
| `replenishment` | FR46 replenishment request: the uniform `[0, ID 22]` delay of the first request after each drop below the threshold (DEC-461) | `Blockchain`, an 8 B `SplitMix64` |

A new randomized consumer adds a label here. **Never seeded**, because consensus or reproducibility depends on them: the ADR-015 approval subgroup (chain-derived, DEC-192), FR38 creator order, FR50 replay order (DEC-201 dropped its `replay` sub-seed), FR45 assembly order, FR19 parent-recovery selection, and signing (BIP-340 with zero auxiliary randomness, DEC-235; BLS is deterministic).

**Production seed (DEC-377, amending DEC-296).** `node_seed = SHA-256("MoonBlokz/node-seed/v1" ‖ private_key ‖ entropy)`, computed by the hardware-free `moonblokz_node_runtime::node_seed(private_key, entropy) -> [u8; 32]`. The seed is the board's to supply, through the runtime; the blockchain only takes the 32 bytes and derives the sub-seeds, so which entropy is good stays a hardware question: a board with a cryptographic TRNG may pass its output through `node_seed` or directly. The RP2040 firmware passes 32 bytes of `RoscRng` where it loads the key, before `Crypto::new` takes it, and keeps no copy of the key (FR68). The key gives secrecy and per-node difference even if the ring oscillator is weak; the entropy gives per-boot freshness, so a stream recovered in one boot, and the dedupe salt, expire at the next. A node need not repeat its seed across restarts: replay (FR63, NFR25, NFR26) lives in test, simulator and harness environments, which pass a known seed. **The seed is never logged**: FR64's initialization record carries a fingerprint, the leading bytes of `SHA-256("MoonBlokz/seed-fingerprint/v1" ‖ node_seed)`, and a replay takes the seed from the harness. The radio library seeds its own streams from a separate `u64` today; DEC-377 recommends deriving it from the same `node_seed` (label `radio`, one stream per radio component) in the Epic 12 radio story.

**Algorithm choice (2026-06-27 revision).** The original Step 4 framing named WyRand u64 as the root PRNG; Story 1.3 substituted Xoshiro256PlusPlus (Blackman & Vigna, 2018, via the `rand_xoshiro` crate) for significantly higher statistical quality (PractRand >2 TB vs. ~32 GB) at negligible cost on the RP2040 (no new transitive dependencies beyond `rand_xoshiro` and `rand_core`, both `no_std` with `default-features = false`). Since DEC-377 it is the per-consumer stream generator only: there is no root PRNG, and a sub-seed is a 32-byte SHA-256 output instead of the earlier linear `seed XOR FNV(label)` `u64`.

**Vote sub-seed removal (2026-07-04 revision).** The hierarchy originally derived a third sub-seed, `derive_subseed('vote')`, reserved for FR38 creator ordering (§2.3). Story 3.3 shipped FR38 fully deterministic (descending accumulated vote, ascending node-id tie-break), ADR-015's approval-subgroup seed is chain-derived (`SHA-256("MBSEED" ‖ proposed_sequence ‖ circulating_currency(p − 1) ‖ proposer_node_id)`, DEC-192) inside the blockchain crate, and Epics 8–9 introduce no non-deterministic path — no planned story consumes vote-side randomness. The vote sub-seed, `VoteEngine::new`'s `sub_seed` parameter, and the engine's stored PRNG were removed; `moonblokz-vote` no longer depends on `rand_xoshiro`.

### 2.4 Sequence diagrams (illustrative)

The full Step 5 HTML contains 4 sequence diagrams for FR14 (transaction intake), FR45 (block creation), FR23 (chain-switch), FR43 (mempool replenishment). All four are preserved at `step5-architecture.html` §2.

---

## 3. Public API (Step 5)

### 3.1 `Blockchain<C, S, X, ...>` struct + 22 public methods

```rust
pub struct Blockchain<
    C: CryptoTrait,
    S: StorageTrait,
    X: ChainConfigTrait,
    const MAX_NODES: usize,                  // 1000
    const SNAKE_CHAIN_LENGTH_MAX: u32,       // 504 — capacity; the active W is chain-config
    const MAX_BLOCKS: usize,                 // 654 (DEC-560)
    const MAX_BRANCH_COUNT: usize,           // 40
    const AVAILABLE_UTXO_BYTES: usize,       // 4 (DEC-318; replaces the unread MAX_BLOCK_UTXO_OUTPUT = 256 in Story 7.1)
    const MEMPOOL_COMPACT_BYTES: usize,      // 20160 — the owned Mempool field's capacity (DEC-351, Story 7.3)
    const MEMPOOL_MAX_ENTRIES: usize,        // 128
    // ... PUBLIC_KEY_SIZE, SIGNATURE_SIZE derived from crypto feature
> { /* see §4 for fields */ }

impl<...> Blockchain<...> {
    // === Lifecycle / init — see §3.6 ===

    /// Single in-place constructor for **every** node (genesis, join, and
    /// restart alike). Writes a fresh `Blockchain` into the caller-provided
    /// `slot`, hands back a `&mut` to it, and starts in `Collecting`. The
    /// by-value-return form was removed for the embedded stack budget;
    /// construction always goes through this in-place write. The function is
    /// **safe**: `&mut MaybeUninit<Self>` guarantees a valid, exclusive
    /// destination, and the `&mut Self` is only returned once every field has
    /// been written — the raw-pointer field writes stay inside the
    /// constructor, so callers (the node task, the simulator, tests) contain
    /// no `unsafe`. `node_zero_public_key` is the out-of-band firmware trust
    /// anchor (decision rows 1 / 20); for node #0 it is node #0's own key.
    pub fn init(
        slot: &mut MaybeUninit<Self>,
        crypto: C, storage: S, chain_config: X,
        local_node_id: u32,
        node_zero_public_key: [u8; PUBLIC_KEY_SIZE],
        node_seed: [u8; 32],                   // never stored; every sub-seed derives from it (§2.3, DEC-377)
    ) -> &mut Self;

    /// FR54 — node-#0 genesis bootstrap, run as a plain `&mut self` method on an
    /// already-`init`ed instance (not a constructor). Builds BOTH genesis
    /// blocks in a single call — Block #0 (own registration + initial
    /// self-transfer for `initial_total_network_currency`) and Block #1
    /// (chain-config carrying `initial_chain_config_bytes`, `previous_hash`
    /// chained to Block #0) — persists both, and returns both so the caller
    /// broadcasts them over the radio, lowest-sequence first. Refused with
    /// `GenesisRejectReason::StorageNotEmpty` on a non-empty (already
    /// bootstrapped) chain, or `LocalNodeIdNotZero` off node #0.
    ///
    /// Genesis is a one-per-chain bootstrap with no immediately-scheduled
    /// follow-up work, so — unlike the recurring methods — it carries **no
    /// `NextCall`** (a plain `Result`, not a `CallResult`) and takes **no `now`**.
    /// It sits deliberately outside the single-outcome scheduling-pull
    /// contract; normal scheduling resumes with the caller's regular `on_tick`.
    pub fn process_genesis(
        &mut self,
        initial_total_network_currency: u64,
        initial_chain_config_bytes: &[u8],
    ) -> Result<GenesisBlocks, GenesisRejectReason>;

    // RECONCILED (Story 5.10, 2026-09-21). The single-constructor model won:
    // every node is built by `init`, and the boot mode is a role-specific
    // follow-up on the constructed instance — genesis `process_genesis`, and
    // join/restart the one `initialize_from_storage` below (empty storage is the
    // join path, a populated store the FR59 restart). No `initialize_join`
    // constructor and no `InitJoinOutcome` / `InitRestartOutcome` were ever
    // added; the single `InitOutcome` carries all of it.

    /// FR59 — Restart from durable storage after a power cycle.
    ///
    /// **Corrected by Story 5.10 (2026-09-21).** This previously read "resumes
    /// the previously persisted lifecycle phase (Processing → Ready)", which
    /// contradicts PRD FR59 twice over: no lifecycle marker is persisted, and
    /// the module enters the Collecting phase unconditionally. It also said the
    /// node reads `node_zero_pk` from storage — decision row 1 below rules the
    /// trust anchor a construction parameter in every init path precisely so a
    /// corrupted store cannot supply a false one.
    ///
    /// As shipped it is a `&mut self` follow-up on the single `init`
    /// constructor, not a constructor of its own (see §3.6): it reads the
    /// control plane once, restores the FR8/FR54 durable lock from it, rebuilds
    /// the block-tree / linkage / `chain_heads` from the retained slots, and
    /// then drives the *same* FR2/FR3/FR6 acquisition spine a fresh join drives.
    pub fn initialize_from_storage(&mut self, now: u64) -> CallResult<InitOutcome>;

    // === Intake (state-changing) (5) ===
    pub fn receive_block(&mut self, block: BlockView<'_>, now: u64)
        -> CallResult<ReceiveBlockOutcome>;
    pub fn receive_transaction(&mut self, tx: TransactionView<'_>, now: u64)
        -> CallResult<ReceiveTransactionOutcome>;
    pub fn receive_support(&mut self, s: SupportView<'_>, now: u64)
        -> CallResult<ReceiveSupportOutcome>;
    pub fn submit_local_transaction(&mut self, tx: TransactionView<'_>, now: u64)
        -> CallResult<LocalTransactionOutcome>;   // FR55: Created / Held(Waiting | NotChecked) / Rejected(NotReady | AlreadyConfirmed | DuplicateInMempool | OutputUnavailable | Invalid | MempoolFull) (DEC-604); one root with receive_transaction, NotReady also when the node left Ready during the call (DEC-619); built in Story 10.5
    pub fn receive_replenishment_request(&mut self, requester: u32, snapshot_hash_crc32s: &[u32], now: u64)
        -> CallResult<ReplenishmentRequestOutcome>; // FR43: NotReady / Nothing / SendTransaction(hash), the bytes via mempool_transaction (DEC-602); built in Story 10.4 (`api/exchange.rs`)

    // === Tick (1) ===
    pub fn on_tick(&mut self, now: u64) -> CallResult<TickOutcome>;
    // The block SendCreatedBlock / RelayReleasedBlock names (DEC-447, DEC-457): None when the slot no longer holds that hash.
    // It notes a corrupt slot like the queries, so it is an event of an FR63 replay (DEC-656)
    pub fn stored_block<'b>(&self, stored: &StoredBlock, buf: &'b mut [u8; MAX_BLOCK_SIZE]) -> Option<BlockView<'b>>;
    // SendMempoolReplenishmentRequest's content (FR46, DEC-461): the hash_crc32 values of the includable set at the next
    // sequence in FR45 order, at most min(out.len(), REPLENISHMENT_SNAPSHOT_MAX); the count written; empty outside Ready
    pub fn replenishment_snapshot(&self, out: &mut [u32]) -> usize;

    // === Read-only (13) — no NextCall ===
    // Each query returns a `Result` so the FR1 / FR42 not-ready case stays distinct
    // from the domain answer (e.g. FR42 not-available); the error enums carry `NotReady`,
    // and FR40–FR42's `Unreadable` for a slot that cannot be read (DEC-597). FR40's body: Story 10.1; FR41's: Story 10.2; FR42's: Story 10.3.
    // FR42 serves the window and the horizon (DEC-611); `NotAvailable` covers unknown, side-branch and no longer held.
    pub fn query_block_by_hash<'b>(&self, hash: &[u8; 32], buf: &'b mut [u8; MAX_BLOCK_SIZE]) -> Result<BlockView<'b>, BlockQueryError>; // FR42, the caller's buffer (DEC-601)
    pub fn query_block_by_sequence<'b>(&self, seq: u32, buf: &'b mut [u8; MAX_BLOCK_SIZE]) -> Result<BlockView<'b>, BlockQueryError>;   // FR42
    pub fn query_transaction_state(&self, tx: &TransactionView<'_>) -> Result<TransactionState, TxStateQueryError>; // FR40, the whole transaction (DEC-596): Unknown, InMempool or Confirmed { depth, is_disputed, is_final }
    pub fn query_balance(&self, node_id: u32) -> Result<NodeBalance, BalanceQueryError>;             // FR41: { balance: u64, accumulated_vote: u32 }; UnknownNode (DEC-599)
    pub fn query_address_utxos(&self, address: &[u8; PUBLIC_KEY_SIZE], entry: impl FnMut(AddressUtxo)) -> Result<(), UtxoQueryError>; // FR41: one call of `entry` per output { block_sequence, output_index, amount }, from the head block down (DEC-600)
    pub fn mempool_transaction(&self, hash: &[u8; 32]) -> Option<TransactionView<'_>>; // the bytes of the FR13 addendum and of the FR43 answer, read by the node runtime in the same task; not Ready-gated, the pool is empty outside Ready (DEC-378, Story 7.5)
    // `is_block_known`, `is_transaction_known`, `snake_chain_tail_sequence`: not built; Story 12.6 builds the ones its radio mapping needs and removes the rest
    pub fn is_block_known(&self, hash: &[u8; 32]) -> bool;
    pub fn is_transaction_known(&self, hash: &[u8; 32]) -> bool;
    pub fn current_phase(&self) -> LifecyclePhase;
    pub fn current_active_head(&self) -> Option<u32>;
    pub fn snake_chain_tail_sequence(&self) -> Option<u32>;
    // ... + 2 introspection getters (feature-gated, see §3.5)
}
```

`receive_support` takes the radio `Support` message's hop-invariant body, bytes `[5..len)`: `deviation_sequence u32 ‖ supporter_node_id u32 ‖ proposer_node_id u32 ‖ deviation_block_hash [32] ‖ support_signature`, little-endian, 108 / 92 / 140 B with Schnorr / `bls-min-sig` / `bls-min-pk` (DEC-251). The node runtime builds the `SupportView` with `SupportView::from_bytes`, the FR26 (i) length check, and drops a `None` without relay; the type byte and the relay sender are not part of the body (DEC-229, Story 6.5).

### 3.2 Outcome enums (single-outcome pattern)

Every state-changing method returns `CallResult<OutcomeEnum>` where `CallResult<T> = (T, NextCall)`. Each outcome enum has at most ONE variant active per call:

```rust
pub enum NextCall {
    At(u64),              // absolute monotonic ms; At(now) (or any past instant) = call back ASAP
    Idle,                 // nothing scheduled
}

pub enum ReceiveBlockOutcome {
    DuplicateKnown,                                                   // FR11
    Rejected(RejectReason),                                           // FR10 Invalid-evidence / Out-of-window — names the outcome, never a cause (cause → FR64 log)
    AcceptedSilently,                                                 // FR16 storage-only
    AcceptedAndSendSupport(SupportMessage),                           // FR12 deviance support (Story 6.4) — owned, no lifetime (DEC-215)
    AcceptedAndSendReDisseminatedTx([u8; 32]),                        // FR13 addendum (Story 7.5): the chosen entry's hash, bytes via mempool_transaction (DEC-316, DEC-378)
    Deferred { remaining_wait_time_ms: u64 },                         // FR9 pacing (Story 8.4): judged, stored, held; the tick releases it (DEC-455, DEC-456); the wait is information (DEC-036)
    // FR19 parent-recovery is NOT a ReceiveBlockOutcome (revised 2026-07-12,
    // Story 4.4): it is scheduler-driven, not a reaction to the just-received
    // block — it is emitted from on_tick as TickOutcome::SendParentRecoveryRequest,
    // gated by the FR46 global cooldown, and the receiving block only schedules
    // the tick (NextCall::At). Keeping it off receive_block also avoids the radio
    // immediately relaying + emitting a recovery request in the same receive step
    // (send-side contention). The support and re-dissemination variants (FR10
    // response components) ARE receive-driven and stay here; a created or
    // pacing-released block is a tick outcome (DEC-406, DEC-456); relay of an
    // accepted block itself is the radio layer's (FR61).
    // ... one per FR-defined effect, exactly one variant per call
}

pub enum ReceiveSupportOutcome {                                   // FR26 (Story 6.5, DEC-229) — no payload (FR10 minimal response)
    Accepted,                                                         // relay: the node runtime reports NewSupportAdded to the radio layer
    Rejected,                                                         // drop, no relay (also a SupportView::from_bytes None)
}

pub enum LocalTransactionOutcome {                                 // FR55 (Story 10.5, DEC-604, DEC-620)
    Created,                                                          // in the mempool, ordinary
    Held(HeldReason),                                                 // in the mempool, Deferred (FR14, FR15): Waiting / NotChecked
    Rejected(LocalRejectReason),                                      // not added by this call: NotReady (DEC-619) / AlreadyConfirmed / DuplicateInMempool / OutputUnavailable / Invalid / MempoolFull
}

// Similar for ReceiveTransactionOutcome, InitOutcome.
// TickOutcome (§3.6) carries the time-driven effects, one per call in this
// precedence (DEC-409, DEC-458): (1) RelayReleasedBlock(StoredBlock), the FR9
// pacing release; (2) SendCreatedBlock(StoredBlock), every created block kind
// (creation is never an intake outcome, DEC-406; a reference to the stored
// block, DEC-447, DEC-457); (3) a support (Story 8.5); (4)
// SendParentRecoveryRequest(ParentRecoveryRequest) (FR19, Story 4.4); (5)
// SendMempoolReplenishmentRequest (FR46, no payload, DEC-461). Every behaviour
// due but not taken returns NextCall::At(now).
// (Genesis Block #1 is no longer a tick effect — both genesis blocks are
// produced by `process_genesis`; see §3.6 and decision row 19.)
```

`SupportMessage` (Story 6.4, DEC-215) is an owned value with public fields — `supporter_node_id`, `proposer_node_id`, `deviation_sequence: u32`, `deviation_block_hash: [u8; HASH_SIZE]` and `support_signature: [u8; MULTI_SIGNATURE_SIZE]`, the backend's serialized multi-signature — 108 / 92 / 140 B with Schnorr / `bls-min-sig` / `bls-min-pk`, carried on the stack only by `receive_block`'s return; the node runtime frames it into the radio `Support` (113 / 97 / 145 B, DEC-251). It replaces a borrowed `SupportView<'a>`, which would have needed a 113 B static scratch buffer and a lifetime on every caller; `SupportView` names only the inbound borrowed view of `receive_support` (§3.1, Story 6.5). Support is decided once, at the end of `receive_block`, so the FR2 gates still see `AcceptedSilently`. Story 7.5 adds two steps around it: FR15's re-evaluation of the Deferred entries runs first, once per call in which FR32 step (3) ran, Ready only (DEC-371), and FR13 last, only while the outcome is still `AcceptedSilently` — when support is due, FR13 does not run in that call and nothing is held for a later one (DEC-378). The DEC-203 re-evaluation at a grace expiry emits its support from `on_tick`, through a `TickOutcome` variant that Story 8.5 adds inside Story 8.4's precedence rule (DEC-409).

### 3.3 Mempool sub-crate API

```rust
pub struct Mempool<
    const COMPACT_BYTES: usize,    // 20160
    const MAX_ENTRIES: usize,      // 128
> { /* compact_buffer + index + sub-seed PRNG */ }

impl<...> Mempool<...> {
    pub fn init(slot: &mut MaybeUninit<Self>, sub_seed: [u8; 32], own_node_id: u32) -> &mut Self; // in place only (DEC-351); the `mempool` sub-seed (DEC-377)
    pub fn try_add(&mut self, tx: TransactionView<'_>, transaction_fee: u64, is_deferred: bool, is_verified: bool, is_scan_pending: bool) -> AddResult; // is_scan_pending: DEC-373
    pub fn get_by_hash(&self, hash: &[u8; 32]) -> Option<TransactionView<'_>>;
    pub fn contains(&self, hash: &[u8; 32]) -> bool;
    pub fn verified_by_hash(&self, hash: &[u8; 32]) -> bool;           // FR9 verified-entry skip (DEC-364)
    pub fn remove_where(&mut self, pred: impl FnMut(&TransactionView<'_>) -> bool) -> u16; // FR32 (2), (3): blockchain predicates (DEC-362, DEC-363)
    pub fn defer_where(&mut self, pred: impl FnMut(&TransactionView<'_>) -> bool) -> u16;  // FR32 (2): spent UTXO input (DEC-366)
    pub fn clear(&mut self);                                           // DEC-205 re-entry (DEC-315)
    pub fn clear_verified(&mut self);                                  // each undo of the active head (DEC-364)
    pub fn deferred_from(&self, slot: usize) -> Option<(usize, TransactionView<'_>, bool)>; // FR15 cursor: the first Deferred entry at or after `slot`, with its scan-pending mark (DEC-371, DEC-373)
    pub fn settle_deferred(&mut self, slot: usize, promote: bool, verified: bool); // FR15: Promoted or Remains-Deferred, ORs the verified bit, clears scan-pending (DEC-374)
    pub fn choose_eligible(&self, prefer_own: bool, qualifies: impl FnMut(&TransactionView<'_>, u64, u32) -> bool, draw: impl FnOnce() -> u64) -> Option<TransactionView<'_>>; // uniform choice, `draw` only when one qualifies: own-first for FR13 (DEC-376), without preference for FR43 (DEC-603); the closure gets the stored fee and `hash_crc32`
    pub fn lowest_fee_per_byte_where(&self, pred: impl FnMut(u32) -> bool) -> Option<(u64, usize)>; // fee and length of the cheapest entry whose `hash_crc32` `pred` accepts, Deferred included: FR43's floor (Story 10.4)
    pub fn top_after(&self, cursor: Option<usize>) -> Option<(usize, TransactionView<'_>)>; // the FR45 priority order, resumable: the fill and the snapshot (Stories 8.3, 8.4)
    pub fn hash_crc32_at(&self, slot: usize) -> Option<u32>;           // the stored value of a slot `top_after` returned (DEC-461)
    pub fn eligible_iter(&self) -> impl Iterator<Item = TransactionView<'_>> + '_;
    pub fn entries_iter(&self) -> impl Iterator<Item = TransactionView<'_>> + '_; // Deferred included: FR14 key search (DEC-351)
    pub fn entry_count(&self) -> u16;
    pub fn byte_usage(&self) -> u32;

    // Feature-gated introspection (FR65 #[cfg(feature = "introspection")])
    #[cfg(feature = "introspection")]
    pub fn capacity_pressure(&self) -> CapacityPressure;
}
```

Built in Story 7.4 (`moonblokz-mempool` `src/lib.rs`): `remove_where`, `defer_where`, `clear`, `verified_by_hash`, `clear_verified` and `try_add`'s `is_verified`; the priority walk, today `top_after`, goes by strict succession (DEC-368); `confirm_by_block_acceptance` and the stored expiry are removed (DEC-363). The blockchain drives them from `api/mempool_drive.rs`: `Blockchain::confirm_in_mempool` (step (2) through `confirms` in `api/duplicate.rs`, then DEC-366's `defer_where` through `shares_utxo_input`), called by `commit_block`; `readd_to_mempool` (`clear_verified`, then step (1), skipping a transaction whose key an entry already holds, through `same_key`, DEC-370), called by `undo_committed_block`; `expire_mempool` (step (3) through `expired`, over the window functions `anchor_outside` / `utxo_outside` that `api/step.rs` shares with the step), called by `promote_head_extension`, `commit_switch` and `restore_original`. `reenter_collecting` calls `clear`, `classify_and_admit` passes `is_verified = !is_deferred`, and `signatures_known_valid` in `api/step.rs` consults `verified_by_hash`.

Story 7.5 retires `recheck_eligibility` (DEC-314) and adds the FR15 cursor and the FR13 choice. Index slots are stable across an FR15 pass: neither `deferred_from` nor `settle_deferred` compacts, and DEC-373's removal moves buffer offsets, never an entry's slot. `choose_eligible` passes each non-Deferred entry with its stored fee and `hash_crc32` to the blockchain's qualification closure and picks `draw() % count` in slot order among the qualifying own entries if any, else among all; Story 10.4 made the own preference a parameter, off for FR43 (DEC-603). FR13 and FR43 share the loop that judges the chosen entry, marks a refused one Deferred and draws again (`draw_valid` in `api/redissemination.rs`); the fee rule lives in the blockchain, the own rule and the draw in the crate, which already owns `is_own` (FR30, DEC-376).

### 3.4 Vote sub-crate API

```rust
pub enum VoteEngineError {
    AccumulatedVoteOverflow,
    AccumulatedVoteUnderflow,
    UnreachableInterestState,
    NotParameterized,       // no FR37 parameters yet (local)
    HoldCountOutOfRange,    // a late-node hold count left 0..=255 (local, DEC-348)
}

pub struct VoteEngine<const MAX_NODES: usize> {
    accumulated_vote: [u32; MAX_NODES],      // 4 KB on 1000-node default
    late_held: [u8; MAX_NODES],              // late-node hold counts (DEC-338)
    params: Option<VoteParams>,              // vote_scale, vote_interest, derived cap threshold
}

impl<const MAX_NODES: usize> VoteEngine<MAX_NODES> {
    pub fn init(slot: &mut MaybeUninit<Self>) -> &mut Self;              // in place, unparameterized
    pub fn reset(&mut self, vote_scale: NonZeroU16, vote_interest: u8);  // parameterize + clear
    // FR37 forward / FR23 backward; `credit_excluded` = the FR72 credit drop,
    // `liveness` = the creator of `s − H` (DEC-178), `exit` = block `s − min(H, 255)`
    // when an approval evidence block's hold ends with this block (DEC-346).
    pub fn apply_block(&mut self, block: BlockView<'_>, credit_excluded: impl Fn(u32) -> bool,
                       liveness: Option<u32>, exit: Option<BlockView<'_>>) -> Result<(), VoteEngineError>;
    pub fn undo_block(&mut self, block: BlockView<'_>, credit_excluded: impl Fn(u32) -> bool,
                      liveness: Option<u32>, exit: Option<BlockView<'_>>) -> Result<(), VoteEngineError>;
    pub fn seed_from_balance_block(&mut self, block: BlockView<'_>);      // FR50 seed source
    pub fn top_creator(&self) -> Option<u32>;                             // FR38 top of creator order
    pub fn creator_at_rank(&self, rank: usize) -> Option<u32>;            // FR38 / FR44 fallback order
    pub fn is_creator_within_rank(&self, rank: usize, node_id: u32) -> bool; // FR44 band membership (rank = band size; 1 = top)
    pub fn accumulated_vote_of(&self, node_id: u32) -> u32;               // accumulated_vote raw
}
```

**Query-surface revision (2026-07-04).** `top_creator` originally carried `(deadline_seq: u32, now: u64)` parameters reserved for Epic 8 grace-period progression; they were removed. Deadline handling is the blockchain module's concern (the FR46 registry and the FR44–FR47 logic in `api/` children, §6.7): it queries `top_creator()` on every block and walks `creator_at_rank(rank)` as the grace-period admitted set expands. The vote crate stays a pure, time-independent projection over accumulated votes. The expected frequent Epic 8 call is `is_creator_within_rank(rank, node_id)` — a single O(MAX_NODES) early-exit membership test for the top-`rank` band (`rank` is the band size; `1` = top creator). Zero-vote nodes are ranked too — they form the ascending-id tail of the order — so the all-zero bootstrap state yields node 0 as top creator and `top_creator()` returns `None` only for the degenerate `MAX_NODES == 0` (2026-07-04). The single-slot top-creator cache was removed (2026-07-04): `top_creator()` is a pure uncached O(MAX_NODES) `&self` scan — block cadence is slow enough that caching a ~1000-element scan is not worth the interior-mutability (`Cell`) surface and its invalidation discipline. Hence no `cached_top_creator` field.

### 3.5 Introspection (FR65)

The introspection getters (`current_capacity_bytes`, `max_capacity_bytes`, similar mempool/vote/blocks accessors) are **feature-gated** behind `#[cfg(feature = "introspection")]`. Default build excludes them. The simulator + telemetry CLI enable the feature for observability; production firmware excludes them to minimize binary size.

**Logging (FR64)** is the second gate that may change a build without changing behavior: a feature per crate, the blockchain's turning on those of the mempool and the vote crate (DEC-626). The `cfg` of the logging feature stands in one logging module, which holds the record macros and the cause type; the cause type travels in internal results only for data that nothing but a record needs, and then has size zero when logging is off; the typed error of a rule is part of the result itself in every build (DEC-644). Built in Story 11.1: the features of the three crates, `src/logging.rs` with the cause type, and the phase and head records. Built in Story 11.2: the records of the boot, the way to Ready, received blocks, the head, the branches and the faults, and the words of the typed errors (`src/why.rs`; the fixed word of one call site stands in that call). Built in Story 11.6: the records of the node's own blocks, deviations and support, twins, transactions and messages, and the trials; the mempool and the vote crate each have their own `src/logging.rs` for the eviction and the vote steps. A record is written after the change it states and reads nothing from storage. The accessors show state, the records show events. Conditional compilation other than these two gates is refused by a test in the blockchain crate (FR62, DEC-634).

### 3.6 Boot modes — genesis / join / restart

Construction is a single infallible in-place constructor, `init`, used by **every** node regardless of boot mode. The role-specific bootstrap then runs as a follow-up on the constructed instance. For node #0 that follow-up is the genesis bootstrap `process_genesis` (below). Join and restart share one follow-up, `initialize_from_storage(now)` (Story 5.10): empty storage is a fresh join, a populated store the FR59 restart.

| Boot mode | Construction + bootstrap | Precondition | Phase after |
|---|---|---|---|
| Genesis (node #0) | `init(...)`, `initialize_from_storage(now)` → `StartedCollecting`, then `process_genesis(...)` — creates Blocks #0 **and** #1 in the one `process_genesis` call. The node runtime triggers it on the USB command `/G_<currency>_` with the chain-config content baked into the board build (DEC-292); `process_genesis` never runs before `initialize_from_storage`, whose result is the only proof of empty durable storage | Chain is empty; the crypto instance's key is the node-zero key (`KeyMismatch` otherwise, FR68, DEC-293) | `Ready` — node #0 authored a complete chain, so no FR2 acquisition / FR3 reconstruction is needed (join/restart still pass through `Collecting`) |
| Join | `init(...)` then `initialize_from_storage(now)` over an initialized control plane and no blocks → `InitOutcome::StartedCollecting` | The control plane is readable (DEC-646) and there is no block; `node_zero_pk` known a priori (trust anchor) | `Collecting`; chain truth is acquired from the mesh |
| Restart | `init(...)` then `initialize_from_storage(now)` — the FR59 storage-load follow-up (Story 5.10) | Storage non-empty. **No** lifecycle phase is persisted (FR59) | `Collecting` unconditionally, then the ordinary `Collecting → Processing → Ready` spine — or it stays `Collecting` when no candidate qualifies |

**Restart footprint (ratified 2026-09-20).** `StorageTrait` has no delete: freeing a slot releases it in memory, and its durable bytes survive until the next `save_block` overwrites them. Storage cannot tell a released slot from a live one, so blocks deleted before a restart come back in the rebuild. This is safe because every deletion driver is deterministic and re-fires — the FR3/FR6 pass re-condemns an invalid candidate block, and the restart's FR8 lock-time cleanup re-runs over everything off the candidate — so the node converges; the rebuilt tree is not claimed to equal the pre-shutdown tree.

**Genesis two-block bootstrap** (per `moonblokz-info` Part IV) — both blocks are built in the single `process_genesis` call and returned together so the node runtime broadcasts both, lowest-sequence first:
- **Block #0** — transaction block: node #0's own registration + an initial self-transfer of `initial_total_network_currency`.
- **Block #1** — chain-config block: encodes `initial_chain_config_bytes`; its `previous_hash` chains to Block #0 and it is signed over its full canonical content. It is **not** emitted from a later `on_tick` — that split (former decision row 19) is superseded.

Besides persisting both blocks, `process_genesis` mirrors them into the in-memory block-tree as node #0's active chain (both `on_active_chain`, Block #1 the active head, one `chain_heads` entry) so the tree stays consistent with storage, and sets the lifecycle phase directly to **`Ready`**. Genesis blocks are valid by construction and bypass the tier1 intake gate. Before any write, `process_genesis` runs the shared per-block step (§4.2) over #0 and #1 in the complete context, so node #0 enters `Ready` with the derived projections and both blocks `Active`; a refusal by the step returns `GenesisRejectReason::InitialChainConfigRejected` (as built, Story 6.0).

**Received genesis (join).** A joining node receives blocks #0 and #1 through intake. `tier1_admit` judges the single-genesis rule first; `tier1_gate` then holds a sequence-0 block to the exact PRD FR54 block #0 description and refuses a `new_node_id == 0` registration at any other sequence; `tier1_admit` last verifies the first block #0's creator signature against `node_zero_public_key` (PRD FR9; DEC-269, DEC-270). The block #0 that `process_genesis` builds comes from the same builder the tests use (`api/genesis.rs` `genesis_block_zero`) and satisfies the description (Story 6.10).

```rust
// Plain product of the two success blocks — NOT a single-outcome enum:
// refusal is carried by the `Err(GenesisRejectReason)` half of the Result,
// so there is no `Rejected` variant here.
pub struct GenesisBlocks {
    pub block_zero: Block,                             // broadcast both,
    pub block_one: Block,                              // lowest sequence first
}

// Superseded (Story 5.10): there is one `InitOutcome` for the single
// join/restart follow-up, not a separate restart enum. As shipped:
//   StartedCollecting                 // no block and no configuration - fresh join
//   ResumedReady                      // rebuilt, and the spine reached Ready
//   ResumedCollecting                 // rebuilt, no candidate qualified yet
//   Rejected(RestartRejectReason)     // control plane unreadable (DEC-646) / config unusable / no usable block (DEC-651)
// `ResumedCollecting` is deliberately not called `ResumedProcessing`: FR59
// persists no phase and the node is in Collecting, so that name would
// contradict the state it reports.

// TickOutcome — no genesis variant: both genesis blocks come from
// `process_genesis`, not from a tick (see decision row 19).
pub enum TickOutcome {
    // one per call, in the DEC-458 precedence: release, created block, support (8.5), parent recovery, replenishment
    Idle,                                              // no time-driven behavior fired
    RelayReleasedBlock(StoredBlock),                   // FR9 pacing release — Story 8.4 (DEC-456, DEC-457)
    SendCreatedBlock(StoredBlock),                     // FR45 / FR27 — Story 8.3; every created block kind (DEC-447)
    SendSupport(SupportMessage),                       // FR12 / FR47 — Story 8.5; a grace expiry's re-evaluation (DEC-491)
    SendParentRecoveryRequest(ParentRecoveryRequest),  // FR19 / FR46 — Story 4.4
    SendMempoolReplenishmentRequest,                   // FR46 — Story 8.4; content via `replenishment_snapshot` (DEC-461)
}
pub struct StoredBlock { idx: u32, hash: [u8; 32] }   // the stored block (promoted, or an own sibling side block, DEC-494); read through `stored_block`
// REPLENISHMENT_SNAPSHOT_MAX = ⌊(MAX_PAYLOAD_SIZE − 2) / MIN_TRANSACTION_SIZE⌋, a public constant of the chain crate:
// one block's worth of the smallest admissible transaction (a type-3 with one UTXO input and one balance output,
// 35 + SIG = 99 / 83 / 131 B from the chain-types layout) — 19 / 22 / 14 on the 2015 tier (DEC-461)
```

**Why separate bootstrap paths, not one mode enum:**
- Different precondition contracts (empty vs. populated chain vs. specifically node-zero) are clearer as separate entry points than as one `initialize(mode, ...)`.
- Different parameter shapes — genesis needs `initial_total_network_currency` + `initial_chain_config_bytes`; join/restart don't.
- Different outcome types reflect distinct effect spaces.
- The node runtime is structured around the boot-mode decision anyway (a CLI flag or stored-state probe); a single method would just push the dispatch one level deeper.

Note (post-genesis-redesign): construction itself is now unified in the single `init`; the boot-mode distinctions above are realized as follow-ups on the constructed instance (genesis = `process_genesis`), not as separate constructors.

**Init parameter rationale (fixed decisions):**

| # | Question | Decision | Rationale |
|---|---|---|---|
| 1 | Should `node_zero_pk` be a parameter to every init method? | **Yes** — it is an `init` parameter, so every boot path has it | Code-level bootstrap-of-trust protection: during stored-chain validation, `node_zero_pk` must come from an out-of-band trusted source; otherwise corrupted storage could provide a false trust anchor. On the RP2040 it is baked into the board build (`MOONBLOKZ_NODE_ZERO_PUBLIC_KEY`, DEC-291). |
| 2 | Entropy-source trait or a plain seed parameter? | **`node_seed: [u8; 32]`** (`prng_seed: u64` until Story 7.5, DEC-377) | The node runtime produces the seed: on the RP2040 `moonblokz_node_runtime::node_seed` hashes the private key with 32 bytes of `RoscRng` (DEC-296 as amended by DEC-377), so it is secret and fresh per boot, as the FR26 relay-dedupe salt derived from it requires (DEC-230). The blockchain derives its sub-seeds from it (§2.3) and stores no root. |
| 3 | Should `own_node_id` be a parameter to the genesis bootstrap? | **Implicit 0** — `process_genesis` requires the instance's `local_node_id == 0` (else `LocalNodeIdNotZero`), rather than taking a separate id | The genesis context is by definition “I am node #0”. The trust anchor (`node_zero_public_key`) is supplied once at `init`. |
| 4 | What is the state of `chain_config: X` at genesis? | **Empty-state implementor**; `initial_chain_config_bytes` is retained during `process_genesis` and emitted as Block #1 in the same call | The `chain_config` becomes authoritative content when Block #1 is built. Durable-lock semantics land in Story 5.6. |
| 5 | `storage: S` preconditions in the 3 cases | genesis: **empty**; join: **empty**; restart: **non-empty + well-formed** | The init method returns a `Rejected` outcome if the precondition is not met; it does not panic. |

---

## 4. Internal module structure (Step 6 §1, §4)

### 4.1 16 internal modules + `api/`

```mermaid
graph TB
    PublicAPI["api/<br/>(public Blockchain&lt;...&gt; struct, 16 public methods;<br/>logic in its child modules)"]

    subgraph CoreOrch["Core orchestration"]
        Lifecycle["lifecycle.rs<br/>FR1-FR8, FR54, FR59"]
    end

    subgraph BlocksAndChain["Blocks & chain state"]
        Blocks["blocks.rs<br/>FR18 BlockTable"]
        ChainHeads["chain_heads.rs<br/>FR19 chain_heads"]
        SnakeChain["snake_chain.rs<br/>FR48-FR53"]
        BranchValue["branch_value.rs<br/>FR21"]
    end

    subgraph Validation["Validation & intake"]
        Intake["intake.rs<br/>FR10/FR14/FR26/FR16"]
        StagedValidation["staged_validation.rs<br/>FR9 Tier 1/2/3"]
        Reconciliation["reconciliation.rs<br/>FR23, FR58"]
    end

    subgraph DerivedState["Derived state"]
        NodeInfo["node_info.rs<br/>SoA per-node state"]
        AvailableUtxo["available_utxo.rs<br/>ADR-016 per-block UTXO"]
    end

    subgraph CreationQueries["Creation"]
        Creator["creator.rs<br/>FR44/FR45/FR47"]
        Approval["approval.rs<br/>FR12/FR15/FR27"]
    end

    PublicAPI --> Lifecycle
    PublicAPI --> Intake
    PublicAPI --> Creator
    Intake --> StagedValidation
    Intake --> Blocks
    Intake --> ChainHeads
    StagedValidation --> Blocks
    StagedValidation --> NodeInfo
    StagedValidation --> AvailableUtxo
    Reconciliation --> Blocks
    Reconciliation --> SnakeChain
    Reconciliation --> AvailableUtxo
    Reconciliation --> NodeInfo
    Creator --> Blocks
    Creator --> SnakeChain
    Approval --> Blocks
```

`api` is a directory module (Story 6.18, DEC-266). `api/mod.rs` holds the `Blockchain` struct with its private fields, the shared private types and the shared readers; the outcome types live in `api/outcomes.rs` and are re-exported, so every `crate::api::X` path is unchanged. The logic sits in child modules by FR area: `genesis`, `acquisition` (FR2 / FR3 / FR5), `restart` (FR59), `admission` (Tier 1, `receive_block`), `step` (FR6 per-block step), `forward` (Ready extension, side branches), `switch` (FR22 / FR23), `transaction_intake` (FR14), `duplicate` (the FR6 / FR14 uniqueness keys and the window duplicate scan), `mempool_drive` (FR32; Story 7.4), `window` (FR48 / FR58), `support` (FR12 / FR26), `proposer` (approval accumulation, approval evidence block), `evidence` (FR27 run rules, approval evidence Tier 3), `fact` (FR71 twin fact block), `redissemination` (FR15 / FR13; Story 7.5; its loop that judges a drawn transaction serves FR43 too), `exchange` (the FR43 responder; Story 10.4), `chain_config` (FR7 / FR8 / FR17), `query` (the read-only FR40–FR42 queries; Stories 10.1 to 10.3; 10.1 removed the empty top-level `queries.rs`) and `calls` (tick, transaction entry points); the outcome types are `outcomes`. Epic 8's FR44–FR47 logic reads private fields, so it goes into new `api/` children too; the top-level `creator.rs` keeps only pure types and is removed if it stays empty (DEC-266; `emit_scratch.rs` was removed by Story 8.3, DEC-447; Story 8.4 removes `scheduler.rs`, since the FR46 registry is computed, §6.7, DEC-454). Child modules see the private fields directly; an item another child file or the `api` tests reach (a method, a free function, or a type a `pub(super)` function returns) is `pub(super)`, visible only inside `api`. The tests mirror this layout under `api/tests/`, with the shared fixtures in `api/tests/fixtures.rs`.

### 4.2 Module-by-module summary

The full per-module breakdown (processes / data structures / relationships / API) is in `step6-architecture.html` §4. Brief summary:

| Module | Primary FR | Owns / mutates |
|---|---|---|
| `lifecycle.rs` | FR1-FR8, FR54, FR59 | `lifecycle_phase: LifecyclePhase` (1 B on Blockchain) |
| `blocks.rs` | FR18 | `BlockTable { blocks: [BlockEntry; 600] }` (48 KB) |
| `chain_heads.rs` | FR19 | `ChainHeadsTable { heads: [ChainHeadEntry; 40] }` (2.56 KB — Story 4.4, §6.3; 2.88 KB before Story 8.3, DEC-444) |
| `snake_chain.rs` | FR48-FR53 | 2 u32 indices on Blockchain (8 B, §6.4); stateless tail-drop classification and binding |
| `branch_value.rs` | FR21 | (stateless: the per-block value, the FR21 rank — value, tip size, tip hash — and operational admissibility; the values live in `Blockchain.active_branch_value` and the side heads' `ChainHeadEntry.branch_value`, DEC-144, DEC-154, DEC-155) |
| `intake.rs` | FR10/FR14/FR16 | (stateless dispatcher; FR26 support intake is `receive_support` in `api/support.rs` over `approval.rs`, Story 6.5) |
| `staged_validation.rs` | FR9 | (stateless tier 1/2/3 checks) |
| `reconciliation.rs` | FR23, FR58 | (stateless: the switch admission rule — FR58's bound and the DEC-204 evaluability condition, against the tail and the horizon root (Story 6.14; no completeness horizon, DEC-211); the walk itself is `Blockchain` methods in `api/switch.rs` (Story 6.18; private, or `pub(super)` where another `api` file or the `api` tests call them), because the state it rewrites is private to `api` — `switch_toward`, `undo_active_head` / `undo_committed_block`, the replay through the shared step against a virtual tail, `commit_switch`, `restore_original`; DEC-171) |
| `node_info.rs` | FR6, FR50, FR67/FR69 | 4 parallel arrays SoA (~44 / ~108 / ~60 KB: Schnorr / `bls-min-sig` / `bls-min-pk`) |
| `available_utxo.rs` | ADR-016, FR3, FR51 | (operates on `BlockEntry.available_utxo` co-located) |
| `creator.rs` | FR44/FR45/FR47 | (doc stub; the FR44 / FR45 / FR47 logic reads private fields, so it lives in `api/` children, DEC-266; the creator signs through chain-types `BlockBuilder::build_signed`; removed if it stays empty) |
| `approval.rs` | FR12/FR15/FR27 | `ApprovalAccumulator` (ranked subgroup and serialized supports, 3 688 B Schnorr, DEC-236; built in Story 6.6, whose open seam, lifecycle predicate, approval evidence builder and FR29 step are `Blockchain` methods over private fields, in `api/proposer.rs` since Story 6.18); from Story 6.4 the ADR-015 subgroup math (seed, `node_value`, `r_eff` / `m`, rank-counting membership; encodings DEC-218), `SupportMessage` and the 45 B signed support content, and the `NonConflictRing` (16 entries of 12 B, ~192 B; Story 8.7 dropped its `kind` byte with the twin rounds, DEC-503) with the support floor `F` (DEC-219); from Story 6.5 the inbound `SupportView` and its parse (DEC-229), the `SupportDedupe` FIFO (128 × 12 B + 1 B cursor, DEC-230, DEC-231) and the FR26 intake checks; the active-set counter (DEC-213) and the dedupe cache are `Blockchain` fields |

Twin handling (FR70–FR72; Stories 6.12, 6.13, 8.6, 8.7) adds no module and keeps no conflict state (DEC-273). The creator-signature preimage is the 90-byte `header before the signature field ‖ SHA-256(payload)`, the same bytes for the signer, which builds them in place in the block buffer, and the verifier, which copies them (`moonblokz-chain-types`, DEC-272); a twin fact block's proof shares the preimage function. Twins are ordinary siblings decided by branch value (DEC-503): Story 8.7 removed the FR70 hold from `compare_and_switch`, the twin approval rounds, their retries and the twin run in `approval_step`. The type-5 fact block is evidence only (fixed layout, DEC-504), validated as a Tier 3 cluster next to the approval-evidence check; made by an admitted fallback it is an ordinary deviation, with the deviation's run, approval and DEC-200 sibling (DEC-505). The FR72 penalty is the fact block's reset in the vote step plus an `H`-block credit drop, read through the equivocator filter in `BlockEntry` (§6.2, DEC-280); nothing is excluded from creation or from `A`. The producer side — detection as a computed creation term with no conflict state (DEC-478) and the fact-block builder — is Story 8.6; the FR40 disputed flag is built (10.1): the query counts verified twins, and `api/twin.rs` `settle_twin`, at the start of the closing `settle_call`, verifies one a call that intake could not judge (DEC-608).

As built (Story 6.0), the Tier 2 + Tier 3 per-block step and the Ready forward-extension driver are `Blockchain` methods over private fields, like the FR3 spine (§8 scenario 6); since Story 6.18 they live in the `api` child modules `api/step.rs` and `api/forward.rs`. One step, `validate_and_derive_block` = `derive_block` (the fallible half, which inverts its own applied effects on `Err`) + `commit_block` (the atomic vote-engine `apply_block`, then the infallible commit tail), serves the FR3 pass, Ready intake and `process_genesis`. A `Projection` context (`complete`, `roster_bounded`, `saw_balance_block`) carries the FR3 pass-local flags; Ready and genesis pass the complete context, and nothing is persisted. `staged_validation.rs` keeps the Tier 1 checks. `node_info.rs` carries the per-effect inverses (credit and debit as exact inverses, `clear_node` for a registration, `move_seed_source`), and `chain_heads.rs` the single-entry `refresh_head`.

---

## 5. Const generic catalog (Step 6 §2)

| Const generic | Default | Source / rationale |
|---|---|---|
| `MAX_NODES` | 1000 (RP2040 profiles since Story 12.1: 800 Schnorr, 240 `bls-min-sig`, 95 `bls-min-pk`, §12.2) | user-set; **the build's node capacity** — sizes all node-id-indexed arrays (`NodeInfo.public_keys`/`balances`/`seed_source_idx`, `VoteEngine.accumulated_vote`). Every node holds an entry for every registered node. The network's cap is chain parameter ID 32 `max_node_count`; acceptance requires `max_node_count ≤ MAX_NODES` (`BuildLimits::node_count_max`), and no validity rule reads `MAX_NODES` (DEC-228); the FR21 approval-evidence-value clamp `VALUE_CAP` does, for ranking only, so builds may rank a junk claim differently, never an honest block (§6.4, DEC-264). See §12.1 for tuning trade-offs. |
| `SNAKE_CHAIN_LENGTH_MAX` | 504 | user-set; **capacity** of the active-chain window. The window length actually in force, `W`, is chain configuration (FR56) and must satisfy `W ≤ SNAKE_CHAIN_LENGTH_MAX`, checked at chain-config acceptance per FR8. A node whose capacity is below the chain's `W` cannot participate; above it, the node uses only the first `W` entries. Same capacity-versus-requirement pattern as `AVAILABLE_UTXO_BYTES · 8` and `max_block_utxo_output`. |
| `H` (verification horizon) | — | **Not a const generic.** Chain configuration since DEC-160 (`verification_horizon`, ID 30, literal-only, default 50): `1 ≤ H < W` (DEC-207, so every admitted switch has its common ancestor in the window) and `H ≥ 3` with the clean-slot spacing `K = clean_slot_spacing(H)` (`⌊H/2⌋` from `H = 6`, else `H`; configuration crate) dividing `W` (check 21, so the FR48 clean slots line up with every tail drop, DEC-265, DEC-502; the halved spacing ends a deviation run within `K` positions, so a twin fact block it delays still lands while the other twin is held, DEC-506), and chain-config acceptance requires `W + 2·H ≤ MAX_BLOCKS` (passed as `BuildLimits::max_blocks`), so the window, the horizon and one side branch of depth `H` fit. FR58 also makes it the maximum chain-switch depth. Read from the held configuration at its point of use, never cached (Story 6.14; it replaced Story 6.3's seam returning the default 50, DEC-166, DEC-204). |
| `MAX_BLOCK_SIZE` | 2015 | **Build tier feature, not a const generic**: `moonblokz-chain-types` selects it by exactly one size-tier feature (`block-size-2015`, the default, or `block-size-65536`), which every dependent forwards (DEC-220, DEC-221, DEC-425). 2015 since Story 12.4 (was 2016), so an rp2040 slot holds the block, the signatures-accepted flag and the full hash in 2048 B (DEC-419). The build's block capacity: it sizes every block buffer and storage slot, and acceptance requires the chain's `block_size_limit ≤ MAX_BLOCK_SIZE` (`BuildLimits::block_size_max`, DEC-227); a larger block is refused locally and is never exact evidence of invalidity (DEC-225). The ~2 KB block-buffer figures in this document are the reference tier's. |
| `MAX_BLOCKS` | 654 = `W + 3·H` (DEC-560) | exactly the RP2040 flash storage capacity (654 slots); also the capacity that bounds `W + 2·H` at chain-config acceptance (`BuildLimits::max_blocks`, DEC-160) — the defaults need 504 + 2 · 50 = 604; with `MAX_NODES` it is also bounded by the branch-value proof `MAX_BLOCKS · VALUE_CAP ≤ u64::MAX`, so `MAX_BLOCKS · MAX_NODES` stays below about 8.6 · 10⁷ (§6.4, DEC-264) |
| `MAX_BRANCH_COUNT` (chain_heads_max_capacity) | 40 | Collecting-phase branch headroom. At least 3, checked at compile time: the rebuild of `chain_heads` outside Ready never evicts the active head (block #0 in Collecting), FR2's pick or the kept marked branch (DEC-559, DEC-586), so only from four tips on is there always one that can go. With 2 entries a tip could stay without an entry. |
| `MEMPOOL_COMPACT_BYTES` | 20160 | ~10 × MAX_BLOCK_SIZE; at least `MAX_BLOCK_SIZE` (FR56, DEC-223); a `Blockchain` const generic passed to its `Mempool` field (DEC-351) |
| `MEMPOOL_MAX_ENTRIES` | 128 | conservative; a `Blockchain` const generic like `MEMPOOL_COMPACT_BYTES` (DEC-351) |
| `MAX_TX_PER_BLOCK` | ~64 | derived; FR45 included_keys gathering |
| `AVAILABLE_UTXO_BYTES` | 4 | Per-block available-UTXO bitfield size in bytes; its bit count `AVAILABLE_UTXO_BYTES · 8` (32) is the build's UTXO-output capacity stated to configuration acceptance, and the Tier 1 UTXO-output cap before the durable lock (FR9). A smaller value is chain-compatibility-relevant like `MAX_NODES` (DEC-318; replaces `MAX_BLOCK_UTXO_OUTPUT` = 256 in Story 7.1) |
| `MAX_AGGREGATED_SIGNATURES` | 50 | ADR-015; approval subgroup sizing |
| `PUBLIC_KEY_SIZE` | 32 / 96 / 48 (Schnorr / `bls-min-sig` / `bls-min-pk`) | crypto feature flag |
| `SIGNATURE_SIZE` | 64 / 48 / 96 | crypto feature flag; every wire layout after a signature- or key-sized field is derived from these (DEC-251; built in Story 6.17), e.g. `HEADER_SIZE` 122 / 106 / 154 B |

---

## 6. Sized data structure catalog (Step 6 §3)

### 6.1 `NodeInfo` — node-roster SoA state

Each parallel array is indexed by **global node-id** and sized to `MAX_NODES` — the build's node capacity, which is at least the chain's `max_node_count` (DEC-228). Every node maintains an entry for every other registered node, because the consensus model and balance reconstruction require full roster knowledge (per [`moonblokz-blockchain-concept.md`](./moonblokz-blockchain-concept.md) and §12.1).

```rust
pub(crate) struct NodeInfo<const MAX_NODES: usize, const PUBLIC_KEY_SIZE: usize> {
    public_keys:       [[u8; PUBLIC_KEY_SIZE]; MAX_NODES],  // 32 / 96 / 48 KB Schnorr / min-sig / min-pk
    balances:          [u64; MAX_NODES],                    // 8 KB
    seed_source_idx:   [u32; MAX_NODES],                    // 4 KB  FR50 per-node projection
    max_known_node_id: u32,                                 // 4 B
}
```

Empty slot sentinel: `public_keys[i] == [0u8; PUBLIC_KEY_SIZE]` (FR67/FR69 trust anchor occupies slot 0 — non-zero).

### 6.2 `BlockEntry` — in-memory block metadata

```rust
pub(crate) struct BlockEntry {
    hash: [u8; 32],                                // 32 B   FR11 duplicate-detection key
    parent_ref: u32,                               //  4 B   index into blocks (u32::MAX = no parent)
    sequence: u32,                                 //  4 B   FR21/FR19 tie-break (u32::MAX = empty slot)
    available_utxo: [u8; AVAILABLE_UTXO_BYTES],    // 32 B   ADR-016 co-located (see revision note)
    head_ref_count: u8,                            //  1 B   FR19 eviction
    flags: u8,                                     //  1 B   is_on_active_chain (bit 0) + status (bits 1-2, Stored/Connected/Active) + payload_type (bits 3-4 and bit 7 as the high bit, `type − 1`, Story 6.13) + signature verified (bit 5) + signatures accepted (bit 6, Story 6.7; durable as the slot flag, DEC-420)
    len: u32,                                      //  4 B   exact serialized length (FR6 byte-exact checks); u32 on every tier (DEC-224)
    equivocator: u16,                              //  2 B   type-5 only: low 16 bits of the twin creator `c` (FR72 filter, DEC-280; Story 6.13); in the former tail padding
}
// 74 B of other fields + 4 B len + 2 B filter, aligned to 4 → 80 B; total 600 × 80 B = 48 000 B
// Story 7.1 (DEC-318): `available_utxo` is [u8; AVAILABLE_UTXO_BYTES] = 4 B → 52 B; 600 × 52 B = 31 200 B (measured)
```

**Key decisions** (Step 6):
- No `storage_index` field — `blocks[i] ⟷ storage_index = i` 1:1 mapping
- Available-UTXO bits **co-located** in BlockEntry per ADR-016 (no separate table). Bit *i* = 1 exactly when the block's *i*-th UTXO output exists and is unspent on the derived chain: set when the FR6 per-block step derives the block, cleared on spend (DEC-132). The resolver and the FR51 tail-drop classification therefore reject or decide from RAM; the one block read per resolved input remains only for the declared amount (DEC-131) and the address.
- `flags` bits 3-4 cache the block's `payload_type` as `payload_type - 1`, so the FR3 backward mark can locate the candidate segment's earliest balance block — the `max_known_node_id` existence-floor seed source of FR6's referenced-node-existence check — without one storage read per marked block (free: previously-unused flag bits)
- `len` records the exact serialized length at intake because durable backends read blocks back zero-padded to a fixed slot; the FR6 byte-exact checks trim to it first (not recoverable across restart — see the Story-5.7 length-recovery decision)
- Empty slot sentinel: `sequence == u32::MAX` (FR53 rejects u32::MAX-based chain extension in MVP)
- Blocks off the derived chain (side branch, never derived) have `available_utxo` = all zeros, which reads as "nothing available" (~3 KB harmless waste, absorbed by Schnorr margin)

**Story 4.1 revision (2026-07-04).** Three clarifications from implementation, none changing the budget above (then 76 B / 45 600 B, with a 2-byte `len`; 80 B since DEC-224):
- `available_utxo` is a fixed `AVAILABLE_UTXO_BYTES = 32` constant (named `spent_bits` / `SPENT_BITS_BYTES` until Story 6.11), not the generic expression `MAX_BLOCK_UTXO_OUTPUT / 8` shown in earlier drafts — sizing an array from a divided const-generic parameter requires the unstable `generic_const_exprs` feature, which this workspace does not enable (the same constraint already documented for `moonblokz-crypto-lib`'s fixed-size array API). The byte count is unchanged (256 / 8 = 32 at the architecture §5 default); Epic 7 resolves the generic-sizing question if `MAX_BLOCK_UTXO_OUTPUT` ever needs to vary per deployment.
- **Resolved by DEC-318 (Epic 7 reconciliation, 2026-11-26; built in Story 7.1).** The byte count itself becomes the const generic `AVAILABLE_UTXO_BYTES`: a bare const parameter is a stable array length (`[u8; AVAILABLE_UTXO_BYTES]`), and only the bit count `AVAILABLE_UTXO_BYTES · 8` is computed, as a value (`BUILD_LIMITS`, the pre-lock Tier 1 cap), so no `generic_const_exprs` is needed. The reference profiles use 4 B (32 outputs), with the chain default `max_block_utxo_output` = 32: `BlockEntry` 80 → 52 B, the `BlockTable` 48 000 → 31 200 B at 600 slots (−16 800 B static RAM, measured by Story 7.1 on every scheme). The unread `MAX_BLOCK_UTXO_OUTPUT` generic goes; the parameter is renamed at every caller because its unit changes from bits to bytes.
- `flags` bit assignment is now specified: bit 0 = `is_on_active_chain` (live in Story 4.1); bits 1-2 hold the FR9 status (`Stored`/`Connected`/`Active`, Story 4.2); bits 3-4 cache `payload_type` (below); bit 5 marks a creator signature verified against the block's own ancestry key, so the block is not verified again (RAM-only, cleared on slot reuse, not persisted; DEC-157); bit 6 marks every Tier 3 signature check of the block accepted — transaction signatures, the approval-evidence check, later Epic 7's UTXO input signatures — set at commit together with bit 5 by one marker, including the FR3 pass's trusted acceptance, so a restore or a later walk skips them; bit 5 stays separate because it is set at Tier 1, before any Tier 3 check can run (RAM-only, also cleared at every FR3 pass, which judges each block's signatures itself; DEC-259). Bit 6's verdict has one durable cache, the block's storage slot flag (DEC-420): `tier1_admit` passes `true` to `persist` exactly for a Ready direct extension of the active head judged `Extension::Valid`, and `build_and_commit_genesis` for blocks #0 and #1; every other write passes `false`, a block is never re-written to change it, and a trusted acceptance never writes it. The pass's forward loop (`run_processing_pass`, `api/acquisition.rs`) reads each block through `read_retained`, which returns the flag, and a set flag calls `mark_signatures_accepted` (bits 5 and 6) before `derive_block`, so the block skips exactly its signature checks and runs every other one (DEC-428; no RAM added; built in Story 12.4). A switch replay or the stored-child continuation does not read the flag; bit 7 is the payload-type cache's high bit since Story 6.13 (type 5), so no flag bit is free.
- The FR18 timestamp is **not** a `BlockEntry` field (and, since Story 8.3, not a `ChainHeadEntry` field either: FR18 keeps only the active head's local acceptance time, one `Blockchain` field, DEC-444). FR18's actual requirement is "at least for every chain head block," and `BlockEntry`'s table has 600 entries at the default profile — adding a `u64` there would widen every entry to 88 B padded (+7.2 KB total), which is immaterial against the Schnorr backend's ~67-77 KB SRAM margin (§7.3) but eats meaningfully into the BLS backend's already-tight ~7-17 KB margin. `chain_heads.rs`'s `ChainHeadEntry` (§6.3, Story 4.4) has only 40 entries — the same field there costs ~320 B. Story 4.4 adds the arrival timestamp to `ChainHeadEntry` instead.

### 6.3 `ChainHeadEntry` — FR19 chain_heads table

```rust
pub(crate) struct ChainHeadEntry {
    head_idx: u32,                  //  4 B   index into blocks (u32::MAX = empty slot)
    tail_or_connection_idx: u32,    //  4 B   Stored → tail-point; Connected/Active → connection-point
    missing_parent_hash: [u8; 32],  // 32 B   Stored-only: tail-point's previous_hash (Story 4.4)
    last_request_timestamp: u64,    //  8 B   FR19 parent-recovery scheduling
    branch_value: u64,              //  8 B   FR21 cumulative (Connected side heads; the active value is Blockchain.active_branch_value, §6.4)
    flags: u8,                      //  1 B   state (bit 0 = connected; Active derived globally)
}
// effective 57 B, aligned to 8 → padded 64 B; total 40 × 64 B = 2 560 B
```

**Key decisions:**
- `head_idx: u32` (not 32 B hash) → saves 1.1 KB vs. hash storage
- No `head_sequence` cache → resolved via `blocks[head_idx].sequence` (single deref, padding makes the cache free-of-charge anyway)
- `tail_or_connection_idx` overlaid (state-dependent semantics) → saves 480 B
- Empty slot sentinel: `head_idx == u32::MAX`
- No per-head Active flag — active membership is derived globally (`head_idx == active_chain_head_idx`, §6.4), so `flags` carries only the `connected` bit (FR19).

**Story 4.4 revision (2026-07-12, ratified).** `arrival_timestamp: u64` (the FR18 head-scoped arrival timestamp Story 4.1 deferred here — populated but read by Epic 8 for FR9 Tier 3 block-creation pacing, never a tie-break input) and `missing_parent_hash: [u8; 32]` (a Stored-only cache of the tail-point's `previous_hash`, so the parent-recovery scheduler and mutation event (ii) need no durable-storage read) were added and accepted, taking the entry from 25 B / 1 280 B to 65 B effective / 72 B padded (2 880 B, +1 600 B — trivial against the Schnorr ~67-77 KB margin). **Story 8.3 (DEC-444):** `arrival_timestamp` was never read and is removed; FR9 pacing and the FR45 creation interval read the active head's local acceptance time `t_accept` (§6.4), so the entry is 57 B effective / 64 B padded (2 560 B, −320 B).

### 6.4 Snake_chain fields (directly on Blockchain)

```rust
// Blockchain struct fields:
active_chain_head_idx: u32,    // 4 B   index into blocks
snake_chain_tail_idx:  u32,    // 4 B   index into blocks; NONE_REF = no window (every phase but Ready)
active_branch_value:   u64,    // 8 B   FR21 value of the active branch over (S_tail, S_head] (DEC-144)
circulating_currency:  u128,   // 16 B  every balance + every available UTXO amount in the window (Story 7.6, DEC-384..387)
t_accept:              u64,    // 8 B   local acceptance time of the active head (FR18; DEC-444, Story 8.3)
next_obligation:       Option<TailObligation>, // 1 B  the next block's FR48 obligation; None = not computed (DEC-448)
```

`t_accept` and `next_obligation` are recorded at the end of every state-changing root that carries `now` (`receive_block`, `receive_transaction`, `receive_support`, `on_tick`, `initialize_from_storage`; `api/schedule.rs` `settle_call`) when the active head (index and hash) changed during the call. `t_accept` is also recorded when none is yet (`u64::MAX`; `process_genesis` carries no time, so a founder's first call after its genesis records it), and `next_obligation` is computed again after a failed computation (`None`; at most one read per call, an event-driven retry). The obligation depends only on the head, so FR45 creation, its intake hint and its deadline read one exact value (DEC-448, DEC-450).

`circulating_currency` is the exact running total behind the subgroup seeds and chain-info identifier 2, exposed as `min(total, u64::MAX)` (DEC-387). The per-block step adds one byte-level delta (DEC-384) in complete projections only; every Ready entry recounts it in the active set's window walk (DEC-385); below the live position it is walked down per evaluation (DEC-386).

**Stored block-table indices (DEC-594).** A slot is reused, so a field that keeps a block-table index beyond the call that read it is cleared before the slot can hold another block; where that is not possible, it is compared with the block's hash before use. A new such field is added here, with its clearing point. The tests' shared check `consistent` (`api/tests/fixtures.rs`, Story 10.1) covers every row:

| Field | Cleared or renewed |
|---|---|
| `active_chain_head_idx`, `snake_chain_tail_idx` | with the deletion of the head's block, and at every re-entry to Collecting |
| `BlockEntry.parent_ref` | a deletion takes the whole subtree; the tail release and the release of a corrupt slot set the children's to `NONE_REF` |
| `chain_heads` entries (`head_idx`, `tail_or_connection_idx`) | in the deletion itself (`on_blocks_deleted`), or by the rebuild after it |
| `tentative_config_block_idx` | with the deletion of its block, together with the tentative configuration; at the durable lock |
| `NodeInfo.seed_source_idx` | the tail release writes `SEED_SOURCE_RELEASED` (DEC-516); a re-entry to Collecting resets every node (DEC-584) |
| `run_obligation_tip` | when the slot is filled again (the one insertion point, `api/admission.rs`) |
| `slot_faults.corrupt` | when its block is released, and when the slot is filled again (`api/admission.rs`) |
| `stalled` (only with logging on, DEC-645) | kept with the first bytes of the block's hash and compared with them; at every new head, a completed switch and the return to Collecting |
| `slot_faults` (only with logging on, DEC-645) | the failing operations of the last bad slot; success of an operation there takes it out |
| `creation_told`, `approval_told`, `support_off_told`, `grace_told`, `parent_told`, `twins_told` (only with logging on, DEC-645) | the last thing told of record 18, 20, 23, 19, 28 and 24; a new head, a created block and the return to Collecting forget the first; an approval that opens the second; a rebuilt active set the third; a schedule that starts again the fourth; leaving Ready the third and the fourth; a request that goes out the fifth; the last holds eight twins and drops the oldest |
| `check_fault` (only with logging on, DEC-650) | the cause of the last failed full check; at Ready and when a check ends with a verdict |

No completeness horizon is kept: Story 6.14 removed Story 6.3's `complete_from_sequence` (DEC-167), its gate conjunct and the pass's computation of it (−4 B), because a balance entry is a snapshot, so undoing a seed is identity on the values, and the states below it follow backwards from the exact inverses (DEC-211). A chain switch keeps everything else in locals of the walk — the virtual tail its replay advances, the pending advance count and value, the recorded pre-switch value — and releases the tail only at its commit (DEC-168).

`active_branch_value` is the active branch's FR21 value, held here rather than in a `chain_heads` entry because the active head is not always a tip: a Stored child makes it interior and event (i) moves its entry to the child (DEC-144). It is seeded by the FR3 forward walk (or from #1 at genesis) at Ready entry, grows on every head extension, loses the new `S_tail` block's value on every tail advance, and is cleared with the active head.

Branch-value sums are unchecked `u64` additions, proven safe at compile time. While every per-block value is a `u32` header field the proof is `MAX_BLOCKS · u32::MAX ≤ u64::MAX`; Story 6.7's approval evidence value, a `u64` claim, is clamped per block at `VALUE_CAP = MAX_AGGREGATED_SIGNATURES · MAX_NODES · (u32::MAX + u16::MAX)` in `branch_value.rs`, which no honest value reaches and which keeps the inverse exact, and the proof becomes `MAX_BLOCKS · VALUE_CAP ≤ u64::MAX` (about 2⁵⁷ at 600 blocks and 1 087 nodes), so a build profile keeps `MAX_BLOCKS · MAX_NODES` below about 8.6 · 10⁷ (DEC-264; built in Story 6.7).


No standalone struct — two u32 indices and the active value; the FR60 window `(S_tail, S_head)` is their blocks' sequences (Story 9.1). The root — the lowest retained active-path block (`parent_ref == NONE_REF`), up to `H` below the tail — is found by a RAM walk down from the tail (at most `H + 1` steps) and is not stored (DEC-206, Story 6.14). The tail is established wherever the node enters Ready (genesis, the Processing→Ready promotion): set to the root, then advanced until the window is at most `W` long, and only the blocks more than `H` below the tail are released (Story 6.14), obligated (and unreadable) ones too (the trim judges no binding; the FR3 pass evaluates it wherever the dropped block lies in the segment, DEC-204), with every `chain_heads` entry recomputed against the new marking before the first release (DEC-122). The promotion first clears every stale `is_on_active_chain` flag, and Ready entry then reclaims out-of-range Stored fragments at once (DEC-127; criterion per DEC-161 as tightened by DEC-208) — the recompute must precede that, or the adopted chain's own stale Stored head would be taken for a fragment. Every reset of the active head clears it.

The tail advance as built (Story 9.1, restructured by Story 6.14: DEC-159, DEC-160, DEC-204, DEC-206, DEC-208), in order: the window advance moves the tail to its flagged child and deletes nothing — the dropped block keeps its entry, `parent_ref`, `Active` status, `is_on_active_chain` flag, available-UTXO bits and every seed-source pointer that names it. Then, while `S_tail − S_root > H`, the root is released: clear `is_on_active_chain` and free the slot with the lazy `BlockTable::delete` (durable bytes stay until reuse; a restart re-admits them and the next Ready entry releases them again); a node seeded from it stays seeded, but its `seed_source_idx` becomes the `SEED_SOURCE_RELEASED` sentinel, never a reusable slot — the block index stays the seed source's form, and every path that frees the slot of an active-chain or horizon block calls `release_seed_source` (DEC-516: this release; a corrupt active-chain slot instead resets every node with the re-entry to Collecting, DEC-584); its one flagged child is unlinked as the new root (`parent_ref = NONE_REF`). No side branch is deleted there, because no other block can lie in the horizon: intake refuses every new block at `S_new ≤ S_head − H` (FR60), and the sweep below deletes every branch forked below the bound before its common ancestor leaves the window (`H < W`). No head walks through the freed slot, so `chain_heads` needs no pass of its own and no head demotes. The flag then means "on the retained active path `[root, S_head]`"; code that needs the window uses sequences or `ancestor_at`, not the flag. Side-branch and fragment reclamation is one sweep keyed on `S_head − H` (FR58, DEC-208; it replaced Story 9.1's deletion of the side branches at the dropped block, DEC-125, and its `S_tail` fragment criterion, DEC-126), with the `chain_heads` caches current: after each head extension (and its tail advance) the non-flagged children of the active block at `S_head − H − 1`; at a switch commit, after the deferred releases, those of every new-chain block in `[D − 1, S_head − H − 1]`; at Ready entry, after the trim and the `chain_heads` recompute, one table pass over every non-flagged block whose flagged parent lies at or below `S_head − H − 1` — each deleted with `delete_subtree_with_followup` — and then every Stored fragment whose missing parent lies at or below `S_head − H` (DEC-161 tightened by one: the missing parent is never the retained active block at that sequence). The Ready-entry sweep replaces DEC-127's early fragment reclamation and still removes the genesis island (`t = 0`). `snake_chain.rs` holds the stateless parts: the FR49/FR50/FR51 classification of the dropping block (fixed order, a storage read failure is an error) and the binding decision on a head extension.

### 6.5 `ApprovalAccumulator` — FR27 proposer-mode approval evidence

Ratified at Story 6.6's create-story (DEC-236), built in Story 6.6:

```rust
pub(crate) struct ApprovalAccumulator {
    p: u32,                                              // deviation_sequence; u32::MAX = none
    hash: [u8; HASH_SIZE],                               // hash(d)
    m: u8, r_eff: u8, held: u8,
    members: [u32; 2 * MAX_AGGREGATED_SIGNATURES - 1],   // subgroup ids in rank order (ascending node_value), first m valid
    ranks: [u8; MAX_AGGREGATED_SIGNATURES],              // rank of each held support, first `held` valid
    sigs: [[u8; MULTI_SIGNATURE_SIZE]; MAX_AGGREGATED_SIGNATURES], // serialized wire form, never parsed structs
}
// 486 B + 50 × MULTI_SIGNATURE_SIZE, padded to 4 B: 3 688 B Schnorr (measured), ~2 888 B bls-min-sig, ~5 288 B bls-min-pk
```

The subgroup is computed once, when the local node's deviation opens the accumulator; a support's rank is a lookup in `members`. Exactly `r_eff` supports are kept, one per rank (the first valid arrival wins), and aggregated once, in rank order, when the approval evidence block is built: the DEC-194 weights need the complete signer set, and holding the aggregate until emission would be new state. The accumulator is not durable and is cleared at re-entry to Collecting and at FR5 recovery; its discard and release are one lazy predicate (DEC-239).

The builder reads the creator order and votes at `p − 1` and the late values at the branch tip through one scoped in-place rewind of the live `VoteEngine` (DEC-238): a RAM pre-check that every block involved is held, `undo_block` down to `p − 1`, the read, the forward step to the tip (re-apply, or in the DEC-200 sibling case apply the proposer's own branch and undo it again), and a guaranteed restore; a failed restore re-enters Collecting (DEC-205). It uses one block read buffer per step and no engine copy, and is reused by 6.7 and 8.5. The builder reaches it from `on_tick`, never from `receive_block`; the validator (Story 6.7) also reaches it from Tier 3 under `receive_block`, for a direct extension, a stored child or a switch walk. As built (Story 6.6, DEC-243), the intake hook and the predicate are live; the open seam, the builder and the FR29 step have no production caller until Epic 8.

Story 6.7 generalizes the rewind for the validator (DEC-258): the run's creator is a parameter, the engine may stand at any tip of the walked chain with the mode stated by the caller (the FR3 pass flags none of its blocks), and the result is tri-state (done / refused / restore failed), so a failed restore surfaces to the root, which re-enters Collecting after its step, never from inside the shared step or a switch: the step sets a `reentry_due: bool` field (1 B), and `receive_block` re-enters Collecting at its end (as do `initialize_from_storage` and `on_tick`, whose creation admits through the step, Story 8.3); the builder escalates it itself, as today. The active-set correction at `p − 1` is measured from the counter's actual tail, which on the FR23 walk stays at the physical tail, and the FR3 pass builds the counter over the window at `p − 1` instead (DEC-262). The approval evidence check runs in its own frame after the cheap checks (DEC-263). A second new `Blockchain` field is `active_open_run: u32` (4 B), the active chain's open deviation sequence (`u32::MAX` none), kept at event time from the applied or undone block's own bytes with an exact rule-derived inverse (DEC-261); the signatures-accepted mark reuses `BlockEntry` bit 6 (§6.2).

### 6.6 `EmitScratch` — outcome view source (not built; DEC-447)

```rust
pub(crate) struct EmitScratch {
    block_buffer: [u8; MAX_BLOCK_SIZE],   // ~2 KB
    block_len: usize,
}
```

The original sketch: outcome variants borrow `BlockView<'_>` from this buffer → outcome size ~16 B, not 2 KB owned. As built, no outcome borrows: `build_evidence_block` returns an owned `Block`, and the FR13 addendum carries a hash resolved through a read-only accessor (DEC-316). A created block is a `TickOutcome` only (DEC-406) and carries a reference to the stored block (written before broadcast, DEC-019), read by the node runtime through `stored_block` into its own buffer (DEC-447, DEC-457): an owned `Block` measured +2 040 B on `on_tick`'s return slot in every caller, and a borrowed view would hold `&mut self` across the node runtime's send, the reason DEC-316 rejected one. `EmitScratch` is therefore not built.

### 6.7 The FR46 deadline registry — computed (DEC-454)

The registry is the one `next_call` function every state-changing call returns: the earliest of one term per behaviour, each computed at the call from event-time state and configuration. The `SchedulerState` sketch, a stored `Option<u64>` copy per deadline, is not built.

| Term | Instant | Inputs | Story |
|---|---|---|---|
| Parent recovery (FR19, FR46) | the later of the earliest Stored head's per-head eligibility and the global cooldown's end | `chain_heads`' `last_request_timestamp`, `last_parent_request_emit_timestamp` | 4.4 |
| Creation (FR45) | `At(now)` on the trigger (a) RAM bound, else `t_accept + ID 1`, behind the creation gate | `t_accept`, `next_obligation`, the mempool (DEC-450, DEC-452) | 8.3 |
| FR9 pacing release | `t_accept + ID 1` while the active head has a pace-held Stored child (payload type and length from `BlockEntry`) | the block table, `t_accept` (DEC-456) | 8.4 |
| Approval evidence (FR27, FR29) | `At(now)` while the run is live, its package complete and `approval_step` returns `Evidence` | the accumulator, the obligation of the run's tip (DEC-459) | 8.4 |
| Mempool replenishment (FR46) | `replenishment_at`, while Ready and below FR45 trigger (a)'s bound | `replenishment_at`, the mempool (DEC-461) | 8.4 |
| Grace expiry (FR47) | the admission instant of the lowest rank not yet evaluated: FR47's expiry for that rank | the grace instant and its set flag, the rank marker, the roster (DEC-488..491) | 8.5 |
| FR29 replay insertion | the run's last emission time + `deviation_replay_insertion_delay_ms` | the run's `last_emit_ms` (DEC-243) | 9.2 (DEC-459) |

One "when is it due" function per behaviour is read by `next_call` (the returned instant) and by `on_tick` (due when that instant is not after `now`), so the two never diverge; `on_tick` emits one outcome in the DEC-458 precedence (§3.6) and returns the rest through `NextCall::At(now)`. The registry's new persistent state is `replenishment_at: u64` (8 B, `u64::MAX` = no request scheduled) and the `replenishment` jitter stream, a `SplitMix64` (8 B, §2.3) (DEC-461), plus the grace state below (DEC-488, DEC-491); `last_parent_request_emit_timestamp` (Story 4.4) and `t_accept` (§6.4, DEC-444) are `Blockchain` fields kept for their own rules. The release term scans the block table for children of the head, O(`MAX_BLOCKS`), as `best_stored_child` does.

**Every deadline is local (DEC-407, replacing the earlier "network-wide-consistent" invariant).** Nodes share no clock epoch (§1.5), so no deadline can be computed identically on all nodes. The grace origin is DEC-186's `t_exp = min(t_fill, max(t_accept + inter_block_interval_ms, t_first))`, where `t_accept`, `t_first` and `t_fill` are recorded when each event happens — no per-block field; grace admission gates only local creation and support, never validity (DEC-183, I-10). The grace state is three `Blockchain` fields (13 B): one instant holding `t_accept + inter_block_interval_ms` until `t_first` and `t_exp` after it, its set flag (DEC-488), and the rank marker, the highest rank whose held candidates were evaluated (`u32`, DEC-491). The schedule belongs to the awaited position (the open run's sequence, else `S_head + 1`) and lives while the active block just below it stays the same block, captured with the head mark at the start of each state-changing call and compared at its end (DEC-489).

### 6.8 Mempool internals (recap)

```rust
pub struct Mempool<const COMPACT_BYTES: usize, const MAX_ENTRIES: usize> {
    compact_buffer: [u8; COMPACT_BYTES],                // 20 160 B default
    index: [Option<IndexEntry>; MAX_ENTRIES],           // 128 × 24 B = 3 KB (u32 start/length, DEC-223; no stored expiry, DEC-363)
    prng: Xoshiro256PlusPlus,                            // 32 B state, seeded from the 32 B `mempool` sub-seed (DEC-377)
    byte_usage: u32,
    entry_count: u16,
    own_node_id: u32,                                    // local owner classification input for FR33
}
// 23 280 B at the default profile, measured inside the blockchain task pool (Story 7.4;
// 24 304 B in Story 7.3, before DEC-363 removed the stored expiry)
```

`IndexEntry` is private mempool storage metadata, not public API. It carries the FR30 storage fields (`start`, `length`, `hash_crc32`, `transaction_fee`) plus `is_deferred`, `is_verified`, `is_scan_pending` (Story 7.5, DEC-373) and `is_own`: 24 B of fields, the fourth bool taking the former padding byte, and `Option<IndexEntry>` is 24 B too through a bool niche. `hash_crc32` is IEEE CRC32 over the canonical transaction hash; lookup uses it only as a prefilter before full-hash verification, while FR43 replenishment uses it as the compact exclusion identifier. FR14's Duplicate-in-mempool is by uniqueness key (a registration's with its initializer, DEC-358), not by hash: the blockchain scans every entry, Deferred ones included, through the crate's read-only all-entries iteration and applies its own key predicate; the crate holds no key logic (DEC-351, Story 7.3). FR32 likewise passes blockchain predicates to the crate's generic `remove_where` (step (2)'s Already-confirmed relation, DEC-362; step (3)'s window rule, DEC-363) and `defer_where` (an entry spending a UTXO input of the joining block, DEC-366); `remove_where` compacts once per call that removed something. `is_verified` is set by `try_add`'s caller when the intake dry-run verified every signature — every Accepted-to-mempool entry, and from Story 7.5 a Deferred one whose signatures all verified (DEC-374) — and ORed in by FR15's `settle_deferred`; it is read by `verified_by_hash` (the CRC32 prefilter, then the full hash) in Ready-phase Tier 3 derivations and in FR15's dry-run of the entry itself, and cleared by `clear_verified` at each undo of the active head and by `clear` (DEC-364). `is_scan_pending` is set by `try_add`'s caller for an admission through a window-scan read fault and cleared by `settle_deferred` (DEC-373). The top-N iterator yields by strict succession over the total priority order (fee ratio, own, CRC, bytes, slot), so it needs no per-entry bitmap and holds for any `MAX_ENTRIES` (DEC-368). `Blockchain` owns the `Mempool` as a field, initialised in place inside `Blockchain::init` with the `mempool` sub-seed, and passes it its two capacity const generics (DEC-351). `transaction_fee` is the already-resolved fee supplied by the blockchain validation path at mempool admission, avoiding repeated UTXO block lookups during priority iteration and block assembly. There is no getter/accessor surface for this internal struct; module-local code and unit tests use direct field access to keep the embedded API surface small. No expiry is stored (DEC-363): FR32 step (3) parses each entry's own references — every anchor (transfer, registration, balance input) and every UTXO input's `block_sequence`, all byte-local under ADR-016 — and removes it when the next block `s = S_head + 1` could not include it (`anchor < s − W`, or `s − block_sequence ≥ W`), through the step's own window functions; this equals the PRD's `S_tail` bounds in every reachable Ready phase (DEC-209). Every entry thus expires by its references, at most about `2W` blocks after admission under FR14's `S_head + W` horizon (DEC-357). The FR33 ownership class is local: node-transfer and registration transactions are own when their initializer equals `own_node_id`; complex transactions are own when they have at least one input and either a balance input initializer or a balance output receiver equals `own_node_id`; UTXO-only and zero-input complex transactions are non-own. `is_own` and the live `is_deferred` give FR33's four victim classes, taken in order — non-own Deferred, non-own ordinary, own Deferred, own ordinary — by one staged eviction routine over two class scans (`count_in`, `nth_in`); the arrival's own class and marker decide where it stops and from which class on it joins the draw (DEC-383, Story 7.8). A Deferred arrival is classified own only by a signer relation (`is_own_transaction`'s `by_receiver = false`), and `settle_deferred` gives a promoted entry the full class (DEC-395). Offsets and lengths are `u32` (DEC-223, Story 6.15), so `COMPACT_BYTES` must be at least `MAX_BLOCK_SIZE` (FR56) and fit `u32`; `MAX_ENTRIES` is bounded by the `u16` entry count. `MAX_NODES` is intentionally not a mempool const generic: node-roster capacity belongs to `Blockchain` / `NodeInfo` and `VoteEngine`, while the mempool only needs the local `own_node_id` value to classify incoming transactions.

### 6.9 Vote engine internals (recap)

```rust
pub struct VoteEngine<const MAX_NODES: usize> {
    accumulated_vote: [u32; MAX_NODES],     // 4 KB
    late_held: [u8; MAX_NODES],             // 1 KB, late-node hold counts (DEC-338)
    params: Option<VoteParams>,             // vote_scale 2 B, vote_interest 1 B, cap_threshold 4 B
}
// total ~5 KB plus a few scalar config fields
```

---

## 7. RAM budget verification (Steps 6 §4 + 7 §3)

### 7.1 Chain-lib subtotal — Schnorr (default) — ~86 KB

| Component | Calculation | Bytes |
|---|---:|---:|
| NodeInfo.public_keys | 1000 × 32 B | 32 000 |
| NodeInfo.balances | 1000 × 8 B | 8 000 |
| NodeInfo.seed_source_idx | 1000 × 4 B | 4 000 |
| NodeInfo.max_known_node_id | 4 B | 4 |
| Active-set membership counter (DEC-185, DEC-213) + tail creator | 1000 × 2 B + 4 B | 2 004 |
| Exclusion markers: none — the late-node hold is a per-node `u8` count in `VoteEngine`, counted with it (DEC-337, DEC-338); FR72 needs none (DEC-279, DEC-280) | — | 0 |
| Circulating currency (7.6, DEC-192; an exact `u128`, exposed as `min(total, u64::MAX)`, DEC-387) | u128 | 16 |
| Replenishment answers (DEC-189, DEC-618; a ring, the oldest leaves, Story 10.4) + FR43 `exchange` stream (DEC-377) | 32 × 12 B + 8 B salt + 1 B cursor, padded to 8 B, + 32 B | 432 |
| Non-conflict ring (DEC-198, DEC-219) + support floor `F` | 16 × 13 B (256 B if padded) + 4 B | 212 |
| Support-relay dedupe FIFO (DEC-199, DEC-231, DEC-230 salt) | 128 × 12 B + 1 B cursor + 8 B salt | 1 545 |
| BlockTable | 600 × 52 B (80 B before Story 7.1's 4-byte bitfield, DEC-318) | 31 200 |
| ChainHeadsTable | 40 × 64 B (72 B before DEC-444) | 2 560 |
| snake_chain fields | 2 × 4 B | 8 |
| ApprovalAccumulator | 486 B + 50 × 64 B serialized multi-signatures (DEC-236), padded to 4 B | 3 688 |
| lifecycle_phase | u8 | 1 |
| Open deviation run (DEC-261) + re-entry flag (DEC-258) | u32 + bool | 5 |
| FR46 registry state: `last_parent_request_emit_timestamp` (Story 4.4) + `replenishment_at` (DEC-461); every deadline computed (DEC-454) | 2 × u64 | 16 |
| FR13 `redissemination` stream (Story 7.5; no stored root, DEC-377) + FR15 re-evaluation flag (DEC-371) + FR46 `replenishment` stream (DEC-461) | Xoshiro256PlusPlus + bool + SplitMix64 | 41 |
| **Subtotal (Schnorr)** | | **~85 732** |

**Refreshed 2026-10-28.** Adds the DEC-185 active-set counter, the FR72 / DEC-184 exclusion markers, the circulating currency (DEC-192) and the DEC-189 replenishment answers, and replaces the ApprovalAccumulator buffer with the DEC-195 per-support store: about +3.9 KB over the earlier ~95 KB. Story 10.4 built the replenishment answers: 400 B, plus 32 B for the `exchange` stream. **Refreshed 2026-10-29:** adds the DEC-198 non-conflict ring and the DEC-199 support-relay dedupe LRU, +1.7 KB. **Refreshed 2026-11-10:** `BlockEntry` 80 B (DEC-224, +2.4 KB) and the mempool's `u32` index (DEC-223, +1 KB in §7.3). Measured by Story 6.15 (`tools/footprint`, reference tier, against `main`): static RAM +2.4 KiB, flash +0.1 KiB, stack peaks unchanged; the mempool's +1 KB (32 B `Option<IndexEntry>`, measured with `size_of` on thumbv6m) shows once Epic 7 holds the mempool. **Refreshed 2026-11-11 (Story 6.4 ratification):** the active-set counter keeps the creator of the window tail for its next decrement (DEC-213) and the ring a monotone support floor `F` (DEC-219), +8 B; the ring is 208 B with 13 B entries or 256 B padded, which Story 6.4 measures. Measured by Story 6.4 (`tools/footprint`, reference tier, against `main`): static RAM +2216 B — the counter 2000 B and its tail creator 4 B, the packed ring 208 B and `F` 4 B — flash +1.7 KiB (53 248 B after the code-review fixes), `receive_block` stack 12.1 KB (+144 B; the evaluation's transient 1 KB returning-creator flags lie off the deepest path), `initialize_from_storage` 15.9 KB (+32 B), the `process_genesis` peak unchanged at 19.2 KB. **Refreshed 2026-11-13 (Story 6.5 ratification):** the support-relay dedupe is a FIFO with a 1 B cursor (DEC-231), +1 B. Measured by Story 6.5 (`tools/footprint`, reference tier, against `main`): static RAM +1 536 B (103 432 → 104 968 B; the cursor falls into padding), flash +3.3 KB with `receive_support` linked (it pulls in the multi-signature verification), `receive_support` stack 3 920 B, the `process_genesis` peak unchanged at 19 264 B. The flash growth, about ten times the story's estimate, was accepted by the Project Lead at the 6.5 code review (2026-11-13): FR26 (ii) needs the multi-signature verification, and Stories 6.6 / 6.7 use it anyway. The code review added the 8 B dedupe salt (DEC-230). **Refreshed 2026-11-17 (Story 6.6 ratification):** the `ApprovalAccumulator` keeps the ranked subgroup and the serialized supports (DEC-236), ~3 686 B instead of ~3 400 B, and `SchedulerState` gains the FR29 replay-insertion deadline (DEC-243, Story 8.4), +16 B. Measured by Story 6.6 (footprint probe, against `main`): static RAM +3 688 B (104 832 → 108 520 B), the accumulator alone; flash 66 676 → 67 844 B; every root within +24 B, the `process_genesis` peak unchanged (§8); the Schnorr margin drops to 4 381 B (§7.3) and the BLS profiles are re-fitted (§12.2). **Refreshed 2026-11-19 (Story 6.7):** `active_open_run` (4 B, DEC-261) and the `reentry_due` flag (1 B, DEC-258). Measured by Story 6.7 (footprint probe, against `main`): static RAM +8 B (108 520 → 108 528 B); flash 67 956 → 76 080 B (+8 124 B); the inline approval evidence check makes the FR3 pass the `bls-min-sig` stack peak, so its Core 1 grows to 57 KiB and its profile re-fits to 258 nodes (§8, §12.2, DEC-263); Schnorr margin 4 373 B. **Refreshed 2026-11-27 (Story 7.2 ratification):** the DEC-184 exclusion markers (~125 B here) become the DEC-337 late-node hold, a per-node `u8` count in `VoteEngine` beside `accumulated_vote` (DEC-338): `MAX_NODES` B (1 000 / 258 / 211 B on the reference profiles), built and measured by Story 7.7. **Refreshed 2026-12-06 (Story 8.4 ratification):** the `SchedulerState` sketch (88 B) is not built — the FR46 deadlines are computed (DEC-454) — and the registry adds `replenishment_at` and the `replenishment` stream, 16 B (DEC-461): −64 B against the sketch.

### 7.2 Chain-lib subtotal — BLS — ~149 KB

| Component | Calculation | Bytes |
|---|---:|---:|
| NodeInfo.public_keys | 1000 × 96 B | 96 000 |
| NodeInfo.balances + seed_source_idx + max_known | 12 004 | 12 004 |
| Active-set counter + circulating currency + replenishment answers + non-conflict ring + support-relay FIFO | 2 004 + 16 + 400 + 212 + 1 545 | 4 177 |
| BlockTable | 600 × 52 B (80 B before Story 7.1's 4-byte bitfield, DEC-318) | 31 200 |
| ChainHeadsTable | 40 × 64 B (72 B before DEC-444) | 2 560 |
| snake_chain fields | 8 | 8 |
| ApprovalAccumulator | 486 B + 50 × 48 B serialized multi-signatures (DEC-236; 5 286 B with `bls-min-pk`) | ~2 886 |
| lifecycle + FR46 registry state + PRNG streams (no `EmitScratch`, DEC-447; no `SchedulerState`, DEC-454): 1 + 16 + 41 B as in §7.1, + 32 B `exchange` stream | 90 | 90 |
| **Subtotal (BLS)** | | **~148 925** |

**Per BLS variant:** this column is `bls-min-sig` (96 B keys) at 1 000 nodes; `bls-min-pk` keys are 48 B. Measured in Story 6.17 (footprint probe): the blockchain's static RAM, its `VoteEngine` included, is about 54 800 B plus 50 / 114 / 66 B per node (Schnorr / `bls-min-sig` / `bls-min-pk`); Story 6.6's accumulator raises the fixed part to about 58 500 / 57 800 / 60 000 B. No BLS variant fits 264 KB at 1 000 nodes; the RP2040 profiles are in §12.2 (DEC-254).

**Note:** the `ApprovalAccumulator` keeps every held support's serialized multi-signature until the approval evidence block is built (DEC-236), so it scales with `MULTI_SIGNATURE_SIZE` on every scheme; the earlier crypto-agnostic `MAX_BLOCK_SIZE` buffer model is superseded.

### 7.3 264 KB SRAM full allocation

Measured on the node's own build since Story 12.1 (DEC-289, DEC-297), the table after Story 11.6 with `logging` (2026-12-27). Earlier steps: Story 7.5's node seed (DEC-377: the 32-byte seed in the boot path and among the task's by-value arguments, task pool +24 / +16 / +16 B, `Blockchain` −8 / 0 / 0 B, node peaks +56 / +104 / +80 B; before it the margins were 21 032 / 22 228 / 21 014 B), Story 7.4 (Story 7.4's mempool drive removes the stored expiry, DEC-363: −1 024 B static RAM, +2 824 / 2 764 / 2 788 B node flash (its code review included), the peaks unchanged; Story 7.1's 4-byte available-UTXO bitfield, DEC-318, −16 800 B static RAM; after Story 12.2's stack diet the margins were 3 649 / 4 499 / 2 857 B; Story 7.2 adds no static RAM, +692…732 B flash and +8 B to the `bls-min-sig` peak; Story 7.7's late-node hold count adds +1 000 / 264 / 216 B static RAM, +224…304 B flash and −8 / +32 / 0 B to the peaks; Story 7.3's mempool link, DEC-351, counts the measured 24 304 B mempool in the blockchain task pool in place of the 24 883 B reservation line, and adds +4 024 / 12 984 / 5 128 B flash and +40 / +296 / +40 B to the peaks), at each scheme's RP2040 profile (§12.2), in bytes; 264 KB = 270 336 B. The blockchain task runs on Core 0's main stack and the blockchain lives in its task's `TaskStorage`, with the real rp2040 storage. (Stories 6.17–6.7 measured the probe model, with an opaque storage and the blockchain task on Core 1: margins 4 373 / 101 / 21 B at 1 000 / 258 / 211 nodes.)

| Consumer | Schnorr (1 000 nodes) | `bls-min-sig` (258) | `bls-min-pk` (211) | Basis |
|---|---:|---:|---:|---|
| blockchain task pool (`Blockchain` incl. vote and mempool + by-value arguments) | 123 632 | 101 616 | 88 240 | measured (node ELF; the mempool 23 280 B, §6.8) |
| node statics (USB console, executor pools, channels) | 9 464 | 9 464 | 9 464 | measured (node build) |
| Core 1 stack (USB console; later the radio) | 8 192 | 8 192 | 8 192 | reservation |
| Core 0 main stack (blockchain task), required | 37 270 | 61 140 | 72 650 | §8, node-ELF peak × 1.25 |
| moonblokz-radio-lib (memory-config-medium) | 61 440 | 61 440 | 61 440 | ~60 KB, source-confirmed |
| moonblokz-crypto-lib scratch | 4 096 | 4 096 | 4 096 | estimate |
| Core 1 radio tasks | 10 240 | 10 240 | 10 240 | estimate, not linked yet |
| **Total** | **254 334** | **256 188** | **254 322** | |
| **Margin** (270 336 − total) | **16 002** ✅ | **14 148** ✅ | **16 014** ✅ | |

**Radio figure:** `memory-config-medium` is counted at its source-confirmed ~60 KB (`moonblokz-radio-lib` README + `lib.rs` profile consts); an earlier ~30-40 KB estimate under-counted it and made the BLS default appear feasible.

### 7.4 Verdict

- **Measured on the node (Story 12.1, DEC-297):** no profile fits its probe-model count once the real storage and the Core 0 task are measured; the profiles are re-fitted to `MAX_NODES` 800 (Schnorr), 240 (`bls-min-sig`) and 95 (`bls-min-pk`), with margins of 779 / 827 / 203 B. Story 12.2's stack diet (DEC-299..302) restored exactly 1 000 / 258 / 211 (DEC-300), with margins of 3 649 / 4 499 / 2 857 B kept as headroom (§12.2).

---

## 8. Stack frame analysis (Steps 6 §5 + 7 §4)

| Scenario | Call depth | Peak | Note |
|---|---|---:|---|
| (1) `receive_block` hash-already-known | api → intake → blocks.find_by_hash | ~250 B | Tier 1 fast-path |
| (2) `receive_block` Tier 3 validation | api → intake → `tier1_admit` → `judge_head_extension` → `derive_block` → UTXO resolver (`storage.read_block_into`) | measured 11.5 KB worst case (via the FR3 pass); was ~1.5 KB estimated | local view refs. As built (Story 6.0) the step lives in `api/step.rs` (§4.2; Story 6.18). The UTXO resolver and the continuation's stored-child step each hold their block-sized buffer in their own frame, and the creator-signature check holds only the payload hash and the 90-byte FR70 preimage (DEC-136, DEC-272); the stored-child frame is gone before any deletion or tail advance, so it never shares the stack with the 2.4 KB delete-set buffer. |
| (3) **FR45 block creation** | on_tick → the FR45 assembly (`api/` child) → BlockBuilder (~2 KB) → `build_signed_into` the creation's one `Block` slot → the shared admission core → `TickOutcome::SendCreatedBlock` (DEC-406, DEC-446, DEC-447) | measured by Story 8.3 (DEC-447) | BlockBuilder plus the head-extension step |
| (4) FR23 chain-switch backward walk | `receive_block` → `switch_toward` → `undo_active_head` → `balance_owners` / `previous_seed_sources` / `undo_committed_block` (each its own 2 KB read frame, never nested) | within `receive_block`'s measured 12.0 KB (Story 6.3: +344 B, almost all of it DEC-205's re-entry) | never nested with each other; the pre-pass's read frame nests with the signature preimage frame, as the head extension's does (DEC-136) |
| (5) FR23 forward walk peak | `switch_toward` → `apply_stored_child` (2 KB read) → `judge_head_extension` → `derive_block` → preimage / `utxo_output_of` frames | the head-extension path's depth; `receive_block` measured 12.0 KB, worst case `process_genesis` 19.2 KB (Story 6.3); 25.1 KB with k256 (Story 6.16) of the 32 KB Core 1 stack | Story 7.4's mempool hooks leave the node peak unchanged (29 600 / 46 256 / 57 928 B): the step (1) re-add runs inside `undo_committed_block`'s frame, `remove_where` inside `commit_block`'s, and the verified-entry skip adds one SHA-256 per transaction (`signatures_known_valid`); the switch walk is not on the node's deepest measured path |
| (6) FR59 restart | api.initialize_from_storage → rebuild scan → run_processing_pass loop | ~3 KB | same iter pattern as FR23. As built (Story 5.10) the spine lives in the `api` module (since Story 6.18 `api/restart.rs` and `api/acquisition.rs`), not in `lifecycle.rs`/`reconciliation.rs`: it drives `run_processing_pass` / `recover_from_failed_pass`, which are `Blockchain` methods over private fields, so reaching them from a sibling module would mean widening the field surface for no gain. One caller-owned read buffer per scan, reused across slots (`read_block_into`, DEC-136). |

**Measured (2026-10-18, DEC-136).** A thumbv6m probe binary at the §5 defaults (node release profile: LTO, `opt-level = "z"`; frames read from prologues and summed along the deepest call path; indirect calls not followed) gave worst-case blockchain-task stacks of `receive_block` 11.5 KB, `initialize_from_storage` 15.5 KB, `process_genesis` 19.2 KB and `on_tick` 1.0 KB, after reads were moved into one caller-owned buffer (`read_block_into`) and the block-sized buffers given their own frames (before: 27.9 / 25.9 / 25.6 KB — LTO merged them). The deepest path is the FR3 pass: `marked` (2.4 KB) + read buffer (2 KB) + creator-signature preimage (2 KB) + Schnorr verify (~3.9 KB). These exceed the original 6 KB budget, so the stack is sized to the measured peak (DEC-137, below). Re-measured 2026-11-07 after the Story 6.3 chain switch and DEC-205: `receive_block` 12.0 KB, `initialize_from_storage` 15.9 KB, `process_genesis` 19.2 KB, `on_tick` 1.0 KB; after Story 6.4's support evaluation (its reads and the multi-signature in their own frames) `receive_block` 12.1 KB and `initialize_from_storage` 15.9 KB, the peak unchanged; Story 6.5's `receive_support` 3.9 KB, the peak unchanged. Re-measured 2026-11-16 after Story 6.16's k256 backend (BIP-340 verify ~10 KB, k256's inlined wNAF tables; `stack_depth.py` now also follows `blx` through literals and `b` / `b.w` tail calls): `receive_block` 18.2 KB, `initialize_from_storage` 21.8 KB, `process_genesis` 25.1 KB, `on_tick` 1.0 KB, `receive_support` 10.5 KB. The switch's read frames never nest with each other; the growth (+344 B and +352 B) is the re-entry after a restore failure, which runs the acquisition spine inside the FR22 comparison.

**Measured per scheme (2026-11-17, Story 6.17; re-measured after Stories 6.6 and 6.7)** at each scheme's §12.2 profile, worst-case stack per root in bytes:

| Root | Schnorr | `bls-min-sig` | `bls-min-pk` |
|---|---:|---:|---:|
| `receive_block` | 18 652 | 42 856 | 47 536 |
| `initialize_from_storage` | 22 396 | **46 584** | 51 152 |
| `process_genesis` | **25 692** | 38 384 | **56 552** |
| `on_tick` | 1 008 | 1 016 | 1 008 |
| `receive_support` | 10 724 | 23 216 | 34 520 |

`process_genesis` is the deepest root with Schnorr and `bls-min-pk` because it signs; `bls-min-pk` signs with hash-to-G2, which is why its peak is the largest. Story 6.7 verifies an incoming approval evidence block's aggregate inline, in its own frame after the cheap checks (DEC-263), under `receive_block` (a direct extension, a stored child, a switch walk) and in the FR3 pass; with `bls-min-sig` that path is the new peak (`initialize_from_storage` 46 584 B, `receive_block` 42 856 B, against 39 840 B for `process_genesis` before), while the Schnorr and `bls-min-pk` peaks move by 8 B (`bls-min-pk`'s `receive_block` and `initialize_from_storage` by another 8 B after the code review). Story 6.6's approval evidence builder (`build_evidence_block`, measured through a temporary probe root) needs 23 972 / 38 056 / 49 776 B; its deepest path is the DEC-238 restore-failure re-entry to Collecting (the FR3 pass, as 6.3's switch) above the builder's frame. Called from `on_tick` (about 1 KB) it stays below each scheme's `process_genesis` peak, and `receive_block` never reaches it, so Core 1 is unchanged.

**Decision (DEC-137, supersedes the 6 KB figure):** the blockchain task runs on Core 1 (§2), and Embassy tasks are stackless futures that share their core's stack, so its stack is the **Core 1 stack**, at least 1.25 × the measured peak rounded up to a KiB for what the measurement does not follow (indirect calls, executor and interrupt frames). Per scheme (DEC-254, Story 6.17; the node's `CORE1_STACK` selects it by `#[cfg]`): **32 KiB** Schnorr (32 768 B over 25 692 B; 24 KB over 19.2 KB before Story 6.16), **57 KiB** `bls-min-sig` (58 368 B over the FR3 pass's 46 584 B since Story 6.7; 49 KiB over `process_genesis`'s 39 840 B before), **70 KiB** `bls-min-pk` (71 680 B over 56 552 B). Re-measure when the call graph changes materially. Other embassy tasks (radio, USB console) can remain 4 KB (until Story 12.1; since then they run on Core 1 with an 8 KiB `CORE1_STACK`). **Amended 2026-11-23 (Story 12.1, DEC-289):** the blockchain task moves to Core 0, so its stack is Core 0's main stack (the RAM above `.data` + `.bss` + `.uninit`, guarded by `install_core0_stack_guard()`); the gate becomes `270 336 − (.data + .bss + .uninit) − the not-yet-linked estimates ≥ 1.25 × the peak measured on the node ELF` (the board task's poll function, which includes by-value argument copies), and `CORE1_STACK` holds the USB console and later the radio. **Measured on the node (Story 12.1, DEC-297):** worst case from the blockchain task's poll on the node ELF, real rp2040 storage included: **39 880 B** Schnorr, **50 504 B** `bls-min-sig`, **66 152 B** `bls-min-pk`. The deepest path is node #0's genesis (`process_genesis` 18.6 KB frame), then, for Schnorr, the storage's chain-config read-modify-write (about 17 KB), for `bls-min-pk` the hash-to-G2 signing (a 26.3 KB `map_to_curve_simple_swu` frame). The probe's opaque storage had hidden the rp2040 control-plane repair path (about 27.5 KB before Story 12.1 cut it). The gate holds at the re-fitted profiles (§12.2). **After Story 12.2 (DEC-299..302):** **29 584 B** Schnorr, **45 928 B** `bls-min-sig`, **57 904 B** `bls-min-pk`. The rp2040 chain-config write works on bytes, genesis builds its two blocks in place (`process_genesis`'s frame in the runtime's `found_chain` 18 616 → 8 392 B; chain-types `BlockBuilder::build_signed_into`), and the approval evidence check builds its key array in place (`verify_evidence_aggregate` 13 408 → 8 840 B). The deepest path stays genesis for Schnorr (now the storage probe beneath it) and `bls-min-pk` (its signing); for `bls-min-sig` it is the FR3 restore pass (the approval evidence aggregate check). **On hardware (Story 12.1 run, painted high-water marks):** node #0's genesis reached 37 868 / 46 768 / 66 200 B of Core 0 stack, its restart 25 888 / 37 552 / 48 168 B, and Core 1 (USB console) 2 424 B. `bls-min-pk` exceeded its static estimate by 48 B: the static walk does not follow interrupt and executor frames, which DEC-137's 1.25 allowance covers. The BLS restart takes 66–72 s to `ResumedReady`, dominated by signature verification. **On hardware after Story 12.2 (its run, painted):** genesis 27 596 / 36 464 / 57 952 B of Core 0 stack, the restart unchanged at 25 856 / 37 552 / 48 168 B, Core 1 2 424 B; genesis takes 3.0 / 64.8 / 81.5 s and the restart 1 / 66 / 72 s, as before. `bls-min-pk` again runs 48 B over its static figure; on `bls-min-sig` the restart is now the deepest measured path (a fresh chain does not exercise the approval evidence check).

---

## 9. FR-coverage validation (Step 7 §1, §2)

### 9.1 Summary

| Status | Count | FRs |
|---|---:|---|
| ✓ Hard-covered | **64** | FR1-FR6, FR9-FR16, FR18-FR51, FR53-FR55, FR57-FR67, FR68, FR69 (FR49 blockchain-owned: the replay copies the dropping block's payload from storage, DEC-512) |
| →ext External crate | **4** | FR7, FR8, FR17, FR56 (all chain-config — `moonblokz-configuration`) |
| MVP skip | **1** | FR52 (no explicit UTXO saturation detection — design decision) |
| Gap | **0** | — |

### 9.2 Selected coverage highlights

- **FR9 Tier 1/2/3** → `staged_validation.rs` with crypto handle through `bc.crypto.verify`
- **FR19 chain_heads** → `chain_heads.rs` + the FR46 registry's parent-recovery term (§6.7)
- **FR19 / FR57 eviction** → `api/eviction.rs`: the one victim policy of both tables and of the restart (Story 9.6); `chain_heads.rs` keeps the table mechanics only
- **FR23 chain-switch** → `Blockchain::switch_toward` in `api/switch.rs` (backward + forward walk; DEC-153, DEC-171), its admission rule in `reconciliation::switch_admitted`
- **FR45 block creation** → the FR45 assembly in an `api/` child, reached from `on_tick` only (DEC-406; the signature through `BlockBuilder::build_signed` inside blockchain)
- **FR50 balance replay coverage** → `node_info.seed_source_idx` per-node SoA projection
- **FR62 simulator compat** → no_std + no_alloc + sync core (see §10)
- **FR65 no_std public API** → entire crate stack is `#![no_std]`
- **FR68 no local signing key** → blockchain holds `CryptoTrait` handle, never raw key bytes; sign happens inside blockchain via `bc.crypto.sign(...)`

The full FR1-FR69 coverage matrix (per-FR row with primary + support modules) is in `step7-architecture.html` §1.1-1.8.

### 9.3 FR52 — explicit MVP-skip rationale

FR52 ("no explicit UTXO saturation detection") is itself a "doing nothing" requirement: MVP has no admission control / backpressure on the UTXO space. The snake_chain bounded retention (FR48) + available-UTXO bitfield (ADR-016) + the per-block UTXO-output capacity `AVAILABLE_UTXO_BYTES · 8` (32 in the reference profiles, DEC-318) already cap memory growth. Direct admission control is post-MVP.

---

## 10. FR62 simulator compatibility (Step 7 §5)

The blockchain design is **fully compatible** with the existing `moonblokz-radio-simulator` (std host, multi-node, eframe/egui-based desktop tool):

| Requirement | Step 5/6 design | Status |
|---|---|---|
| `no_std` | All three new crates (`moonblokz-blockchain`, `moonblokz-mempool`, `moonblokz-vote`) are `#![no_std]` | ✓ |
| Runs on std host | no_std crates compile on std targets if no `alloc` dependency | ✓ |
| No `'static` requirement | Sync API + owned `Blockchain` instance — no `'static` queues, no globals | ✓ |
| Multiple parallel instances | Const-generic + owned struct — independent `Blockchain::<...>::init(&mut slot, ...)` (into a local `MaybeUninit` slot) per simulated node; checked by `src/api/tests/rerun.rs`, which runs seven nodes side by side in one thread and in seven threads (Story 11.5) | ✓ |
| No alloc dependency | heapless / array / const-generic everywhere | ✓ |
| Storage backend trait-based | The simulator supplies its own storage; the signature scheme is the same as on the device (FR62, DEC-634) | ✓ |
| Deterministic sync execution | Sync API + monotonic `now: u64` input → replay-friendly (FR63); checked by `src/api/tests/rerun.rs`, which runs recorded sessions twice and compares every field (DEC-632), with faults of every storage operation (DEC-660), and fixes their result in one digest for each signature scheme (DEC-658) | ✓ |
| Compile-time backend variability | Const-generic params + crypto feature flag | ✓ |

**Integration** (Story 12.11): each simulated node is one task that calls `moonblokz_node_runtime`'s `run` (§1.4), as the firmware does, with the simulator's storage, radio and time driver. The `Blockchain` in it owns its mempool and vote engine. A wrapper around the task's future sets the current node before each poll and restores it after, so the logger can prefix the node's records (DEC-626); it relies on all simulated nodes sharing one executor thread.

**Parity check** (Story 11.5, DEC-633, DEC-661, DEC-662): recorded sequences are replayed on the RP2040, on an emulated 32-bit processor (QEMU) and on the host, by the same replay code and with the production profile. A digest of each complete outcome with its `NextCall`, and of the query answers at the end of every session, is compared. The emulated run is a gate of every story that changes a linked crate; the board adds the flash storage and the real processor, in Story 11.5 and before a release. These two are the only runs that show a fault of the 32-bit `usize`, and only where a value needs more than 32 bits, so one session has amounts that do. The replay test inside the crate compares every field, on the host only (DEC-632).

**Critical**: the blockchain never requires `'static` queues, so no `Box::leak()` is needed on the blockchain state (the simulator already uses `Box::leak()` for radio queues — that's a radio-lib requirement, not a blockchain one).

---

## 11. `ChainConfigTrait` surface

The 4 delegated FRs (FR7, FR8, FR17, FR56) live in the separate `moonblokz-configuration` crate (FR49's chain-config replay is the blockchain's: it copies the dropping block's payload from storage, with no accessor on this trait, DEC-512), which drives `moonblokz-vm` for computed parameters. Both crates are specified in [Configuration Module Specification](./moonblokz-configuration-specification.md); that specification is authoritative for the wire format, the shared parameter registry, the VM execution model, and the acceptance rules. This section records only the surface the blockchain sees.

**Availability model.** Parameter accessors are not reached directly on the trait. The module yields an **optional active-configuration handle** — present when a configuration is loaded (tentative per FR8, or durable per FR54 / FR8), absent otherwise — and the accessors live on that handle, where each one always returns a value: resolution falls through chain-config override, code-baked default, and a code-baked fallback literal that terminates the chain. The handle also carries the tentative-vs-durable commitment state, so a value and the commitment state that produced it cannot be read from two different points in time. The handle **borrows** the module, which makes FR56's no-caching rule structural: it cannot outlive the invocation that acquired it, and it cannot be held across a mutation of the configuration state.

```rust
pub trait ChainConfigTrait {
    fn active_configuration(&self) -> Option<ActiveConfig<'_>>;

    // FR8 tentative/durable state operations (the lifecycle that drives them
    // stays in the blockchain; the state lives here). `payload` is the whole
    // chain-config block payload — content region plus FR7 content signature —
    // so the module derives the content boundary from the same envelope walk
    // the blockchain's Tier 1 check used.
    fn load_tentative(&mut self, payload: &[u8]) -> Result<(), ChainConfigError>;
    fn load_durable(&mut self, payload: &[u8]) -> Result<(), ChainConfigError>;
    fn promote_durable(&mut self) -> Result<(), ChainConfigError>;   // set-once
    fn discard_tentative(&mut self);
    fn tentative_content(&self) -> Option<&[u8]>;   // FR8 byte-identity compare
    fn durable_content(&self) -> Option<&[u8]>;     // FR17 commitment key
    fn is_durable_locked(&self) -> bool;
}

impl ActiveConfig<'_> {
    pub fn commitment(&self) -> Commitment;                        // Tentative | Durable
    pub fn inter_block_interval_ms(&self) -> u32;                  // FR45 (b), ms
    pub fn grace_period_window_ms(&self) -> u32;                   // FR47, ms
    pub fn block_size_limit(&self) -> u32;
    pub fn max_utxo_outputs(&self) -> u16;   // u16: the ceiling is the build's available-UTXO bitfield width (256), which a byte cannot express
    pub fn mining_reward(&self) -> u32;                            // FR36 (a); FR6 `mined_amount` must equal it
    pub fn with_chain_info(self, source: &'a dyn ChainInfoSource) -> Self;  // spec §4.6
    pub fn registration_price(&self) -> u64;               // no argument; a program may read chain-info
    // ... one argument-less accessor per registry entry
}
```

Three items from the earlier sketch are deliberately absent. FR7 signature validation is **not** on this trait: FR7 / FR69 make the content-signature check a state-free Tier 1 `CryptoTrait` check against the code-level trust anchor, which must run irrespective of configuration state. `initial_total_network_currency` is **not** a chain-config parameter at all — FR56 excludes it, and it is fixed by block #0 at genesis. And there is no `try_propose_change` governance path: configuration is locked for the lifetime of the chain, and no runtime change mechanism exists.

**Why a trait, not direct ownership in blockchain:**
- The configuration crate carries the FR56 mini-VM through `moonblokz-vm` — a domain-specific capability that does not belong in the core blockchain logic, and the substrate for the post-MVP smart-contract system.
- The blockchain must remain `no_std` no-alloc and minimal; keeping VM execution in separate crates keeps the blockchain lean.
- Trait-based decoupling lets the simulator and tests inject mock chain-configs trivially.

**Owned by Blockchain via generic param:** `X: ChainConfigTrait` (see §3.1 Blockchain struct definition). The blockchain calls `bc.chain_config.active_configuration()` and reads the parameters it needs from the returned handle, within the invocation that needs them.

**Consumers outside the blockchain.** The configuration content also carries parameters consumed by other subsystems — today the radio runtime-tuning parameters. They do not travel through the blockchain: the configuration module calls a mandatory generic `ConfigChangeSink` on every state transition, and the node runtime implements that sink, builds the radio snapshot from the handle's accessors, and publishes it over an `embassy_sync::watch::Watch`. The transport stays on the firmware side so that `embassy-sync` never enters the configuration crate's dependency graph, and the blockchain's single-outcome scheduling-pull pattern is untouched.

---

## 12. BLS deployment-tuning recipe (Step 8 — new)

When a deployment selects the BLS crypto backend, the default const-generic values (1000 nodes, 500 snake-chain window) **do not fit** the 264 KB SRAM ceiling once the radio `memory-config-medium` profile and each variant's own blockchain stack (§8; Core 1 until Story 12.1, Core 0's main stack since) are counted. The blockchain code does NOT need to change — tuning happens at the deployment binary's const-generic instantiation site, and for BLS it is mandatory rather than optional.

### 12.1 Tuning levers (most impactful first)

| Lever | Default → Tuned | RAM saved | Functional impact |
|---|---|---:|---|
| `MAX_NODES` | 1000 → 500 | −57 KB | Halves node-roster capacity; the build joins only chains with `max_node_count ≤ 500` (DEC-228). |
| `MAX_NODES` | 1000 → 250 | −86 KB | Quarter capacity. Suitable for small deployments. |
| `SNAKE_CHAIN_LENGTH_MAX` | 500 → 300 | −6.4 KB (available-UTXO bits) | Caps the chain `W` this build can join. |
| `MAX_BRANCH_COUNT` | 40 → 20 | −640 B | Less branch headroom; Collecting-phase may need quicker convergence. The minimum is 3 (§5). |
| `MAX_AGGREGATED_SIGNATURES` | 50 → 30 | In ApprovalAccumulator (DEC-236), 20 × (`MULTI_SIGNATURE_SIZE` + 1 B rank) + 40 × 4 B members: **Schnorr −1.5 KB**, `bls-min-sig` −1.1 KB, `bls-min-pk` −2.1 KB | Per ADR-015, must verify subgroup robustness. Such a build refuses every chain that leaves `required_support` at its default 40 (DEC-173); a chain it joins must declare 30 or less. |
| `MEMPOOL_COMPACT_BYTES` | 20160 → 12000 | −8 KB | Smaller mempool capacity; more frequent replenishment. |

**Note:** `MAX_AGGREGATED_SIGNATURES` tuning saves in proportion to `MULTI_SIGNATURE_SIZE` (64 / 48 / 96 B), because the accumulator keeps every held support's serialized signature until the approval evidence block is built (DEC-236).

### 12.2 RP2040 profiles per scheme

Built and measured in Story 6.17 (DEC-254) with the footprint probe (`footprint.py --scheme S`): each BLS variant fixes `MAX_NODES` at the largest count whose static RAM, its own blockchain stack (§8) and the rest of the §7.3 allocation fit 264 KB; `SNAKE_CHAIN_LENGTH_MAX` 500, `MAX_BLOCKS` 600 (654 since Story 9.6), `MAX_BRANCH_COUNT` 40 and `MAX_BLOCK_UTXO_OUTPUT` 256 stay. Re-fitted after Story 6.6's accumulator (356 → 330, 291 → 211), and `bls-min-sig` after Story 6.7's approval evidence check (330 → 258, Core 1 49 → 57 KiB; DEC-263). Since Story 12.1 the profiles live in the board binary, which instantiates the blockchain, and are fitted on its own build (DEC-297, DEC-300; table below).

| Profile | `MAX_NODES` | Blockchain stack (Core 0, required) | Blockchain task pool | Node flash (measured) | Margin (264 KB) |
|---|---:|---:|---:|---:|---:|
| Schnorr (default) | 1 000 | 37 270 B | 123 632 B | 239 216 B | 16 002 B ✅ |
| `bls-min-sig` | 258 | 61 140 B | 101 616 B | 312 780 B | 14 148 B ✅ |
| `bls-min-pk` | 211 | 72 650 B | 88 240 B | 308 444 B | 16 014 B ✅ |

The table is the node build with `logging` after Story 11.6 (2026-12-27). The probe model fitted 1 000 / 258 / 211 with margins 4 373 / 101 / 21 B. Story 12.1 re-fitted the node's own build to 800 / 240 / 95 (margins 779 / 827 / 203 B, DEC-297); Story 12.2's stack diet restored 1 000 / 258 / 211 exactly (DEC-300), the margins kept as headroom for the mempool link and the radio roots (largest fits 1 072 / 297 / 254). Since Story 7.3 the mempool is measured inside the pool (24 304 B, DEC-351; 23 280 B since Story 7.4, DEC-363), and the largest fits after Story 7.5 were 1 410 / 452 / 527 since Story 7.5 (1 436 / 451 / 524 before its node seed, DEC-377).

Story 9.6's 654 block slots (DEC-560) add 2 600 B of static RAM; its build has margins of 18 204 / 17 788 / 18 104 B (schnorr / `bls-min-sig` / `bls-min-pk`) and largest fits of 1 356 / 414 / 485 nodes, at 185 / 259 / 254 KB of flash. Node flash stays far inside the 728 KB left for code beside the block slots.

**`bls-min-pk` fits fewer nodes than `bls-min-sig` on the RP2040.** The earlier estimates (about 450–500 nodes min-sig, 700–800 min-pk; min-pk about 263 KB at 1 000 nodes) assumed a 24 KB Core 1 for both. Min-pk's hash-to-G2 signing (`process_genesis` 56 552 B) forces the deeper blockchain stack (70 against 57 KiB of Core 1 in the probe model; 72 380 against 57 410 B required on Core 0 since Story 12.2), which outweighs its halved key array: 211 nodes against 258. Min-pk is therefore not the better RP2040 BLS variant, as was expected.

### 12.3 Future optimization (NOT MVP)

A future architectural enhancement: **LRU public key cache**. Hot nodes' public keys stay in a small RAM cache (e.g. 100-200 slots = ~10-20 KB BLS), cold nodes only hold a reference to the block where the key lives. Storage read on cache miss. Could save ~70-80 KB on BLS deployments. Tracked as a follow-up, not in MVP. It is the key-RAM lever of a `bls-min-sig` build (96 B keys; `bls-min-pk` halves the array instead, DEC-247), and a cache of already validated keys also removes the per-use decompression and subgroup check: about 9 s instead of about 41 s for a 40-key aggregate check (QEMU-based estimate, DEC-248).

---

## 13. Refactor / implementation task list (Step 8 — finalized)

Tasks to bring the empty `moonblokz-blockchain` directory and the existing dependencies in line with this architecture:

| # | Task | Crate / location | Notes |
|---|---|---|---|
| 1 | Establish empty `moonblokz-blockchain/` directory for the new crate | filesystem | Greenfield scaffold; the new crate lives in its own directory. |
| 2 | Scaffold `moonblokz-mempool/` crate (new sibling) | filesystem | See §3.3 API surface. |
| 3 | Scaffold `moonblokz-vote/` crate (new sibling) | filesystem | See §3.4 API surface. |
| 4 | Scaffold `moonblokz-node-runtime/` crate | filesystem | embassy::select loop + radio↔blockchain glue. Built (12.1): boot, `NextCall` timer, local commands; the radio mapping follows. |
| 5 | Add three-type model to `moonblokz-chain-types` | existing crate | `Block` (Owned) + `BlockView<'_>` + `BlockBuilder` per FR61. Also Transaction triplet. |
| 6 | Rename `Block` → `BlockView` where applicable in chain-types | existing crate | Per Step 5 user directive: current `Block` is actually a view. |
| 7 | Radio-lib getter API additions | `moonblokz-radio-lib` | Expose radio-derived score input cleanly for vote sub-crate (per PRD FR55 `scoring_module` boundary). Open as O-015; owner Story 12.8 (DEC-530). |
| 8 | Size the blockchain task stack per scheme (Core 1: 32 / 57 / 70 KiB until Story 12.1; Core 0's main stack since, DEC-289) | node binary | Per §8 measurement (DEC-137, amended 2026-11-17 and 2026-11-23; DEC-254). |
| 9 | Initial scaffold for `moonblokz-configuration` crate | filesystem (placeholder) | Trait stub per §11 only; full BMAD later. |
| 10 | Wire all 4 new crates into `moonblokz-node-rp2040/Cargo.toml` | existing | Add `moonblokz-blockchain` + `moonblokz-mempool` + `moonblokz-vote` + `moonblokz-node-runtime` path deps. Built (12.1) for the runtime (which brings blockchain and vote) and crypto; the mempool joins through `moonblokz-blockchain`, a `Blockchain` field, built (7.3, DEC-351). |

---

## 14. Decisions log (consolidated)

Selected high-impact decisions from the Step 5 + Step 6 + Step 7 iterations:

| # | Decision | Rationale |
|---|---|---|
| 1 | Single-outcome scheduling-pull API pattern | Radio queue overflow prevention; FR-defined delays self-rate-limit |
| 2 | Node runtime as a separate `moonblokz-node-runtime` crate | Embassy runtime ownership separation; blockchain stays sync no_std |
| 3 | Three-type model (Owned / View / Builder) for Block + Transaction | Outcome enums stay ~16 B (borrow) not 2 KB (owned) |
| 4 | Mempool + vote extracted into separate sub-crates | FR30 + FR55 (`scoring_module` boundary); clean concern separation |
| 5 | Const-generic Blockchain\<C, S, X, MAX_NODES, ...\> | Compile-time configuration without alloc |
| 6 | Crypto handle stored on Blockchain, sign happens inside blockchain | FR68 — blockchain holds trait handle, never raw key bytes |
| 7 | BlockEntry array of structs (AoS) with co-located available-UTXO bits | ADR-016 alignment; lifecycle coupling; ~3 KB harmless side-branch waste |
| 8 | No `storage_index` field in BlockEntry | `blocks[i] ⟷ storage_index = i` 1:1 |
| 9 | `head_idx == u32::MAX` / `sequence == u32::MAX` as empty-slot sentinels | Saves count field; FR53 already rejects u32::MAX-based chain extension |
| 10 | `tail_or_connection_idx` overlaid in ChainHeadEntry | State-dependent semantics; saves 480 B / 40 entries |
| 11 | NodeInfo SoA layout | Saves ~4 KB padding vs. AoS; consistent with vote crate |
| 12 | Lifecycle phase as 1-byte field directly on Blockchain | No separate LifecycleState struct (single field doesn't justify it) |
| 13 | ~~SchedulerState conditional deadlines as `Option<u64>`~~ **Superseded by DEC-454 (2026-12-06):** the FR46 deadlines are computed at each call from event-time state and configuration, none stored (§6.7) | Every deadline is a function of values the module keeps for other reasons (DEC-139 rule 3); "not scheduled" is a term that returns no instant, and the earliest term is the `NextCall` |
| 14 | Block-creation + grace-period deadlines network-wide-consistent | *Superseded by DEC-407 (2026-12-01):* every deadline is local; the grace origin is DEC-186's local `t_exp`, and grace admission never affects validity (DEC-183) |
| 15 | `moonblokz-configuration` (+ `moonblokz-vm`) as separate crates | FR56 mini-VM capability doesn't belong in core blockchain; designed in the [Configuration Module Specification](./moonblokz-configuration-specification.md) |
| 16 | Chain-lib hosting task gets the Core 1 stack, sized per scheme: 32 KiB Schnorr (was 6 KB, then 24 KB), 57 KiB `bls-min-sig` (49 KiB until Story 6.7), 70 KiB `bls-min-pk`; since Story 12.1 it runs on Core 0's main stack, gated at 1.25 × the node-ELF peak (DEC-289) | §8 measured peaks: `process_genesis`, with `bls-min-sig` the FR3 pass since Story 6.7 (DEC-137, DEC-254, DEC-263) |
| 17 | Feature-gated introspection getters (`#[cfg(feature = "introspection")]`) | FR65 production binary minimal; simulator/CLI enable for observability |
| 18 | ~~Three separate `initialize_*` constructors (genesis / join / restart)~~ **Superseded:** a single in-place constructor `init` for every node + role-specific follow-ups (genesis = `process_genesis`). Distinct precondition contracts remain, now as follow-ups rather than constructors. Join and restart share `initialize_from_storage` (Story 5.10). | — |
| 19 | ~~Genesis two-block bootstrap split across `initialize_genesis` + next `on_tick`~~ **Superseded:** `process_genesis` builds **both** Block #0 and Block #1 in one call and returns both for radio broadcast; there is no `GenesisChainConfigCreated` tick effect. New reject reason `GenesisRejectReason::StorageNotEmpty` guards re-genesis of a non-empty chain. The return is a plain `Result<GenesisBlocks, GenesisRejectReason>` — a bare `GenesisBlocks { block_zero, block_one }` struct (no `Rejected` variant; refusal is the `Err`) and **no `NextCall`/`now`**: genesis is one-per-chain with no immediately-scheduled follow-up, so it is kept out of the single-outcome scheduling-pull pattern. | — |
| 20 | `node_zero_pk` is an `init` parameter on every boot path | Bootstrap of trust: it must come from an out-of-band trusted source (baked into firmware); corrupted storage cannot forge the trust anchor |
| 21 | Entropy: one plain seed parameter, `node_seed: [u8; 32]` since Story 7.5 (was `prng_seed: u64`) | The node runtime produces the seed, key-derived and fresh per boot (DEC-377; on the RP2040 the key plus `RoscRng`, DEC-296); the blockchain derives a sub-seed per consumer and stores no root (§2.3) |
| 22 | `ApprovalAccumulator` fixed `MAX_BLOCK_SIZE` buffer (~2 KB), crypto-agnostic — **superseded by DEC-195 / DEC-236** | The DEC-194 weights need the complete signer set, so the accumulator keeps the ranked subgroup and `r_eff` serialized supports and aggregates once at build time (§6.5) |
| 23 | `SNAKE_CHAIN_LENGTH_MAX` is a capacity, not the window length | `W` must be identical on every node of a chain, so it is chain configuration (FR56); a node cannot resize compile-time arrays from chain content, so the const generic bounds it and acceptance checks `W ≤ SNAKE_CHAIN_LENGTH_MAX` (2026-08-14) |
| 24 | No `VERIFICATION_HORIZON` const generic | `H` is bounded by the chain-configured `W` (`H ≤ W`; `H < W` since DEC-207), so a build-time `H` could not honour it; the unused generic was removed with Story 5.11 (2026-10-08). Since DEC-160 `H` is itself chain configuration (ID 30) |

---

## 15. Risks & open items

| Risk | Severity | Mitigation |
|---|---|---|
| BLS does not fit at the 1000-node default with the ~60 KB radio medium profile and its own Core 1 stack | Medium-High | Resolved by the measured §12.2 profiles (Story 6.17, DEC-254; re-fitted after Stories 6.6 and 6.7): `MAX_NODES` 258 (`bls-min-sig`) and 211 (`bls-min-pk`), margins of 101 B and 21 B; re-fitted by Story 12.1 on the node's own build to 800 / 240 / 95 (DEC-297) and restored by Story 12.2 to 1 000 / 258 / 211 with margins 3 649 / 4 499 / 2 857 B (DEC-300); growth in a counted consumer beyond those margins (for example the mempool, counted at its ~24.3 KB estimate until it is linked) lowers the count |
| Blockchain still reads the fixed-value chain-config stub, not `moonblokz-configuration` | Medium | Both crates exist and carry the §11 surface; the blockchain's path-dep migration is its own change, held to a behaviour-neutrality bar |
| Blockchain-task stack peak grows past its budget (Core 1 32 / 57 / 70 KiB until Story 12.1; Core 0's main stack since, DEC-289) as Epics 6–10 deepen the call graph | Medium | §8: re-measure on material call-graph changes — since Story 12.1 on the node ELF with `footprint.py` (DEC-137, DEC-297) |
| ~~`MAX_AGGREGATED_SIGNATURES` / `MULTI_SIGNATURE_SIZE` const values not yet ratified~~ **Resolved:** `moonblokz-crypto` fixes `MAX_AGGREGATED_SIGNATURES = 50` for every backend and `MULTI_SIGNATURE_SIZE` at 64 B (Schnorr) / 48 B (`bls-min-sig`) / 96 B (`bls-min-pk`); chain-config `required_support` is refused at acceptance above the backend limit ([Configuration Module Specification](./moonblokz-configuration-specification.md) §6 check 3) | — | — |
| Simulator blockchain integration not yet implemented | Out-of-scope (post-MVP) | §10 confirms architectural compatibility; integration is separate work |

---

## 16. Next steps (post-Step 8)

1. Execute §13 refactor task list (10 items). Each task can be done independently except #5/#6 (chain-types changes block #4, #2, #3).
2. Begin `moonblokz-blockchain` implementation from the §3-§6 spec. Recommended starting order:
   - Scaffold const-generic Blockchain struct + outcome enums (§3)
   - Implement `blocks.rs` + `chain_heads.rs` (data layer)
   - Implement `lifecycle.rs` + `scheduler.rs` (orchestration)
   - Implement `intake.rs` + `staged_validation.rs` (Tier 1 first, then 2, then 3)
   - Implement `reconciliation.rs` (most complex; depends on all of the above)
   - Implement `creator.rs` + `approval.rs` + `api/query.rs`
3. Scaffold `moonblokz-configuration` and `moonblokz-vm` per [Configuration Module Specification](./moonblokz-configuration-specification.md), which covers FR7, FR8, FR17 and FR56 in depth.
4. Plan `moonblokz-radio-simulator` blockchain integration as a separate workstream once node firmware is functional.

_(PRD reconciliation tasks for FR10, FR43, FR64 were completed on 2026-06-17 — both `_bmad-output/planning-artifacts/prd.md` and `moonblokz-info/moonblokz-blockchain-prd.md` now carry `Implementation annotation (architecture 2026-06-17)` paragraphs at the three FRs.)_

---

## Appendix A — Working artifacts (preserved)

| Artifact | Content |
|---|---|
| `step5-architecture.html` | Crate-split architecture, mempool API (10 sections), vote API, PRNG hierarchy, 4 sequence diagrams (FR14, FR45, FR23, FR43), Step 5 refactor task table |
| `step6-architecture.html` | Internal module structure (15+1 modules), const generic catalog, full sized data structure catalog (10 sub-sections with bit-level layouts), per-module detail with API signatures, 264 KB SRAM budget breakdown, stack frame analysis, Step 6 decisions table |
| `step7-architecture.html` | FR1-FR69 coverage matrix (8 sub-tables), gap analysis, RAM-budget recheck with arithmetic verification, stack-frame scenario analysis, FR62 simulator-compatibility check, risks & Step 8 prep |

These HTML artifacts contain the full Mermaid diagrams, data-layout tables, and intermediate reasoning preserved across the architecture iteration. This `architecture.md` is the consolidated reference; the HTMLs are the iteration history.
