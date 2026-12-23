# MoonBlokz Storage Algorithm Model

## Purpose of This Document

This document provides a formal, algorithm-oriented description of the current MoonBlokz storage behavior as implemented in `moonblokz-storage`, with the block and hash contract grounded explicitly in `moonblokz-chain-types`.

Its purpose is to capture:

- the current public storage API contract,
- the formal control-plane record model,
- the canonical block and hash constraints that storage relies on,
- the indexed block-storage rules,
- the backend-specific geometry and integrity behavior,
- the error outcomes that chain logic can rely on,
- and the exact limits of what the current crate still does not define.

This file is the **primary knowledge-base document for the current formal storage model**.

- Use [moonblokz-storage-prd.md](./moonblokz-storage-prd.md) for the authoritative FR1–FR55 / NFR1–NFR20 catalog that defines the required storage capabilities.
- Use [moonblokz-storage-architecture.md](./moonblokz-storage-architecture.md) for the authoritative crate-split, backend feature model, naming and structure patterns, and data-structure contracts that this formal model realizes.
- Use [moonblokz-storage-concept.md](./moonblokz-storage-concept.md) for the higher-level explanation of why the storage crate is shaped this way and how it differs from the earlier article framing.
- Use [moonblokz-storage-implementation.md](./moonblokz-storage-implementation.md) for engineering consequences of the current crate structure, feature model, mock-flash strategy, and backend implementation details.

## Source Basis

This document is grounded primarily in the current repositories, especially:

- `moonblokz-storage/src/lib.rs`
- `moonblokz-storage/src/error.rs`
- `moonblokz-storage/src/types.rs`
- `moonblokz-storage/src/backend_memory.rs`
- `moonblokz-storage/src/backend_rp2040.rs`
- `moonblokz-storage/src/conformance.rs`
- `moonblokz-storage/README.md`
- `moonblokz-storage/Cargo.toml`
- `moonblokz-chain-types/src/lib.rs`
- `moonblokz-chain-types/src/block.rs`
- `moonblokz-chain-types/src/hash.rs`
- `moonblokz-chain-types/src/error.rs`
- `moonblokz-chain-types/docs/block-data-structure.md`
- `moonblokz-chain-types/README.md`

Where the earlier Part VIII article and the current code differ, this file treats the current code as authoritative.

## Scope and Limits

This file captures the algorithmic structure explicitly visible in the current crate, including:

- compile-time backend selection rules,
- control-plane serialization and validation behavior,
- canonical block-size and hash constraints from `moonblokz-chain-types`,
- deterministic capacity and index-boundary behavior,
- the current memory-backend slot model,
- the current RP2040 page/slot/hash model,
- startup-time control-plane repair behavior,
- and backend conformance expectations visible in tests.

It does **not** attempt to define:

- chain-policy index assignment,
- `snake_chain` retention policy,
- flash wear-lifetime calculations beyond what is implicit in the current page-erase design,
- a complete runtime scan algorithm for node boot reconstruction,
- or any future backend behavior not implemented in the current repositories.

## Core Terminology Used in This Document

To keep the three storage knowledge-base files aligned, this document uses the following terms consistently:

- **StorageTrait** — the synchronous public storage contract.
- **storage_index** — the canonical external index used for block placement and retrieval.
- **Control plane** — the replicated node-local metadata record.
- **Control-plane replica** — one persisted copy of the control-plane record.
- **Block plane** — the indexed area used for storing blockchain blocks.
- **Slot** — one indexed block-storage location.
- **Canonical block bytes** — the `serialized_bytes()` view exposed by `Block`.
- **Canonical block hash contract** — the `calculate_hash(&[u8]) -> [u8; HASH_SIZE]` contract from `moonblokz-chain-types`.
- **Page** — one RP2040 erase/write unit of 4096 bytes.
- **Slot mapping** — the deterministic mapping from `storage_index` to page-local coordinates on RP2040.

## Algorithmic Problem Statement

The current storage crate must solve the following combined problem:

1. initialize a deterministic persistent storage region,
2. preserve a replicated control-plane record with corruption and compatibility checks,
3. persist blocks at externally chosen integer indexes,
4. retrieve blocks from those indexes with explicit typed outcomes,
5. preserve one stable public contract across multiple backend implementations,
6. remain compatible with embedded `no_std` synchronous integration,
7. and do all block persistence against the canonical block and hash rules defined in `moonblokz-chain-types`.

## Section A — Canonical Chain-Types Constraints Used by Storage

## A1. Canonical block constants

The current storage implementation relies on these chain-types constants:

- `MAX_BLOCK_SIZE = 2015` on the reference tier (the build selects it by the chain-types size-tier feature `block-size-2015`; DEC-220, DEC-419, DEC-425)
- `HEADER_SIZE = 58 + SIGNATURE_SIZE`: 122 / 106 / 154 with Schnorr / `bls-min-sig` / `bls-min-pk` (DEC-251; built in Story 6.17)
- `MAX_PAYLOAD_SIZE = MAX_BLOCK_SIZE - HEADER_SIZE`: 1893 / 1909 / 1861 on the reference tier
- `HASH_SIZE = 32`

These are not storage-local conventions. They are canonical upstream contracts.

## A2. Canonical block validity constraints

`Block::from_bytes(bytes)` currently accepts input only if:

1. `bytes.len() >= HEADER_SIZE`,
2. `bytes.len() <= MAX_BLOCK_SIZE`,
3. the parsed block structure is valid,
4. and specifically the version byte is non-zero.

The current `validate_structure()` implementation enforces:

- block length must be at least `HEADER_SIZE`,
- block version must be non-zero.

## A3. Empty-slot invariant inherited from chain-types

The chain-types crate explicitly reserves `version == 0` for storage empty-slot markers.

Therefore storage may safely rely on the invariant:

- any valid MoonBlokz block has first byte `!= 0`.

This invariant directly underpins empty-slot detection in the memory backend.

## A4. Canonical hash contract

The chain-types crate defines:

- typed object hash methods (`Block::hash()`, `BlockView::hash()`, `TransactionView::hash()`, and owned transaction builders' `hash()` methods),
- `calculate_hash(input: &[u8]) -> [u8; HASH_SIZE]` as the raw-byte SHA-256 helper behind those methods,
- fixed `HASH_SIZE = 32`.

Storage must treat this as the canonical hashing contract rather than defining a storage-local hash algorithm. For storage-integrity metadata over fixed slot byte ranges, storage may call `calculate_hash` directly because the hashed byte range is deliberately storage-specific rather than a typed block identity.

## Section B — Compile-Time Structural Rules

## B1. Backend exclusivity rule

At most one backend feature may be enabled at compile time:

- `backend-memory`
- `backend-rp2040`

Compilation fails if more than one backend feature is enabled. Enabling none is legal: a crate that only consumes `StorageTrait` (the blockchain) selects no backend, and the final binary selects exactly one — the node firmware `backend-rp2040`, host tests and the simulator `backend-memory`. A library that selected one would unify with, and collide with, the binary's choice (2026-10-09).

## B2. Canonical backend alias rule

`MoonblokzStorage<const STORAGE_SIZE: usize>` is a type alias to the selected backend, defined only when one is selected:

- memory backend when `backend-memory` is selected,
- RP2040 backend when `backend-rp2040` is selected.

## B3. Public constant set

The current public constants include:

- `INIT_PARAMS_SIZE = 100`
- `CONTROL_PLANE_COUNT = 3`
- `CONTROL_PLANE_VERSION = 1`

These constants are part of the storage contract because the control-plane record and API behavior depend on them.

## Section C — Public API Contract

## C1. `StorageTrait` operations

The current public contract exposes exactly these methods:

1. `init(private_key, own_node_id, init_params)`
2. `save_block(storage_index, block, flag)` — the flag is one caller-owned bit persisted in the same write as the block; storage gives it no chain meaning (FR43), and the blockchain uses it as the block's signatures-accepted flag (DEC-420)
3. `read_block_into(storage_index, out) -> Result<bool, StorageError>` — the read each backend implements: it fills the caller's `MAX_BLOCK_SIZE` buffer, so a read costs the caller exactly one block-sized buffer, and returns the slot flag only after the slot's integrity check; `read_block(storage_index)` is a provided method over it that returns an owned `Block` and drops the flag
4. `mark_block(storage_index)` — marks a saved slot in place, by one program without an erase; the caller marks a slot that holds a block (ST-FR55, DEC-581)
5. `is_marked(storage_index) -> Result<bool, StorageError>` — reads the slot's mark alone, one byte and no integrity check
6. `capacity()`
7. `set_chain_configuration(block)`
8. `load_control_data()`

One further call is a method of each backend struct, not of `StorageTrait`: `load_private_key()` returns the persisted key for the node runtime → crypto path (FR54). A consumer that holds only `S: StorageTrait`, such as the blockchain module, cannot call it (BC-FR68; DEC-267).

## C2. Public return model

`load_control_data()` returns `ControlPlaneData` with:

- `own_node_id: u32`
- `init_params: [u8; INIT_PARAMS_SIZE]`
- `chain_configuration: Option<Block>`

It returns no private key (FR11). `load_private_key() -> Result<[u8; PRIVATE_KEY_SIZE], StorageError>` reads the same first valid replica, with the same errors and the same replica repair (FR54). Inside each backend the key and `ControlPlaneData` travel together in a crate-private record, so replica repair and `set_chain_configuration`'s rewrite keep the key; the persisted layout is unchanged.

## C3. Public error categories

The current public error model is:

- `InvalidIndex`
- `BlockAbsent`
- `IntegrityFailure`
- `ControlPlaneUninitialized`
- `ChainConfigurationAlreadySet`
- `ControlPlaneCorrupted`
- `ControlPlaneIncompatible`
- `InvalidConfiguration`
- `BackendIo { code }`

These are the main typed outcomes chain logic must reason about.

## Section D — Control-Plane Formal Model

## D1. Control-plane record fields

Both current backends serialize a logically equivalent control-plane record containing:

1. control-plane version (`u8`)
2. persisted private-key-size field (`u8`)
3. private key bytes (`[u8; PRIVATE_KEY_SIZE]`)
4. own node ID (`u32`, little-endian)
5. persisted init-params-size field (`u8`)
6. init parameter bytes (`[u8; INIT_PARAMS_SIZE]`)
7. persisted `MAX_BLOCK_SIZE` field (`u32`, little-endian; bytes 139..143 with a 32-byte private key)
8. reserved chain-configuration block space (`[u8; MAX_BLOCK_SIZE]`)
9. CRC32 checksum (`u32`, little-endian)

## D2. Control-plane validity conditions

A control-plane replica is accepted only if all of the following hold:

1. the replica is not interpreted as uninitialized,
2. the stored CRC32 matches the recomputed CRC32,
3. the stored control-plane version equals `CONTROL_PLANE_VERSION`,
4. the stored private-key-size field matches the current `PRIVATE_KEY_SIZE`,
5. the stored init-params-size field matches the current `INIT_PARAMS_SIZE`,
6. the stored `MAX_BLOCK_SIZE` matches the current runtime `MAX_BLOCK_SIZE`,
7. if a chain-configuration block is present, it parses successfully as `Block`.

This is layout version 1 (`CONTROL_PLANE_VERSION = 1`). The `MAX_BLOCK_SIZE` field was widened from `u16` to `u32` on 2026-11-10 without a version bump, because no device holds a chain (DEC-226). A record in the earlier 2-byte layout, or the reverse, fails condition 2 — its CRC sits at another offset and is checked before the version — so it loads as `ControlPlaneCorrupted`, not `ControlPlaneIncompatible`, and the node re-initializes destructively. Story 12.4's tier change (`MAX_BLOCK_SIZE` 2016 → 2015) also kept version 1: no format version is raised before a live chain exists (DEC-430). The record's size moves with `MAX_BLOCK_SIZE`, so a 2016-era record fails condition 2 the same way, and the node waits for `/I_`, which erases the region; rollback is re-flashing the earlier firmware and re-initializing, with no migration. From the first release the version-1 layout is fixed.

## D3. Control-plane uninitialized conditions

### Memory backend

A replica is treated as uninitialized if all bytes in the serialized record are zero.

### RP2040 backend

A replica is treated as uninitialized if the serialized record bytes are either:

- all zero,
- or all `0xFF`.

## D4. Control-plane load and repair algorithm

The current load algorithm for both backends is conceptually:

1. iterate replicas in deterministic replica-index order,
2. attempt to deserialize each replica,
3. remember the first valid record,
4. track invalid replica indexes,
5. if no valid record exists:
   - return `ControlPlaneUninitialized` if all replicas are uninitialized,
   - otherwise prefer `ControlPlaneIncompatible` if any incompatible replica was seen,
   - otherwise return `ControlPlaneCorrupted`,
6. if a valid record exists:
   - return that record,
   - and rewrite invalid replicas from the first valid record as best-effort repair.

## D5. Control-plane write behavior

### `init(...)`

Both backends write a control-plane record with:

- private key set,
- own node ID set,
- init params set,
- `chain_configuration = None`.

### `set_chain_configuration(block)`

1. load current valid control-plane record,
2. if `chain_configuration` is already `Some`, return `ChainConfigurationAlreadySet`,
3. otherwise reconstruct the input through canonical block bytes,
4. store it as `Some(block)`,
5. write the updated record to all replicas.

On the rp2040 backend the same result is produced on bytes, with no decoded record and no block copy, to keep it off the node's deepest stack path (Story 12.2, DEC-299): classify every replica with the shared entry validator, re-read the first valid one into the page buffer, validate that read again (a mismatch is `ControlPlaneCorrupted`, nothing written), and zero its page tail; on AlreadySet (or a block that does not parse, 213) repair the invalid replicas with that page and refuse; otherwise zero the chain-config region, copy the block's bytes, recompute the CRC, and write every replica once (a `None` region is written all zero on every path). The persisted bytes are identical.

## Section E — Memory Backend Formal Model

## E1. Capacity rule

For `MemoryBackend<const STORAGE_SIZE: usize>`:

- control-plane reserved bytes = `CONTROL_PLANE_COUNT * CONTROL_PLANE_ENTRY_SIZE`
- slot size = `MAX_BLOCK_SIZE + 1`: the block area, then the one-byte flag (DEC-427)
- effective block-slot count =
  `floor((STORAGE_SIZE - control_plane_reserved_bytes) / (MAX_BLOCK_SIZE + 1))`
  when positive, otherwise `0`
- remainder bytes are unused.

With the reference tier's `MAX_BLOCK_SIZE = 2015`, a slot is 2016 B, so slot geometry follows the canonical block-size contract directly. The memory backend stores no hash, so its slot is smaller than the RP2040 slot; each backend counts its own slot.

## E2. Empty-slot rule

A memory-backend slot is treated as empty if `slot[0] == 0`.

This is valid only because the chain-types contract guarantees that a valid block must have non-zero version.

## E3. Save algorithm

For `save_block(storage_index, block, flag)`:

1. validate `storage_index < capacity`, else return `InvalidIndex`,
2. compute slot byte range,
3. obtain canonical serialized block bytes through `block.serialized_bytes()`,
4. if serialized length exceeds `MAX_BLOCK_SIZE`, return `BackendIo { code: 1 }`,
5. zero the whole slot,
6. copy block bytes to the beginning of the slot,
7. write the flag byte at offset `MAX_BLOCK_SIZE`: bit 0 the flag, the seven bits above it ones, so the slot is unmarked (`0xFF` set, `0xFE` clear; DEC-581).

## E4. Read algorithm

For `read_block_into(storage_index, out)`:

1. validate `storage_index < capacity`, else return `InvalidIndex`,
2. compute slot byte range,
3. if `slot[0] == 0`, return `BlockAbsent`,
4. check that the block area (the first `MAX_BLOCK_SIZE` bytes) frames a block,
5. if it does not, return `BackendIo { code: 2 }`,
6. otherwise copy the block area into `out` and return bit 0 of the flag byte; the mark bits above it are no error, whatever they are.

`mark_block` clears the seven upper bits of the flag byte; `is_marked` answers as in F10, and `false` for an empty slot, whose bytes are all zero here.

## E5. Practical meaning of memory-backend parseability

Because the memory backend checks the slot's full fixed block area with `BlockView::from_bytes` (the same framing rules `Block::from_bytes` applies), successful parseability depends on current chain-types rules:

- the full block-area length is acceptable because it is exactly `MAX_BLOCK_SIZE`,
- version byte must be non-zero,
- the slot content must still be structurally acceptable to the canonical block parser.

This means the memory backend currently treats a stored block as valid if it remains parseable as a canonical block in the fixed slot representation.

## E6. Integrity behavior boundary

The memory backend does **not** maintain a stored block hash alongside each slot.

Its practical block-validity model is therefore:

- empty-slot detection,
- plus parseability of stored slot bytes,
- not RP2040-style explicit hash revalidation.

## Section F — RP2040 Backend Formal Model

## F1. Core geometry constants

The RP2040 backend defines:

- `FLASH_PAGE_SIZE = 4096`
- `RP2040_DEFAULT_FLASH_SIZE = 2 * 1024 * 1024`
- `SLOT_FLAG_OFFSET = MAX_BLOCK_SIZE = 2015`
- `SLOT_HASH_OFFSET = MAX_BLOCK_SIZE + 1 = 2016`
- `SLOT_SIZE_BYTES = MAX_BLOCK_SIZE + 1 + HASH_SIZE = 2048`
- `CONTROL_PLANE_RESERVED_BYTES = CONTROL_PLANE_COUNT * FLASH_PAGE_SIZE = 12288`
- `BLOCKS_PER_PAGE = floor(FLASH_PAGE_SIZE / SLOT_SIZE_BYTES) = 2`

So with the current chain-types contracts, each RP2040 flash page stores exactly two block slots, each with the full 32 B hash and the one-byte flag (DEC-419, DEC-427; built in Story 12.4).

## F2. Compile-time geometry guards

Compilation fails if either of these would be false:

- `BLOCKS_PER_PAGE >= 1`
- `CONTROL_PLANE_ENTRY_SIZE <= FLASH_PAGE_SIZE`

## F3. Valid backend-construction condition

The RP2040 backend requires `data_storage_start_address` to be page-aligned.

If `data_storage_start_address % FLASH_PAGE_SIZE != 0`, construction or initialization returns `InvalidConfiguration`.

## F4. Capacity rule

The current RP2040 capacity algorithm is:

1. `available_bytes = RP2040_FLASH_SIZE - data_storage_start_address` (saturating)
2. `block_storage_bytes = available_bytes - CONTROL_PLANE_RESERVED_BYTES` (saturating)
3. `usable_pages = floor(block_storage_bytes / FLASH_PAGE_SIZE)`
4. `capacity = usable_pages * BLOCKS_PER_PAGE`

## F5. Slot-mapping rule

For any valid `storage_index`:

- `page_index = floor(storage_index / BLOCKS_PER_PAGE)`
- `slot_index = storage_index % BLOCKS_PER_PAGE`
- `byte_offset_in_page = slot_index * SLOT_SIZE_BYTES`

The page flash address is:

`data_storage_start_address + CONTROL_PLANE_RESERVED_BYTES + page_index * FLASH_PAGE_SIZE`

## F6. RP2040 save algorithm

For `save_block(storage_index, block, flag)`:

1. validate `storage_index < capacity`, else return `InvalidIndex`,
2. map index to page and slot coordinates,
3. read the whole containing page into the page buffer,
4. zero the target slot region,
5. copy canonical block bytes into the block portion of the slot,
6. write the flag's value, 0 or 1, at `SLOT_FLAG_OFFSET`,
7. compute `calculate_hash()` over `[0, SLOT_HASH_OFFSET)`, the fixed `MAX_BLOCK_SIZE` block region and the flag's value, and store it in the slot hash area,
8. set the seven bits above the flag to ones, so the slot is unmarked (`0xFF` set, `0xFE` clear; DEC-581),
9. erase the whole flash page,
10. write back the full page buffer: the neighbour slot keeps its raw flag byte, its mark included.

## F7. RP2040 read algorithm

For `read_block_into(storage_index, out)`:

1. validate `storage_index < capacity`, else return `InvalidIndex`,
2. map index to page and slot coordinates,
3. read the containing page into the page buffer,
4. extract the target slot bytes,
5. if all slot bytes are `0xFF`, return `BlockAbsent`,
6. read stored hash from the slot hash area,
7. reduce the flag byte to its bit 0, then recompute the hash over the fixed `MAX_BLOCK_SIZE` block area and that value, in place in the page buffer,
8. if hashes differ, return `IntegrityFailure`,
9. check that the block area frames a block,
10. if it does not, return `IntegrityFailure`,
11. otherwise copy the block area into `out` and return the flag.

## F8. Practical meaning of RP2040 hash verification

The RP2040 backend hashes the fixed 2015-byte block area and the flag byte (2016 B of input), not merely `block.serialized_bytes()` length.

So the stored RP2040 hash is currently a hash of the persisted fixed-size canonical block region and its flag as stored in the slot: a corrupted flag fails the slot like any other corrupted byte, so corruption cannot turn a clear flag into a set one (DEC-427). The flag enters the hash as its value, 0 or 1: the upper seven bits of its byte are the slot's mark, which is programmed later and lies outside the hash (DEC-581).

It therefore verifies storage-slot integrity, not merely the logical serialized prefix in isolation.

## F9. Practical meaning of RP2040 overwrite behavior

Because one slot write rewrites the containing 4096-byte page, the current RP2040 behavior is page-granular in flash even though the public API is slot-granular.

The flag rides in that same page program, and the API offers no flag-only write or read, so the flag costs no extra erase or program and never exists without its block (DEC-420, DEC-426).

## F10. RP2040 mark algorithm

`mark_block(storage_index)`: validate the index, then program `0x01` over the slot's flag byte, without an erase. A program only clears bits, so the seven upper bits become zero and the flag bit stays. Marking again changes nothing. The slot's own next save clears the mark (DEC-581).

`is_marked(storage_index)`: validate the index, read the flag byte, and answer `true` when at least four of its seven upper bits are zero. Four flipped bits are needed to lose a mark or to gain one. An erased slot is unmarked.

Checked on an RP2040 board in both slots of a sector, over a chip reset and a power-cycle (2026-12-23).

## Section G — `init()` Semantics

## G1. Memory backend `init()`

The memory backend:

1. validates control-plane capacity,
2. fills the entire storage byte array with zero,
3. serializes a fresh control-plane record with no chain configuration,
4. writes that same record to all control-plane replicas.

## G2. RP2040 backend `init()`

The RP2040 backend:

1. validates page alignment of the configured start address,
2. computes the flash pages from `data_storage_start_address` to end of configured storage,
3. erases every one of those pages,
4. builds a fresh control-plane record with no chain configuration,
5. writes that record to all control-plane replicas.

## Section H — Backend I/O Code Map

The current public `BackendIo { code }` map includes:

### Memory backend runtime codes

- `1` — oversized block input during save path
- `2` — parse failure for stored slot bytes on read path

### RP2040 runtime codes

- `210` — flash page read failed
- `211` — flash page erase failed
- `212` — flash page write failed
- `213` — unexpected RP2040 save-path backend branch or save-path encoding failure branch
- `220` — flash page read failed during retrieve path

### RP2040 mock-flash test codes

- `230` — mock flash read out of bounds
- `231` — mock flash erase range invalid or out of bounds
- `232` — mock flash write out of bounds

## Section I — Conformance Behavior Visible in Tests

The shared conformance tests assert at least the following cross-backend public semantics:

- successful save/read round trip,
- `BlockAbsent` for empty valid slots,
- `InvalidIndex` for reads and writes at or above capacity,
- capacity boundary consistency,
- mixed startup-scan outcomes where some indexes are populated and others absent.

This means backend parity in the current repository should be understood primarily at the level of **public typed storage semantics**, not necessarily identical internal integrity mechanisms.

## Section J — Explicit Current Boundaries

The current crates do **not** formally define:

- how `storage_index` values are assigned by chain logic,
- how a full boot scan should stop or continue across large index ranges,
- how retained-chain policy relates to slot reuse,
- whether `IntegrityFailure` should trigger automatic recovery from network at higher layers,
- or how future backends must replicate the RP2040 slot-hash layout specifically.

These questions remain outside the current formal storage contract.

## Related Documents

- [`moonblokz-storage-concept.md`](./moonblokz-storage-concept.md) — conceptual overview of the storage subsystem.
- [`moonblokz-storage-architecture.md`](./moonblokz-storage-architecture.md) — authoritative architecture (const-generics, layout).
- [`moonblokz-storage-prd.md`](./moonblokz-storage-prd.md) — authoritative storage requirements.
- [`moonblokz-storage-implementation.md`](./moonblokz-storage-implementation.md) — implementation-facing storage details.
- [`moonblokz-system-constraints.md`](./moonblokz-system-constraints.md) — gathers block-size and flash-geometry limits among cross-cutting limits.
