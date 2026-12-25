# MoonBlokz Configuration Module Specification — Authoritative

Ratified 2026-08-14.

This document specifies the `moonblokz-configuration` crate and its companion `moonblokz-vm` crate: the wire format of chain-configuration content, the shared parameter registry, the resolution model, the execution model of the mini virtual machine, the commitment lifecycle, and the integration surfaces towards the blockchain, the radio subsystem, and the host-side tooling.

It is the **authoritative source** for those two crates, in the same sense as the blockchain and storage Architecture Decision Documents are for theirs: any other knowledge-base document that describes the chain-config wire format, a parameter identifier, the resolution model, the VM execution model, or the configuration commitment surface defers to this one, and divergence from it is evidence of a knowledge-base inconsistency. Where its ratification changed decisions recorded elsewhere, those documents were amended in the same change rather than left to diverge; this specification therefore carries no divergence register of its own.

Both crates now exist. The specification was written ahead of them, and the remaining implementation work — wiring the blockchain onto the module, the FR7 / FR8 commitment lifecycle, restart equivalence, and threading the chain-configured `W` — is planned as Epic 5 Stories 5.8–5.11 of the blockchain BMAD flow.

---

## 1. Purpose and scope

A MoonBlokz chain must run with parameters that are identical on every node. Some of those parameters are plain constants; others are more usefully expressed as a function of chain state — a registration price that grows with the size of the network, for example. Both kinds must resolve to the same value on every node that holds the same chain, and neither may be a local tuning knob, because a divergence in these values is a divergence in validation outcome.

The configuration module owns that resolution. It parses the configuration content carried by chain-config blocks (`payload_type=3`), holds the tentative and durable commitment state, resolves every parameter through a fixed registry of code-baked defaults, and evaluates the small programs that compute the parameters a chain overrides with bytecode. The blockchain consumes the result through per-parameter accessors and never interprets a configuration key itself ([BC-FR56](./moonblokz-blockchain-prd.md)).

In scope:

- the chain-config payload envelope and the encoding of configuration content,
- the shared parameter registry across all consuming subsystems,
- the three-tier resolution model and the accessor surface,
- content acceptance and the structural bound checks,
- the virtual machine: machine model, instruction set, resource limits, failure model,
- the tentative/durable commitment lifecycle, its persistence, and its error branches,
- the change-notification seam and the radio-parameter integration,
- the host-side tooling: the bytecode assembler and disassembler in `moonblokz-vm`, and the configuration encoder in `moonblokz-configuration`.

Out of scope: governance of runtime configuration changes (no runtime change path exists — configuration is locked for the lifetime of the chain), and the post-MVP smart-contract system. `moonblokz-vm` is the intended substrate for that system, and §13 records the thinking that should be the starting point when it is picked up — but nothing in §13 is built now, and no requirement follows from it beyond keeping the VM a self-contained crate.

---

## 2. Crate layout and dependency rules

Two new crates, each in its own repository, linked by path dependency per the workspace convention:

| Crate | Contents | Depends on |
|---|---|---|
| `moonblokz-vm` | Bytecode execution: machine model, instruction set, fuel accounting, host seam. Depends on no MoonBlokz crate and interprets no identifier it passes. | nothing beyond `core` |
| `moonblokz-configuration` | `ChainConfigTrait`, the parameter registry, code-baked defaults, content decoding and acceptance, the FR8 tentative/durable state, the accessor surface. | `moonblokz-vm`, `moonblokz-chain-types`, `moonblokz-crypto` |

Both crates are `no_std` and no-alloc. Neither may pull in `embassy` or `alloc`: the dependency-graph gate (`cargo tree -e normal | grep -iE 'embassy|alloc'` empty) applies to both, and transitively protects `moonblokz-blockchain`, which depends on `moonblokz-configuration`. This is what keeps the blockchain core host-testable without an async runtime, and it is the reason the transport-shaped integrations of §10 are injected rather than imported.

Each repository also carries its host-side tools as separate `std` packages (§11), kept out of the library packages so that feature unification cannot pull `std` into a `no_std` library.

`moonblokz-vm` knows nothing about chain configuration. It receives a program, its arguments, a fuel budget, and a host handle; every chain-specific concept — what a key means, what the fuel limit is, which parameter is being resolved — stays in `moonblokz-configuration`. The crate is therefore independently testable, and the later smart-contract runtime can build on it without inheriting the configuration registry.

---

## 3. Wire format

### 3.1 Chain-config payload envelope

A `payload_type=3` block payload is framed as:

```
config_value_count : u16                        (2 B, little-endian)
config_values      : config_value_count × {
                         key_byte     : u8      (1 B, see §3.2)
                         value_length : u8      (1 B)
                         value        : value_length bytes
                     }
content_signature  : [u8; SIGNATURE_SIZE]       (node #0, over "MBCFG" ‖ the content region — DEC-321, from the domain-tag chore; the content region alone until then)
```

The **content region** is the count field plus every entry — `payload[..content_end]`. `content_end` is derived by walking the entries, never read from a fixed offset; that is what makes truncation and trailing padding detectable. The signature width is `moonblokz_crypto::SIGNATURE_SIZE`, never a literal.

Multi-byte fields are little-endian throughout, matching every other multi-byte field in `moonblokz-chain-types`.

The content region is the canonical byte sequence signed by node #0 per FR7. It is invariant for the lifetime of the chain and is reproduced byte-identically in every FR49 replay chain-config block, by every node that creates one. Every rule in this specification that could alter the byte sequence for a given logical configuration — key allocation, value framing, entry ordering — is therefore permanent from the moment a chain exists.

Entries are stored back-to-back with no padding. Entry order is not semantically significant, but it is byte-significant: the signature covers the bytes as written, so a replay reproduces the original order.

### 3.2 Key byte encoding

The key byte carries both the parameter identity and the form of the value that follows:

| Key byte | Meaning |
|---|---|
| `0x00` | Invalid. |
| `0x01`–`0x7E` | Parameter ID 1–126, value is a **literal**. |
| `0x7F` | Reserved (never allocated — see below). |
| `0x81`–`0xFE` | Parameter ID 1–126 (`key_byte & 0x7F`), value is **bytecode**. |
| `0x80` | Invalid (parameter ID 0 with the bytecode flag). |
| `0xFF` | Escape: a multi-byte key follows. Reserved, not implemented. |

Bit 7 of the key byte is the value-form flag: clear for a literal, set for a bytecode program. Bits 0–6 are the parameter ID.

Parameter ID `127` is permanently reserved and never allocated, because its bytecode form (`0x7F | 0x80`) would be `0xFF` and collide with the multi-byte-key escape. The usable ID range is therefore **1–126**.

The `0xFF` escape is a recorded forward-extension path, not an implemented feature: a decoder that encounters it treats the content as malformed, exactly as it treats an unknown key. Recording it keeps the one-byte key layout maximally compact while preserving a defined, non-breaking growth direction if more than 126 parameters are ever needed.

### 3.3 Value forms

**Literal.** `value_length` must equal the parameter's declared width **exactly** — a `u64` parameter requires `value_length == 8`. This exact-width rule is what keeps the decoder total and bounded: no variable-length integer parsing, no ambiguity about zero-padding, and a width mismatch is a clean rejection rather than a silent reinterpretation. Multi-byte scalars are little-endian; array-typed parameters carry their bytes verbatim.

**Bytecode.** `value_length` is the program length in bytes and is not constrained by the parameter's width; the program's result is narrowed to the declared width per §5.3. Not every parameter admits a bytecode value — see the value-form column of the registry and the rules in §6.

Because `value_length` is a single byte, a program is at most **255 bytes** (§7.2.1). Widening `value_length` to two bytes above a designated key range is a **recorded forward-extension path, not an implemented one**: a decoder today reads exactly one length byte, and a chain that needed longer programs would be adopting a format extension, not a larger value. It is recorded alongside the multi-byte key escape of §3.2 for the same reason — to keep the compact one-byte framing while leaving a defined, non-breaking growth direction.

### 3.4 Malformed content

Content is malformed — and its chain-config block is rejected as exact evidence of invalidity per FR16 — when any of the following holds:

1. the payload is shorter than `2 + SIGNATURE_SIZE`;
2. a `value_length` runs past the end of the payload;
3. `content_end + SIGNATURE_SIZE != payload.len()` (trailing or missing bytes);
4. a parameter ID appears more than once, in either value form;
5. the key byte is `0x00`, `0x80`, or `0xFF`, or its parameter ID is `127`;
6. the parameter ID is not allocated in the registry of §4;
7. a literal's `value_length` does not equal the parameter's declared width;
8. a bytecode value appears under a parameter marked literal-only;
9. an acceptance check of §6 fails.

**Unknown keys are rejected, not skipped.** The consequence is deliberate and must be stated where operators can find it: the content of a chain's configuration defines the minimum firmware capability required to participate in that chain. A node whose firmware predates a key used by the chain will never converge — it rejects every chain-config block and stays in Collecting phase. This is preferable to the alternative, in which the older node silently substitutes its own default for the unknown parameter and validates against different values than the rest of the network — a consensus split that produces no error anywhere. To keep the failure diagnosable rather than mute, rejection on an unallocated key is logged distinguishably from other rejections (`chain-config-unknown-key`, carrying the offending key byte), so an operator sees *the node is out of date*, not *a bad block arrived*.

---

## 4. Parameter registry

The registry is a single flat key space shared by every consuming subsystem. It is **permanent wire format**: an ID's meaning cannot change once any chain exists, IDs are allocated densely and are never reused or renumbered, and a new parameter takes the next free ID.

**Next free ID: 34.**

Value-form column: `L` = literal only; `L/B` = literal or bytecode. **Parameters take no arguments**: a program computes from other parameters (`GETCONFIG` with an argument count of 0) and from chain-info (`GETCHAININFO`, §4.6). Which inputs a value depends on is the bytecode's decision, not the accessor's *(Project Lead, 2026-10-09)*.

### 4.1 Blockchain parameters

| ID | Parameter | Type | Width | Default | Form | Notes |
|---:|---|---|---:|---|:--:|---|
| 1 | `inter_block_interval_ms` | u32 | 4 | 900_000 | L/B | FR45 (b); also the FR9 pacing wait and part of the FR47 grace origin. Default raised from 60 s by DEC-186: 18 × 0.8 rounded up, so that about one transaction per minute fills a block to the 80 % threshold. `0` is accepted (no pacing wait; DEC-411): a wait before a one-time event, not a repeat interval, which check 22 bounds (DEC-462). |
| 2 | `grace_period_window_ms` | u32 | 4 | 240_000 | L/B | FR47: the delay of the first grace expiry after the expected creation time `t_exp` (BC-FR47, DEC-186); later expiries follow ID 31 (DEC-203). Default raised from 30 s by DEC-183, above the verification-inclusive normal-block `t₉₀` (about 1.5–3.4 min, system constraints §2.1). `0` is accepted (rank 1 admitted at `t_exp`; DEC-411): a wait, not a repeat interval (check 22, DEC-462). |
| 3 | `block_size_limit` | u32 | 4 | 2015 | L | Bound-checked, §6: `HEADER_SIZE` < value (check 10, universal; the build's `HEADER_SIZE`, 122 / 106 / 154 B per scheme, which check 19 makes the chain's) and value ≤ `BuildLimits::block_size_max`, the build's `MAX_BLOCK_SIZE` (check 5, a build capacity); with ID 10, room for an approval evidence block and a twin fact block (check 20) |
| 4 | `max_block_utxo_output` | u16 | 2 | 32 | L | Bound-checked, §6 (`1 ≤ value ≤ min(AVAILABLE_UTXO_BYTES · 8, 255)`, DEC-552). Default 32 (was 255; DEC-318): a 2015 B block holds at most about 45 UTXO outputs with Schnorr (41 B each), about 33 with `bls-min-pk` and 17 with `bls-min-sig`, and the reference node builds size the bitfield for 32 |
| 5 | `mining_reward` | u32 | 4 | 0 | L/B | FR36 (a); FR6 requires a block's `mined_amount` header field to equal it. Width matches the header field. Registered as a data row by Story 6.4 (DEC-217); its accessor and the FR6 check are Story 7.2's |
| 6 | `vote_scale` | u16 (non-zero) | 2 | 1000 | L/B | FR37; zero is invalid, enforced at resolution |
| 7 | `vote_interest` | u8 | 1 | 100 | L/B | FR37. The ratio to `vote_scale` sets the per-block interest (100 / 1000 = 10 %). Default raised from 5 to 50 by DEC-176 and to 100 by DEC-343: the protection threshold `N·vote_interest/vote_scale ≳ 5` is then about 50 nodes, which covers the expected 30–250-node community networks; a smaller network may declare more, up to 255, and over-declaring costs only a few points of vote steering. `config-encoder` warns when `vote_interest / vote_scale` is below 5 % (DEC-179) |
| 8 | `parent_recovery_per_head_retry_interval_ms` | u32 | 4 | 120_000 | L/B | FR19 / FR46: the per-head retry interval. `0` is refused (check 22, DEC-462) |
| 9 | `parent_recovery_min_emit_interval_ms` | u32 | 4 | 10_000 | L/B | FR46: the global parent-recovery emit cooldown. `0` is refused (check 22, DEC-462) |
| 10 | `required_support` | u8 | 1 | 40 | L | Bound-checked, §6 checks 2–3 (`1 ≤ value ≤ MAX_AGGREGATED_SIGNATURES`); the ceiling is per-build, so literal-only (§6 kind 2). With ID 3, check 20. The cap of the effective approval threshold `r_eff` (BC-FR12, DEC-172) |
| 20 | `block_fill_threshold_percent` | u8 | 1 | 80 | L/B | FR45 (a); bound-checked, §6 |
| 21 | `active_chain_length` | u32 | 4 | 504 | L | `W`; bound-checked against the compile-time capacity, §6 |
| 22 | `mempool_replenishment_interval_ms` | u32 | 4 | 500_000 | L/B | FR43: a responder answers the same request, requester and snapshot together, at most once per this interval (DEC-189, DEC-618); FR46: a node below the threshold sends a replenishment request every 2 × this interval (DEC-617), and the first one after each drop waits a random delay of up to one interval (DEC-461). `0` is refused (check 22, DEC-462) |
| 23 | `custodian_fee` | u64 | 8 | 1 | L/B | FR51 carry-forward |
| 24 | `registration_price` | u64 | 8 | 100 | L/B | A size-dependent price reads chain-info 1, effective only where the consumer binds a source (§4.6 rule 5). The intended model is open (O-033): a base price orders of magnitude above a transaction fee, rising with the node count toward infinity at the network's rational maximum, as a per-network program; it must saturate, not trap, and carry a high fallback. The consumer (Story 7.3) requires a registration's carried price to **equal** the value resolved at the block's pre-state, skipping the check where the source declines (§4.6 rule 5); block #0 is exempt (FR54) (DEC-312). At FR14 intake a mismatch is Rejected; the watermark is checked first, so a registration for a later slot with that slot's price is Deferred, its price being `f(new_node_id)` exactly (DEC-355) |
| 25 | `tx_fee_per_byte_min` | u64 | 8 | 1 | L/B | FR56 fee policy; predicate `min · size ≤ fee ≤ max · size` (BC-FR56). Default raised from 0 by DEC-181: a node transfer pays at least its size (101 / 85 / 133 B with Schnorr / `bls-min-sig` / `bls-min-pk`, DEC-255), which prices votes bought in honest blocks |
| 26 | `tx_fee_per_byte_max` | u64 | 8 | 1000 | L/B | FR56 fee policy. An inverted range (`min > max`, §4.5 rule 6) admits no fee: every non-exempt transaction fails the predicate, deterministically (DEC-311) |
| 27 | `deviation_replay_insertion_delay_ms` | u32 | 4 | 300_000 | L/B | FR29 pacing. `0` is refused (check 22, DEC-462) |
| 28 | `replay_block_reward` | u64 | 8 | 100 | L | FR36 (c). Literal-only since DEC-341 (was `L/B`): the per-block step credits it as an amount, which cannot be skipped where a chain-info read declines (§4.6 rule 5); a program reading no chain-info is a constant a literal states equally. The configuration crate pins it with a compile-time list of applied-amount parameters (`APPLIED_AMOUNT_IDS`) |
| 30 | `verification_horizon` | u32 | 4 | 50 | L | `H` (FR58), `3 ≤ H < W`, the slot spacing `K` (`⌊H/4⌋` from `H = 12`, `⌊H/2⌋` for `6 ≤ H < 12`, else `H`; DEC-502, DEC-551) dividing `W`; bound-checked, §6 checks 14–16 and 21 (16 against the caller's `BuildLimits`) |
| 31 | `grace_period_step_ms` | u32 | 4 | 900_000 | L/B | FR47: the step between later grace expiries; the `k`-th fires at `t_exp + grace_period_window_ms + (k − 1) · grace_period_step_ms` (DEC-203). Default 15 minutes, about one `r = 40` approval round from the deviation's receipt (system constraints §2.1), so the next rank is admitted after a pending approval evidence has typically arrived. Registered as a data row by Story 6.15; its accessor built by Story 8.5. `0` is accepted, meaning every remaining rank at the first expiry: grace admission is local and cannot split consensus (BC-FR47, DEC-183), so there is no floor, and the consumers are total — saturating `u64` deadlines, the expiry count capped at the creator-order length, no division by the step (DEC-411). A creator-order-bounded step, not a repeat interval (check 22, DEC-462) |
| 32 | `max_node_count` | u32 | 4 | 1000 | L | The network's node cap: a registration's `new_node_id` and a balance block's `max_node_id` must lie below it (BC-FR6, BC-FR50). Bound-checked, §6 checks 17–18 (`1 ≤ value ≤ BuildLimits::node_count_max`, the build's `MAX_NODES`). Default 1000, the reference build's `MAX_NODES` |
| 33 | `signature_scheme` | u8 | 1 | 0 | L | The chain's signature scheme: 0 `schnorr`, 1 `bls-min-sig`, 2 `bls-min-pk`. Bound-checked, §6 check 19 (`value == BuildLimits::signature_scheme`, the build's scheme; an absent entry is checked through its default 0). Built in Story 6.17 (DEC-252) |

ID 5 was reassigned before any chain existed *(Project Lead, 2026-10-12)*: it first carried `max_aggregated_signatures`, the clamp ceiling for ID 10 retired with §6 check 3's restoration, and now carries `mining_reward`. §4.5 rule 1 forbids this once a chain exists.

ID 30 was allocated on 2026-10-22, when the Project Lead made the FR58 verification horizon chain configuration (DEC-160): it decides which chain switches a node admits, so it must be identical on every node. Its default is the plain literal 50 — `⌊W / 10⌋` for the default `W` — because §4.5 rule 3 forbids a derived default; a chain that declares a different `W` declares `H` as well, and with a `W` of 50 or less it must (check 15). On 2026-11-09 the Project Lead tightened check 15 from `H ≤ W` to `H < W` (DEC-207). *(Implemented by Story 6.14.)* On 2026-11-18 check 21 added `H ≥ 3` with `H` dividing `W` (DEC-265), so a chain whose `W` 50 does not divide must declare `H` as well. On 2026-12-15 the divisor became the slot spacing `K` (`⌊H/2⌋` from `H = 6`, DEC-502), so the default 50 needs `W` divisible by 25. On 2026-12-22 the spacing became `⌊H/4⌋` from `H = 12` and the default `W` 504, so the default 50 needs `W` divisible by 12 (DEC-551).

ID 31 was allocated on 2026-10-29 (DEC-203), when the Project Lead split the grace schedule: the first expiry keeps ID 2 (4 minutes), and every further one follows ID 31 (15 minutes), sized to an approval round so that successive approval rounds rarely overlap. Like ID 2 it gates only local creation and support, never block validity.

IDs 3, 21 and 30 were widened from two to four bytes on 2026-11-10 (DEC-227), before any chain exists, so that a block, a window or a horizon above 65 535 can be declared for a high-bandwidth build; ID 4 stays two bytes. ID 3's ceiling became a build capacity at the same time (§6 check 5). ID 3's default moved from 2016 to 2015 on 2026-12-03 (DEC-419), before any chain exists, with the reference tier, so the rp2040 storage slot has room for the signatures-accepted flag (DEC-420); the default stays a literal, identical on every node and never derived from the build's tier. *(Built in Story 12.4.)* ID 32 was allocated the same day (DEC-228): until then the network's node cap was only the build's `MAX_NODES`, which no validity rule enforced, so builds with different capacities derived different projections from one chain. The registry is dense, so ID 31 is registered first. *(Story 6.15.)*

ID 33 was allocated on 2026-11-16 (DEC-252), when the Project Lead made the chain name its signature scheme: nothing in block #0 or the configuration named it, so a node built for another scheme failed only when it first parsed a signature. A block of another scheme cannot even frame under a build (its header and envelope signature differ in size), so on the network Tier 1 refuses it first; check 19 is the explicit refusal at genesis and in `config-encoder`. *(Built in Story 6.17.)*

### 4.2 Radio parameters

Every radio parameter is **literal-only by rule** (§10.2, §4.5).

| ID | Parameter | Type | Width | Default | Unit | Form |
|---:|---|---|---:|---|---|:--:|
| 11 | `echo_request_minimal_interval` | u16 | 2 | 1440 | minutes | L |
| 12 | `echo_messages_target_interval` | u8 | 1 | 100 | seconds | L |
| 13 | `echo_gathering_timeout` | u8 | 1 | 10 | minutes | L |
| 14 | `delay_between_tx_packets` | u16 | 2 | 200 | milliseconds | L |
| 15 | `delay_between_tx_messages` | u8 | 1 | 20 | seconds | L |
| 16 | `relay_position_delay` | u8 | 1 | 10 | seconds | L |
| 17 | `scoring_matrix` | [u8; 5] | 5 | `[255, 243, 65, 82, 143]` | encoded | L |
| 18 | `retry_interval_for_missing_packets` | u8 | 1 | 60 | seconds | L |
| 19 | `tx_maximum_random_delay` | u16 | 2 | 200 | milliseconds | L |

Values are stored and returned in their **native unit** — the unit the parameter is already expressed in throughout the radio code. No normalisation to milliseconds: it would move every default and the radio API for no gain, since the VM works in `u64` internally regardless.

**Every duration is milliseconds in a `u32`** (IDs 1, 2, 8, 9, 22, 27). Four bytes carry 49 days against defaults measured in seconds and minutes, so the narrower width costs nothing and saves four bytes on the wire per override. A caller that mixes a duration into timestamp arithmetic widens it at the use site, where the widening is visible rather than assumed. Ratified 2026-08-18; possible only because no chain exists yet, since a declared width is permanent wire format.

`registration_price` took the registered-node count as an accessor argument until 2026-10-09. A chain that wants a size-dependent price now overrides the key with a program that reads the count through `GETCHAININFO 1, 0` (§4.6). Changing it was possible only because no chain exists yet.

`scoring_matrix` is literal-only because it is not a scalar: the VM returns a `u64` and has no array-valued result form. Should a computed matrix ever be needed, it requires a distinct result form and a distinct opcode group, and is a deliberate future extension rather than an oversight.

**Its encoding is as permanent as its width, and this registry is not its authority.** The five bytes are not a matrix dimension but one specific packing: six 4-bit cells of the matrix's upper triangle, then `poor_limit` in six bits, `excellent_limit` in six split across two bytes, and `relay_score_limit` in four — forty bits exactly. The layout is defined by `moonblokz_radio_lib::ScoringMatrix::new_from_encoded`, which owns it; the registry declares only the width and the default bytes, and `moonblokz-radio-lib` names both (`SCORING_MATRIX_ENCODED_LEN`, `SCORING_MATRIX_DEFAULT`) so that neither number is anonymous on either side. §4.5 rule 2 therefore extends past the width to the packing: a chain that exists has agreed what those five bytes *mean*, so changing the layout is not a width change and cannot be made into one — it needs a **new identifier**, exactly as re-interpreting any other key would. A build whose decoder disagreed would read the same chain bytes as a different matrix with no error on either side, which is the divergence §10.2 puts radio parameters in chain configuration to prevent. *(Ratified by the Project Lead on 2026-09-02.)*

### 4.3 VM parameters

| ID | Parameter | Type | Width | Default | Form |
|---:|---|---|---:|---|:--:|
| 29 | `vm_fuel_limit` | u32 | 4 | 20_000 | L |

`vm_fuel_limit` is **literal-only** for a bootstrapping reason: it bounds every program evaluation, so resolving it must not itself require running a program. It is bound-checked at both ends (§6 check 12), with the upper bound equal to this default so a chain can only shorten evaluations.

It is chain configuration rather than a code constant because it is consensus-relevant. The fuel limit directly determines returned values — a node that exhausts its budget receives the fallback, a node that does not receives the computed value — so a node-local limit would let two nodes validate the same chain with different `required_support` or `W`. Putting it in the chain configuration guarantees every node on a chain uses the same budget, and keeps it tunable per chain without coupling it to a firmware version.

### 4.4 Excluded from the registry

Not chain configuration, and never allocated a key:

- **`initial_total_network_currency`** — fixed by block #0 at genesis from the `initiateGenesis(...)` argument (FR54, FR56).
- **node #0's public key** — the `node_zero_public_key` code-level trust anchor (FR69).
- **Compile-time / node-level capacities** — mempool capacity, block-tree capacity, storage capacity, block capacity (`MAX_BLOCK_SIZE`, the build's size tier) and node capacity (`MAX_NODES`). These follow from the local node's memory and durable storage, not from the chain (FR56); the last two bound IDs 3 and 32 at acceptance (§6 checks 5 and 18). The verification horizon `H` was listed here until 2026-10-22; it is now ID 30. The build's signature scheme is not a capacity, but the chain names its own (ID 33), which acceptance compares with the build's (§6 check 19).

---

### 4.5 Adding a parameter: the rules to check

Every rule below exists because breaking it produces a **silent** failure — a value that differs between nodes with no error anywhere, or a chain that cannot be corrected once founded. Work through them in order when allocating a parameter; the crate enforces four of them at compile time, and those are marked.

**1. The identifier is permanent.** Take the next free number, densely. Never reuse, never renumber: FR7 requires the content signature to be invariant for the chain's lifetime and reproduced byte-identically in every FR49 replay block, so an identifier's meaning is fixed the moment any chain exists. *(Compile-time: the table position is asserted to equal `id - 1`.)*

**2. The declared width is permanent, and exact.** A literal must be exactly the declared width; there is no variable-length form. Every duration is milliseconds in a `u32` (four bytes carry 49 days), and no value may exceed eight bytes, since every value travels through a `u64`. *(Compile-time: widths are asserted `<= 8`.)*

**3. The default is permanent too, and may never be derived from a build constant.** A chain that omits a parameter validates against the local build's default for it, so two firmware versions whose default tables differ by one value validate the same chain differently — the split of §3.4 reached through the defaults instead of the keys. For the same reason a default must never be written in terms of a build constant: writing `MAX_AGGREGATED_SIGNATURES` as a default would make the default itself backend-dependent. A default is a literal or a registry program with its fallback literal (§5.1); both are fixed in the registry, and a program default, like any parameter program, reads only other parameters and chain-info, never a build constant.

**Parameters take no arguments, and that is permanent too.** A `GETCONFIG` must declare an argument count of 0, and the host declines any other (§7.4). Giving a parameter an argument once a chain exists would strand every override already signed for that key, and a chain-derived input is what the chain-info space (§4.6) is for. *(Ratified by the Project Lead on 2026-10-09, replacing the per-parameter arity: which inputs a value depends on is the bytecode's decision, not the accessor's.)*

**4. The value form follows from the parameter's bound, not from taste.** Classify the *limit*:

| The limit is… | Enforced | Value form | Also do |
|---|---|---|---|
| **universal** — 0, 1, 100, or a constant of the wire format such as `HEADER_SIZE` (per scheme, the same on every node of a chain by check 19) | at acceptance on a declared literal, and at resolution on a computed one | may be `L/B` | add the arm to `check_bound`; the resolution guard picks it up automatically |
| **a capacity of the local build** — the caller's `BuildLimits` for IDs 3, 4, 21, 30 and 32, the imported `MAX_AGGREGATED_SIGNATURES` for ID 10; also the build's scheme for ID 33, compared for equality | at acceptance only | must be `L` | add the identifier to `PER_BUILD_LIMITED_IDS`; if the capacity is the caller's, add the arm to `check_build_limit` rather than `check_bound` — or, for a bound that spans two parameters (ID 30, check 16), to the acceptance-only two-parameter check beside it |
| **a ceiling that is per-build, but the parameter should stay computable** | the ceiling at acceptance; the value by a clamp at resolution | `L/B`, clamped | have the *chain* declare the ceiling as a separate `L` parameter and clamp the accessor to it |

The middle row is the one that is easy to get wrong. Such a bound is safe at acceptance *because the response is refusal*: a node that cannot honour the declared value rejects the chain and stops participating, and a node that is absent cannot diverge. The same bound as a resolution-time fallback is unsafe — a fallback keeps the node participating with a *different value* than a differently-built node resolves, with no error on either side. *(Compile-time: every identifier in `PER_BUILD_LIMITED_IDS` is asserted literal-only.)*

No parameter uses the third row today (§6 kind 3). When one does, both clamp operands come from the content, so every node reaches the same value; prefer reusing an existing chain-declared ceiling over adding one — two ceilings for the same quantity can contradict each other.

**5. (Withdrawn 2026-10-09.)** A bounded parameter had to take no arguments. Since no parameter takes any, the rule and its compile-time assertion have nothing left to constrain.

**6. A relation between two parameters is not this module's to enforce.** No per-parameter predicate can see two values, so neither the acceptance check nor the resolution guard can be made total for a relation. Acceptance may check it on *declared literals* as a **founder-facing diagnostic** — `config-encoder` runs the same pass, so a typo is caught before a chain exists — but it must not be presented as a guarantee, and the module must not clamp one value to the other: choosing which of the two is authoritative is the consumer's decision, not configuration's. **The consumer resolves an inconsistent pair at the point of use, deterministically.** Record the obligation on both accessors, so whoever reads the value meets the warning. (Ratified 2026-08-18 for the fee range; it is the general rule.)

**7. Choose the accessor's type for the consumer, and let acceptance uphold it.** A narrower or niche-carrying return type — `u8`, `NonZeroU16` — is legitimate precisely when the bound that makes it safe is enforced upstream. Narrowing is by saturation, so a type must never be the *only* thing standing between a declared value and an invariant.

**8. Radio parameters are literal-only by rule** (§10.2). Literal-only because the radio never calls an accessor: it consumes a snapshot built at a configuration change and published to the other core, so a program could only compute from other configuration parameters — no expressiveness gained — while making a pacing constant's value depend on an evaluation outcome. On a timing-critical path that is all cost and no benefit. *(Compile-time: every identifier in `RADIO_IDS` is asserted literal-only.)*

Two questions worth asking before allocating at all: does this value have to be identical on every node of the chain (if not, it is node-level configuration and belongs nowhere near this registry — §4.4), and can it be derived from a parameter that already exists (a derived value belongs in a program, not in a second key).

### 4.6 The chain-info space

**Ratified by the Project Lead on 2026-08-19; the admission gate refined on 2026-08-31 and replaced on 2026-10-09. Implemented by Story 5.12, which allocates identifier 1 (the registered-node count); Story 7.6 allocates identifier 2 (the circulating currency).**

Before this space a parameter computed from other parameters and from the arguments its caller supplied, and from nothing else. The extension gives a program a second, read-only source: quantities **derived from the chain itself** — the node-id watermark, per-node balance, later aggregates such as the average block fill of the active-chain window.

**What the argument path structurally could not do is the reason this exists.** Before 2026-10-09 an accessor's arity was a permanent property of its registry entry, chosen by the build rather than by the chain, and two consequences followed. An **argument-less parameter could never become chain-dependent at all**: its caller passed nothing, a program read only `ARG`s and other parameters, and the arity that would carry a chain-derived input could not be added afterwards without stranding every override already signed into a chain. And where an argument *was* declared, the build had already chosen which chain-derived quantity every chain of that build might use — a chain that wanted a different one could not express it at any price. Pushing inputs also inverted FR56's own division of labour: the caller would have had to compute and pass, at every call site, whatever an arbitrary chain's program might turn out to read. The chain-info seam reverses the direction — the program pulls what it needs and the caller supplies only the evaluation anchor (rule 4 of this section) — and it is the same seam the post-MVP contract runtime needs (§13). Taken to its conclusion, the pull model left accessor arguments nothing to do, and on 2026-10-09 they were removed: parameters take no arguments at all (§4.5).

**The admission gate is a product decision, not a technical one** (Project Lead, 2026-10-09, superseding the 2026-08-31 gate). A program *pulls* chain-info, so once an identifier is allocated a chain's founder can read it from any `L/B` parameter, and the build never needs to know which. The earlier test — allocate only when some parameter "needs an input its arity cannot carry" — assumed the argument path was the consumer, and on that ground ruled the node-id watermark out because identifier 24 already receives it as an argument. Under the pull model every `L/B` parameter is a potential consumer, which is why the registered-node count is identifier 1 — and why identifier 24, which used to receive it as an argument, now reads it this way too (§4.5). An identifier is allocated when the quantity is worth exposing and it passes rule 1 below.

It is a **separate space** from the parameter registry, reached by a second host function — `HOST_READ_CHAIN_INFO`, `func_id` 1 — behind its own instruction, `GETCHAININFO` (opcode `0x71` — §7.2.2, §7.4). Four properties differ, and each on its own is a reason not to merge the two:

- **Both identifier spaces are permanent; only one is a payload key byte.** A parameter identifier is a key byte in signed content, so it is permanent *and* it consumes the dense key space of §4.5 rule 1. A chain-info identifier is never declarable — there is no key-byte path into this space and no content region can name one — so allocating one burns no key byte. It is permanent nonetheless: it appears inside bytecode, and §7.6 pins a program's interpretation for the lifetime of the chain, which makes a chain-info identifier exactly as permanent as an opcode. Allocate densely from 1, never reuse, never renumber. *(Ratified by the Project Lead on 2026-08-31.)*
- **A `GETCONFIG` may re-enter the VM; a `GETCHAININFO` cannot.** Nesting depth and the cycle-to-fallback outcome of §7.3 exist for the first and are meaningless for the second. Fuel is not among them: §7.4 threads the budget through every host call and a `GETCHAININFO` is priced from the same cost table as any other instruction — what re-entrancy adds is that a nested evaluation *shares* the caller's remaining budget. Separate instructions make the re-entrancy difference a static property, visible to a reader and to the disassembler.
- **The cost profiles differ** (rule 1 of this section, below).
- **The determinism arguments differ**, which is the substantive part.

**Why chain-info divergence is safe where fallback divergence is not.** These two look alike and are not. When two nodes on the *same* chain, at the *same* position, resolve one parameter to different values — one reaching the code-baked default, the other the fallback literal — nothing in the protocol resolves the disagreement: there is no error on either side and no branch to reconcile. That is why §4.5 rule 4's middle row exists at all. A chain-info value behaves differently: two nodes compute different values because they hold different active chains, and every decision taken from the value lands **on that chain**, so each node that accepts that chain reaches that same value. The disagreement is a chain divergence, and FR21 branch selection with FR23 reconciliation already resolves it. Cross-node equality at a given wall-clock moment was never the requirement; being a function of the chain is.

**1. A chain-info value must be a function of the active chain alone — and the mempool is excluded.** That is the admission criterion, and it is the whole of it: any quantity a node can derive from the chain it has accepted qualifies, because every node that accepts that chain derives the same value from it. The FR34 derived projections — per-node balance, accumulated vote, public-key mapping, node-id watermark, per-node seed-source sequence, the block-navigation and UTXO cache — are the subset that satisfies the criterion *with no new machinery*, which is why allocation starts there: FR35 updates all of it on exactly two triggers, forward extension and chain-switch reconciliation, so the read is a field read rather than a scan and a program cannot multiply its fuel cost by the window length on the validation path; and FR23 guarantees each projection is per-block reversible, so the value is reproducible during reconciliation. A quantity that is a function of the chain but is not yet a projection is admissible too, at the price rule 3 names. FR23 counts the **mempool** among the projections because it is mutated in the same walk — it is nonetheless node-local, never converges, and is no chain-info source. §7.5's prohibition stands unchanged for everything the criterion excludes. *(Ratified by the Project Lead on 2026-08-31.)*

**2. Raw block content is readable by a chain-info read only within the `W` window, never in the FR58 verification horizon.** Projections may summarize the whole chain, because FR35 maintains them from inside `W`; raw block content stops at `W`. The rule was derived from rule 1 while `H` was chosen per node: a horizon read was then a function of the chain *and of local `H`*, a divergence that is not fork-expressible. Since 2026-10-22 `H` is chain configuration (ID 30), so that derivation no longer holds; the restriction stands until the Project Lead decides whether horizon content may be read (O-027).

**3. A projection that chain-info needs must carry its FR23 inverse. How it carries it follows from the aggregate, not from a rule here.** The average block fill is the worked example: a running sum of active-chain-window block sizes, adding the applied block and subtracting the block leaving the window. Its undo needs the blocks re-entering the window, and those are available by construction — FR58's switch bound `D ≥ S_head − H + 1` is the same statement as *undo depth ≤ `H`*, so the re-entering blocks are exactly the horizon's `H` most recent entries, and FR57 never evicts them; Ready phase has no other switch path. Another aggregate may instead need a **post-state snapshot field** in the block — FR23 explicitly contemplates such fields and the approval evidence block's `supporter_vote_sum` is the precedent — but that is a property of the aggregate, not a general prescription.

**4. The chain-info source is bound at the handle, inside the FR35 application step.** The active-configuration handle of §5.2 already borrows the module and is acquired per use; it takes the chain-info source as well, so no accessor signature carries it and the caller states the evaluation context exactly once. It must be acquired **within** a per-block application step: there the projections stand at the applied block's pre-state, so the evaluation anchor needs no separate parameter and cannot be got wrong. A handle acquired before or after a reconciliation walk would read a state that belongs to no single block. This governs every consumer that judges a block; a consumer that runs outside any block application step — the scheduler, which judges nothing — binds at the active head's post-state instead (rule 5). FR14 intake judges a transaction for the next block: it binds at the active head's post-state, which is exactly block `S_head + 1`'s pre-state, and runs the per-block step for `S_head + 1` there (DEC-350), so a transaction is judged under the values the next block will face.

**5. Where a value is served (Project Lead, 2026-10-09).** The chain-info source answers only where its projection is complete and is a function of the chain; elsewhere it declines, and the reading program's tier falls through deterministically on every node.

- **Ready.** Served. The head state is a function of the last `W` blocks alone — every registered node's latest seed source and every live UTXO lie inside the window (FR48–FR51) — so every Ready node **at the same head** sees the same value; nodes at different heads, or on different branches, read different values, which is the fork-expressible case above. A consumer that runs outside a block application step (the scheduler) reads at the **active head's post-state**, and so does FR14 intake, whose step for `S_head + 1` starts there (rule 4).
- **Collecting / Processing.** Declined: there is no active chain.
- **Inside the FR3 reconstruction pass.** A genesis-anchored pass is complete from block #0. A window-anchored pass is **not** complete at its intermediate positions — the state at a position `X` depended on blocks before `S_tail` whose replays land after `X` — and the source declines at **every** position of such a pass (DEC-340), rather than proving a completeness point per identifier; a consumer judging a historical block there must **skip** its chain-info-dependent check, trusting the block exactly as the pre-seed zone does, and must never evaluate it against a fallback value, which could reject a block the chain accepted.
- **Side-block FR9 Tier 2.** Declined: a side block's pre-state is not the head's, and no projection stands at it. A check whose resolution read a declined value is skipped there; the block is judged again, served, when a switch replays it (DEC-305).
- **A call site with no anchor** — such as `vote_scale` / `vote_interest`, read once at the start of a pass — binds no source, so its programs decline identically on every node.

Since Stories 6.0 and 6.3 the shared per-block step keeps a Ready node's projections at the head on every path — head extension, FR3 pass, chain-switch walk — so a served value follows the head (reconciled 2026-11-25; the earlier "per-node snapshot until Story 7.2" no longer holds). The consumers bound today are not consensus-relevant: the parent-recovery cadence, at the active head's post-state. Story 7.6 serves identifier 2 at every one of these sites — in Ready, in the per-block step's pre-state and in a genesis-anchored pass — by the same rule as identifier 1; a Ready entry whose recount fails re-enters Collecting instead of serving a stale total (DEC-390). No consumer inside the blockchain reads it. Story 7.2 binds the first consensus-relevant ones inside the per-block step — `mining_reward` (ID 5) and `custodian_fee` (ID 23, the FR51 tail classification) — and the FR29 replay insertion delay (ID 27) at the active head's post-state (DEC-197), which the code reads unbound until then; Story 7.3 binds `registration_price` (ID 24) and the fee policy (IDs 25 / 26) to the same pre-state source (DEC-305), and at FR14 intake to the head's post-state (DEC-350). The source records whether it declined, because the resolved value cannot show it. `required_support` (ID 10) is literal-only and binds nothing.

**Checks only, never amounts (DEC-340).** A consensus parameter resolved under a chain-info source inside the per-block step is consumed only by a **check** of a value the block carries — skipped where the source declined — and never as an **amount applied to state** (a credit, a debit, a mint): a declined read leaves an amount nothing correct to apply, and an amount cannot be skipped. A parameter the step applies as an amount is therefore literal-only — today `replay_block_reward` (ID 28, DEC-341) — and joins the configuration crate's `APPLIED_AMOUNT_IDS` list. `vote_scale` / `vote_interest` are applied amounts too, but they are never bound (the bullet above), so their programs decline identically on every node.

**Binding is per call site, not per parameter.** A parameter read at an unbound call site declines its chain-info reads; the same parameter reached through a nested `GETCONFIG` from a bound caller reads them. A program that reads chain-info therefore takes effect only where its parameter is consumed under a bound handle — which, for a consensus-relevant parameter, is the consuming story's to arrange, with the rules above.

**The chain-info registry.**

| ID | Value | Arity | Source |
|---:|---|:--:|---|
| 1 | `registered_node_count` — nodes registered on the active chain; the node-id watermark plus one, since node ids are contiguous | 0 | FR34 node-id watermark |
| 2 | `circulating_currency` — every balance plus every available UTXO amount inside the active-chain window (an output that left the window without an FR51 carry-forward can no longer be spent and is not counted), served as `min(total, u64::MAX)` of an exact total (DEC-387) | 0 | the Story 7.6 running total |

Identifier 2 is one running total. Each block's net effect is computed from its bytes: mint, registration burns, carry-forward outputs entering, and the unspent outputs of block `s − W` leaving (DEC-384). The same delta, negated, is its inverse. It is maintained only where the source serves it, in complete projections, and recounted from the window at every Ready entry (DEC-385). No per-output amount cache is kept (DEC-304).

An accessor that reads chain-info is **not** exempt from §4.5 rule 4: the resolution-time guard still bounds the computed value, and that guard is what makes such a program tolerable in the first place — without it a projection at an unexpected magnitude would propagate into consensus unchallenged. Two questions before allocating a chain-info identifier: is it derived from the active chain alone (if not, §7.5 forbids it and §4.4 is where it belongs), and is it already an FR34 projection (if not, rule 3 of this section names the work, which lands in the blockchain module and belongs to the story that needs the value, not to the chain-info space itself).

## 5. Resolution model

### 5.1 Three tiers

Every parameter resolves through the same chain:

1. **Chain-config override** — the entry present in the configuration content, literal or bytecode.
2. **Code-baked default** — used when the parameter is absent from the content. May itself be a literal or a bytecode program.
3. **Code-baked fallback literal** — a plain constant, used when the tier above fails at evaluation time.

A tier **fails** — and resolution moves to the next one — when its program traps, exhausts its budget, or **returns a value outside the parameter's bound**. That last condition is what allows a parameter to carry a structural bound and still admit a program: acceptance evaluates nothing (§6), so a computed value is held to the bound here instead, by the same predicate a declared literal is checked with. A violation is not an error the caller sees; it is a tier that failed.

Each tier is attempted in order and each evaluation starts with a **fresh fuel budget**. This matters: if the default inherited an exhausted budget, then whenever fuel exhaustion was the failure cause, the default tier could never run and every such failure would drop straight to the fallback, making the middle tier dead code.

When a parameter's code-baked default is a literal, that literal is also its fallback; a distinct fallback value is only meaningful for a bytecode default. No default in §4 is bytecode today, so the fallback equals the default for every current parameter — but the resolution model represents both tiers separately regardless, so that giving a parameter a program default is a registry edit rather than a change to the model.

**The defaults are permanent, for a less obvious reason than the identifiers.** A chain that omits a parameter validates against the *local build's* default for it. Two firmware versions whose default tables differ by one value therefore validate the same chain differently, with no error on either side — the same silent split the unknown-key rule of §3.4 exists to prevent, reached through the defaults instead. Changing a value in the §4 table is a consensus-breaking change, not a tuning decision, and it is not detectable in-band: nothing in the content pins the table.

The three-tier chain is what makes the accessor surface total: the last tier is a constant, so **every accessor always returns a value**.

### 5.2 The active-configuration handle

Availability is decided once, at handle acquisition, not per accessor:

```rust
pub trait ChainConfigTrait {
    fn active_configuration(&self) -> Option<ActiveConfig<'_>>;
    // FR8 state operations — see §8
}

pub struct ActiveConfig<'a> { /* borrows the module and a chain-info source */ }

pub trait ChainInfoSource {
    fn read(&self, id: u8, args: &[u64]) -> Option<u64>;   // §4.6
}

impl<'a> ActiveConfig<'a> {
    // Bound by the caller that knows the evaluation anchor (§4.6 rules 4-5);
    // an unbound handle declines every chain-info read.
    pub fn with_chain_info(self, source: &'a dyn ChainInfoSource) -> Self;
    pub fn commitment(&self) -> Commitment;          // Tentative | Durable
    pub fn inter_block_interval_ms(&self) -> u32;
    pub fn registration_price(&self) -> u64;
    // ... one argument-less accessor per registry entry
}
```

`active_configuration()` returns `None` while no configuration is loaded, and a handle once one is — tentatively per FR8 during Collecting phase, or durably per FR54 at genesis and per FR8 at the Ready transition. A caller that gets `None` cannot proceed with any configuration-derived work; the blockchain treats that as the signal that the corresponding staged-validation step (FR9) cannot yet be performed, and does not advance the affected block beyond the latest stage that needs no configuration-derived parameter.

The handle **borrows** the module. That makes FR56's no-caching rule structural rather than a documented request: the handle cannot outlive the invocation that acquired it, and it cannot be held across any mutation of the configuration state. Accessors are called at the moment a value is needed and their results are not retained.

The commitment state lives on the handle so that a value and the commitment state that produced it cannot be read from two different points in time.

Whether a value came from an override or from a default is **not** exposed. The accessor hides the distinction, per FR56. The only place the distinction surfaces is diagnostics — the change notification of §10.1 and the associated log record may report how many overrides the content carried — never the value-returning API.

### 5.3 Narrowing

The VM computes in `u64`. An accessor whose declared type is narrower returns the result narrowed by **saturation** to the declared type's maximum, consistent with the saturating arithmetic of the VM itself. Parameters carrying a structural invariant that must hold for correctness are not left to saturation: they are constrained at acceptance time instead (§6).

---

## 6. Content acceptance

Acceptance runs inside the configuration module, on the **raw declared values**, before any configuration is loaded. It is the only place where an out-of-range declared value is still visible: once a value has passed through a narrowing accessor it can no longer be distinguished from a legal one. Rejection is exact evidence of invalidity per FR16 and leaves no configuration loaded.

**The build capacities arrive as a parameter, not as a copy.** Checks 1, 5, 6, 16 and 18 measure chain-declared values against a capacity of the *local build*: the per-block available-UTXO bitfield width, the block capacity, the active-chain window, the block-storage capacity and the node capacity; check 19 compares the chain's signature scheme with the build's. Their owner is the blockchain, which sizes its structures by them — and the blockchain depends on this module, not the reverse, so this module cannot read its const generics; the block capacity, a `moonblokz-chain-types` size tier, arrives the same way (DEC-227). It does not copy them either. The caller states them once, at construction, in a `BuildLimits` value (every capacity `u32` except the `u16` bitfield width), and the checks read that value; drift between the two sides is therefore **unrepresentable** rather than asserted. *(Ratified by the Project Lead on 2026-09-03, superseding the copy-plus-assertion shape ruled a day earlier: an assertion only protects a relation once someone writes it, and this review found that one of the two had no owning story at all.)*

Three consequences worth stating, because each removes a failure mode rather than moving one:

- **The checks are acceptance-only by construction.** They live in a separate `check_build_limit`, or for check 16, which spans two parameters, in an acceptance-only two-parameter check beside it (where checks 15 and 21 run too; check 20, which spans two parameters as well, is likewise acceptance-only); only the acceptance pass calls either, and §5.1's resolution guard has no `BuildLimits` to hand and cannot reach them. That is the safety rule below — a bound whose limit is per-build must never be enforced by fallback — made structural instead of asserted. The universal *floors* of the same parameters (checks 7, 9, 10, 14 and 17) stay in `check_bound`, where they belong. One list names the caller-limited identifiers and drives both the checks and the guarantees about them: each entry is asserted literal-only at compile time — a caller-supplied ceiling must never be enforced by fallback — and a test walks the whole registry in both directions, so an identifier listed without a check fails, and a check written for an unlisted identifier fails too. A hand-maintained set that only the reviewer compares against the code is how this specification's literal-only rule drifted twice before.
- **The expressibility relation stays pinned, and by its owner.** A per-build bound only does work while a value one above the capacity can be framed at all; this module owns the widths and the caller owns the capacities, so the module exposes the predicate `limits_are_expressible` and the caller asserts it at compile time where it states its capacities. `MAX_AGGREGATED_SIGNATURES` is the exception in both directions: it comes from `moonblokz-crypto`, *below* this module, so it is imported and this module pins it itself.
- **The tool's guarantee becomes honest about which build.** `config-encoder` supplies a reference `BuildLimits`, so "whatever this tool accepts, the network accepts" now names a build rather than assuming one; content it emits is accepted by any node whose capacities are at least the reference values, and refused — correctly, with the identifier in the error — by a node built smaller.

**Structural bound checks.** Two kinds are mixed here deliberately. Some state what *this build* can honour — read from the caller's `BuildLimits` for 1, 5, 6, 16, 18 and 19, from an imported constant for 3 — so a different node may accept the same content (1, 3, 5, 6, 16, 18, 19); the rest state what any node must reject as nonsense (2, 4, 7, 9, 10, 11, 12, 13, 14, 15, 17, 20, 21, 22) — including 13, whose two-parameter relation is nonsense on every build alike, which is why no mechanism above it can enforce it. Check 8 is withdrawn and belongs to neither group. Both are exact evidence of invalidity per FR16, and the rejected identifier travels with the error, which is what lets an operator tell the two apart.

1. `max_block_utxo_output ≤ BuildLimits::utxo_unspent_bits` — the per-block available-UTXO bitfield width the **caller** states (FR8). A content that omits the parameter is measured through its code-baked default, as for check 6. A larger value cannot be represented by that node's cache. The capacity is the blockchain's own const generic, passed to `ChainConfiguration::new`, so there is nothing here to pin to it and no window in which the two can disagree. The parameter is **two bytes wide for this bound's sake** (ratified 2026-08-19, and possible only because no chain exists yet — a declared width is permanent wire format, §4.5 rule 2): while it was one byte a declared literal could not exceed 255, so with a 256-bit width the check could never fail and the top of the range could never be used. Two bytes make the out-of-range case representable, which is what a kind-2 bound needs — the refusal path exists for the node whose cache is smaller than the chain demands, and refusing is the whole remedy. The capacity a build states is its bitfield width capped at 255, the most outputs one complex transaction holds: FR51's carry-forward re-creates a dropping block's above-fee outputs in a single zero-input complex transaction (DEC-546), so a chain allowing more per block could owe a carry-forward no creator can build. A chain declaring more is refused here, by every build (DEC-552).
2. `required_support ≥ 1` (FR8) — otherwise ADR-015's `r_eff = min(required_support, ⌊|A'|/2⌋ + 1)` is 0 and `m = min(2·r_eff − 1, |A'|)` yields `m = -1`.
3. `required_support ≤ MAX_AGGREGATED_SIGNATURES` for the active crypto backend ([ADR-015](./blockchain-adrs/ADR-015-approval-subgroup-selection.md)). Only actually signing supporters enter the approval evidence block, so a larger requirement produces approval evidence this build could never aggregate or verify. The limit is per-build, so `required_support` is literal-only (kind 2 below). A content that omits the parameter is measured through its code-baked default (40), so a build whose ceiling is below 40 refuses a chain that keeps the default (DEC-173). *(Restored by the Project Lead on 2026-10-12, reversing the 2026-08-18 clamp to a chain-declared ceiling; built in Story 6.4.)*
4. `vote_scale ≠ 0` — it is the denominator of the FR37 anti-capture rule.
5. `block_size_limit ≤ BuildLimits::block_size_max` — the block capacity the **caller** states, its build's `MAX_BLOCK_SIZE` (the `moonblokz-chain-types` size tier, DEC-220). Like check 1 it lives in `check_build_limit`, and a content that omits the parameter is measured through its code-baked default (2015): a build whose block capacity is smaller refuses a chain that leaves the limit undeclared. The reference build accepts 2015 and refuses 2016, in the blockchain and in `config-encoder` (whose `REFERENCE_BUILD_LIMITS.block_size_max` is 2015). It was a universal check until 2026-11-10, when the block capacity became a property of each build (DEC-227). A block above the build's capacity is refused before intake and is never exact evidence of invalidity (DEC-225).
6. `active_chain_length ≤ BuildLimits::snake_chain_length_max` — the active-chain capacity the **caller** states, its own const generic. Like check 1 it lives in `check_build_limit`, so the resolution guard cannot reach it. A content that omits the parameter is measured through its code-baked default (504), because that is the window the chain will resolve: a build whose capacity is below the default refuses a chain that leaves `W` undeclared.
7. `active_chain_length ≥ 1` — a window has to hold at least one block.
8. *(withdrawn 2026-10-12)* The check on the chain-declared ceiling `max_aggregated_signatures` left with that parameter when check 3 was restored.
9. `max_block_utxo_output ≥ 1` — at zero no transaction output could ever be included in a block.
10. `block_size_limit > HEADER_SIZE` — a limit that cannot admit a fixed header admits no block at all, and every remaining-capacity computation against it underflows. `HEADER_SIZE` is the build's, `58 + SIGNATURE_SIZE` (122 / 106 / 154 B with Schnorr / `bls-min-sig` / `bls-min-pk`, DEC-251); check 19 admits only builds of the chain's scheme, so it is the same on every node that accepts the chain.
11. `block_fill_threshold_percent ≤ 100` — it is a percentage.
12. `1 ≤ vm_fuel_limit ≤ VM_FUEL_LIMIT_MAX`, where the ceiling **equals the code-baked default**. At zero every program silently resolves to its default with no diagnostic anywhere. Unbounded above, one content could hold the core for as long as it asked: every evaluation may spend the whole limit, and a content may carry a program in each of the 126 entries the key space allows. Setting the ceiling at the default makes the budget a **downward-only** knob — a chain may buy itself shorter evaluations, never longer ones — which is the only direction that needs no new number, since the default is the one value §12 grounds. A chain wanting more expensive computed parameters needs that default re-based on hardware measurement, which is a firmware change and a consensus-breaking one. `VM_FUEL_LIMIT_MAX` is a `pub const` of the configuration crate, pinned to the default by a compile-time assertion so the two cannot be edited apart (§12).
13. `tx_fee_per_byte_min ≤ tx_fee_per_byte_max` — an invariant spanning two parameters, so it cannot be expressed as a per-parameter check. A parameter absent from the content contributes its code-baked default, because that is the value the chain will resolve for it.
14. `verification_horizon ≥ 1` — at zero FR58 would admit no chain switch at all, not even to a sibling of the head, so two equal-height branches could never resolve.
15. `verification_horizon < active_chain_length` — at `H = W`, FR58's switch bound `D ≥ S_head − H + 1` admits a common ancestor at `S_tail − 1`, a horizon block below the window, which the in-place walk cannot take: undoing the tail block would subtract a value the window's branch value never held, and the commit would leave the tail on a block that is not on the new chain. With `H < W`, `S_head − H ≥ S_tail`, so every switch FR58 admits has its common ancestor in the window; a chain with `W = 1` is therefore unacceptable (DEC-207, amending DEC-160's `H ≤ W`). Like 13 it spans two parameters, but both are literal-only, so acceptance sees exactly the values the chain resolves (a declared literal or the code-baked default) and the check is total rather than a diagnostic.
16. `active_chain_length + 2 · verification_horizon ≤ BuildLimits::max_blocks` — the block-storage capacity the **caller** states, its own const generic `MAX_BLOCKS`: the window, the horizon, and one side branch of depth `H` must fit (FR58). Like checks 1 and 6 it is acceptance-only, so the resolution guard cannot reach it, but because it spans two parameters it lives in an acceptance-only two-parameter check, `check_window_horizon`, beside `check_build_limit`, not in it, and it is measured on the declared-or-default values: a content that omits either parameter is measured through its code-baked default (504 + 2 · 50 = 604; the reference build has 654 slots, DEC-560). Check 15 is applied in the same place, on the same values.
17. `max_node_count ≥ 1` — node 0, registered by block #0, exists on every chain, so a cap of zero admits no chain at all.
18. `max_node_count ≤ BuildLimits::node_count_max` — the node capacity the **caller** states, its const generic `MAX_NODES`, which sizes every node-id-indexed array. Like check 6 it lives in `check_build_limit`, and a content that omits the parameter is measured through its code-baked default (1000): a build with fewer node slots refuses a chain that leaves the cap undeclared. Under an accepted chain no registered node id can exceed the build's arrays, because a registration or balance block at or above `max_node_count` is exact evidence of invalidity (BC-FR6, BC-FR50, DEC-228).
19. `signature_scheme == BuildLimits::signature_scheme` — the build's signature scheme, `moonblokz_crypto::SIGNATURE_SCHEME` (0 `schnorr`, 1 `bls-min-sig`, 2 `bls-min-pk`), which the **caller** states. Unlike the `≤` arms it is an equality: a build verifies only its own scheme's signatures. Like check 18 it lives in `check_build_limit`, and a content that omits the parameter is checked through its code-baked default (0), so a BLS build refuses a chain without ID 33. On the network a block of another scheme fails to frame or verify at Tier 1 before acceptance runs; the check is the explicit refusal at genesis and in `config-encoder`'s acceptance pass (DEC-252; built in Story 6.17).
20. `block_size_limit ≥ HEADER_SIZE + approval_fixed_size(2 · required_support − 1, required_support) + 8` — the approval evidence's fixed part (`moonblokz-chain-types`: prefix, `⌈m/8⌉ B` bitmap, the scheme's aggregate for `required_support` signers, `late_count`; DEC-195, DEC-242) and one 8 B late-node entry must fit a block. Without the fixed part a deviation on this chain could never be approved: the proposer's builder would always refuse (BC-FR27). Without the entry the originally-top node, the late-node list's first entry, would go unpenalised (BC-FR37, DEC-344). The builder writes `r_eff ≤ required_support` signers over `m ≤ 2 · required_support − 1` members and the fixed part grows with both, so its approval evidence always has that room. The check also requires `block_size_limit ≥ HEADER_SIZE + TWIN_FACT_SIZE`, room for an FR71 twin fact block (`moonblokz-chain-types`; a fixed `2 · HEADER_SIZE + 36` B, 280 / 248 / 344 B with Schnorr / `bls-min-sig` / `bls-min-pk`, DEC-504): without it no equivocation on the chain could be recorded, so the FR72 penalty — the main deterrent once twins are resolved by branch value (DEC-503) — would never apply, because Tier 1 refuses a block above the limit (BC-FR71, DEC-507). The larger floor applies. The approval evidence floor is 1 469 / 189 / 285 B at `required_support = 40`; the fact block's is the larger on every BLS chain at every `required_support` (the evidence floor is 180–192 / 276–288 B) and on Schnorr chains at `required_support ≤ 3` (at 3: 280 against 276 B; at 4: 280 against 308 B). Both parameters are literal-only, so like check 16 it spans two parameters and is acceptance-only; `HEADER_SIZE` and the aggregate size are the build's, the same on every node by check 19. At the defaults (2 015 B, 40) the fixed part is 1 339 / 75 / 123 B with Schnorr / `bls-min-sig` / `bls-min-pk`. Check 2 runs before it, so `2 · required_support − 1` cannot underflow; a refusal names `block_size_limit`. *(Ratified by the Project Lead on 2026-11-17, DEC-257; built in Story 6.7, `check_evidence_room`. The late entry: Project Lead, 2026-11-27, DEC-345; Story 7.7. The fact-block room: Project Lead, 2026-12-13, DEC-482; Story 8.6; narrowed to the fixed twin fact block by DEC-507, 2026-12-15, Story 8.7.)*
21. `verification_horizon ≥ 3` and `active_chain_length mod K == 0`, where the slot spacing `K` is `⌊H/4⌋` for `H ≥ 12`, `⌊H/2⌋` for `6 ≤ H < 12` and `H` below (`clean_slot_spacing`) — the FR48 clean slots (BC-FR48, DEC-265, DEC-502): a block at `s ≡ K − 1 (mod K)` must be clean, and only with `K` dividing `W` is the block a slot block drops (`s − W`) itself a slot block, so a slot never has a due replay. Each deviation run's approval evidence takes one clean slot, so a twin fact block held back by `r` back-to-back runs — carry-forwards due at every other position — lands by `s + 1 + (r + 1)·K`, while its producer holds the other twin (BC-FR58): with the quartered spacing two runs always fit before `s + H` (three at the defaults), and the FR72 penalty reaches the chain (DEC-506, DEC-551). At `K = 2` the slot class `s ≡ 1 (mod 2)` holds block #1, the chain-config genesis block (FR54), which is never clean, and the block that drops it (`1 + W`) would be a slot owing its replay; at `K = 1` every position would be a slot. `H ≥ 3` keeps #0 and #1 off the slots (raised from 2 at Story 6.7 dev-story, 2026-11-19); the halved spacing starts at `H = 6`, the first horizon where `⌊H/2⌋ ≥ 3`, and the quartered one at `H = 12`, the first where `⌊H/4⌋ ≥ 3`, so `K ≥ 3` always. Both parameters are literal-only, so like checks 15 and 16 it is acceptance-only and measured on the declared-or-default values, in `check_window_horizon`; check 14 runs first, so the modulus is never zero; a refusal names `verification_horizon`. The defaults pass (`K = 12`, 504 mod 12 = 0). *(Ratified by the Project Lead on 2026-11-18, DEC-265; built in Story 6.7. Spacing `K` ratified 2026-12-15, DEC-502; built in Story 8.5; its reason restated by DEC-506, Story 8.7; quartered from `H = 12` with the default `W` 504 on 2026-12-22, DEC-551, Story 9.5.)*
22. `parent_recovery_per_head_retry_interval_ms`, `parent_recovery_min_emit_interval_ms`, `mempool_replenishment_interval_ms` and `deviation_replay_insertion_delay_ms` (IDs 8, 9, 22, 27) are each `≥ 1` — each is the minimum interval between two emissions of the same kind by one node (the BC-FR19 per-head retry, the BC-FR46 global parent-recovery cooldown, the BC-FR46 replenishment request, the BC-FR29 replay insertion). At 0, ID 9 or ID 22 makes the blockchain's scheduling pull call back at once after every emission — the core spins and the radio floods (BC-NFR3) — and ID 8 or ID 27 is bounded only by another mechanism (ID 9's cooldown; a run's obligation count), a dependence the rule removes together with any "0 = never" reading in a consumer. A universal limit, like check 11: acceptance refuses a declared literal 0, and §5.1's resolution guard makes a program that computes 0 fall through to the code-baked default. `≥ 1` is no meaningful floor (1 ms still sends back to back); a real floor would be a relation between parameters. IDs 1, 2 and 31 are waits before a one-time event or a creator-order-bounded step, where 0 means no wait, and keep accepting 0 (DEC-411); the radio parameters (§4.2) are outside the rule. *(Ratified by the Project Lead on 2026-12-06, DEC-462; Story 8.4.)*

**The order of the checks carries no meaning.** Acceptance runs no program, so no budget is spent before check 12 has run; the checks apply in entry order, and the first violation found is the one reported. `vm_fuel_limit` bounds every evaluation at resolution time, where each accessor invocation starts a fresh budget (§5.1).

The last of these is worth spelling out, because it settles what `W` is. The active-chain window length is **chain configuration**, not a build-time property of a node: every node on a chain must retain the same window, or they do not agree on what has dropped out of it. But a node cannot resize compile-time arrays from chain content, so the const generic becomes a **capacity** — `SNAKE_CHAIN_LENGTH_MAX` — and the chain-configured `W` must fit inside it. A node whose capacity is below the chain's `W` cannot participate and rejects the configuration; a node whose capacity exceeds it simply uses part of what it allocated. This is exactly the pattern `max_block_utxo_output ≤ AVAILABLE_UTXO_BYTES · 8` already establishes: the chain states the requirement, the compile-time constant states what this build can honour, and the check at acceptance is where the two meet.

**Acceptance runs no program.** The bounds are checked on **declared literals only**. A program may read chain-info, which no acceptance-time context can supply, so any acceptance-time evaluation is partial by construction. The resolution model already covers a misbehaving program completely: a trap or an exhausted budget fails that tier and the value falls through to the code-baked default and then to the code-baked fallback literal, deterministically and identically on every node (§5.1, §7.3). Placing a second, incomplete check in front of a total mechanism buys no coverage and costs device code size, a second failure taxonomy, and a rule that would have to be revisited each time a chain-info value is allocated. Ratified 2026-08-18.

**Bound checks and value forms.** A bound is only enforceable where its limit is knowable, and the *limit* — not the parameter — decides how. That gives three kinds, and the registry's value-form column is what implements the distinction.

**1. A universal limit — enforced at acceptance and at resolution.** `vote_scale ≠ 0`, `required_support ≥ 1`, `verification_horizon ≥ 1`, `max_node_count ≥ 1`, `block_fill_threshold_percent ≤ 100`, the four repeat intervals `≥ 1` (check 22), and the block format's own `HEADER_SIZE`: the limit is a constant of the protocol, identical on every build of the chain's scheme (`HEADER_SIZE` differs per scheme, and check 19 refuses a build of another). Acceptance checks a declared literal; §5.1's resolution guard checks a *computed* value with the same predicate, and a violation fails that tier. Such a parameter may therefore admit a program (IDs 6, 8, 9, 20, 22, 27) without any node ever reading an illegal value, because every node reaches the same verdict on the same content.

**2. A limit that is a capacity of the local build — acceptance only, so the parameter is literal-only.** `block_size_limit`, `max_block_utxo_output`, `active_chain_length`, `verification_horizon` and `max_node_count` against the caller's `BuildLimits` (IDs 3, 4, 21, 30 and 32), `required_support ≤ MAX_AGGREGATED_SIGNATURES` (ID 10, imported from `moonblokz-crypto`), and `signature_scheme` equal to the caller's `BuildLimits::signature_scheme` (ID 33). At acceptance such a bound is safe *because* the response is refusal: a node that cannot honour the declared value rejects the chain and stops participating, and a node that is absent cannot diverge. As a resolution-time fallback the same bound would be unsafe — a fallback keeps the node participating with a *different value* than a differently-built node resolves, with no error on either side, which is the silent split of §3.4 reached through the bounds instead of the keys. These parameters are literal-only so that the decision cannot reach the resolution path at all; the crate asserts the form at compile time.

**3. A ceiling the chain declares itself — a clamp, which restores dynamism without a divergence point.** A parameter that must stay computable under a per-build ceiling can have the *chain* declare the ceiling as a separate literal (kind 2, refused at acceptance if this build cannot honour it) and clamp the resolved value to it; both operands then come from the same content, so the result is identical on every node. No parameter uses this kind today. `required_support` did from 2026-08-18 to 2026-10-12, when the Project Lead returned it to kind 2 — ADR-015's original rule — and retired its chain-declared ceiling `max_aggregated_signatures`; that parameter never reached a chain, and its ID 5 now carries `mining_reward` (§4.1).

**The remaining literal-only parameters are so for unrelated reasons:** the array-typed ID 17 (the VM has no array-valued result form), and the execution budget ID 29 (resolving the budget must not itself require running a program). ID 3 `block_size_limit` was literal-only by ratified decision (DEC-099) while its ceiling was a constant of the block format; since that ceiling became the build's block capacity (DEC-227) it is literal-only as kind 2.

**The one bound no mechanism above can enforce** is the *relational* fee range, `tx_fee_per_byte_min ≤ tx_fee_per_byte_max`: no per-parameter predicate can see two values, so neither the acceptance check nor the resolution guard can be made total for it. Acceptance checks it on declared literals — substituting a code-baked default for an absent or program-valued parameter — which makes it a **founder-facing diagnostic**: `config-encoder` runs the same pass, so a typo in two declared literals is caught before a chain exists. It is not a guarantee, because a computed fee is unknowable at that point.

Ratified 2026-08-18: **the consumer resolves an inconsistent range at the point of use.** The fee policy that reads these two parameters must not assume `min ≤ max`, and whatever it does about an inverted range must be deterministic — every node reads the same content and must arrive at the same fee. Deliberately not solved with a clamp here: a clamp would pick one of the two values as authoritative, which is a fee-policy decision rather than a configuration one.

---

## 7. The virtual machine

### 7.1 Machine model

A stack machine over `u64`:

- an **operand stack** of fixed maximum depth,
- a fixed array of **local slots**,
- a read-only **argument vector** supplied by the caller (empty for a configuration parameter, §4.5),
- a **program counter** over the bytecode,
- a **fuel counter**, decremented per executed instruction by that instruction's cost (§7.3),
- a **host handle** for host calls (§7.4).

There is no heap, no linear memory, and no host state beyond the handle. Arithmetic is unsigned and **saturating** on overflow and underflow; there are no signed operations. Division and modulo by zero yield `0` rather than trapping — a deliberate choice, because the divisor may be computed at runtime — from another parameter or from chain-info — and the accessor surface must remain total.

**Initial state is fully defined.** Local slots are zero-initialized before execution and no instruction may read machine state that was never written. An implementation-defined initial state would make results implementation-dependent, which on a consensus-bearing value is a correctness fault rather than a quality-of-implementation issue.

Instruction and immediate encoding is little-endian, matching the wire convention.

### 7.2 Bytecode format

#### 7.2.1 Program encoding

A program is a bare byte string — there is no header, no magic number, and no length prefix inside the program itself. Its length comes from the framing that carries it (`value_length` in §3.1), and its interpretation comes from the chain, which pins it (§7.6).

Instructions are variable-length: one **opcode byte**, followed by that opcode's immediate operand, if it has one. Immediates are little-endian, matching the wire convention everywhere else in the project. Instructions are decoded strictly sequentially from offset 0; there is no alignment requirement and no padding.

**Maximum program length is 255 bytes**, imposed by the one-byte `value_length` of the TLV framing rather than by the machine. That is a real design constraint on what a parameter program can express, and it is deliberate: a configuration payload competes for the same 2015-byte block as everything else, and programs at this scale stay auditable by eye. Widening `value_length` to two bytes above a designated key range is a recorded forward-extension path (§3.3), not an implemented one.

**Execution ends at `RET`.** Nothing requires `RET` to be the last byte of the program, and nothing scans for it ahead of time: a program whose control flow leaves the byte range simply traps (§7.3) and resolution falls to the next tier.

**Jump displacements are relative to the address of the following instruction** — that is, to the program counter *after* the jump opcode and its two immediate bytes have been consumed. A displacement of `0` therefore falls through, a negative displacement loops backwards. Displacements are two's-complement `i16`, little-endian. A destination outside the program traps. A destination *inside* the program is always meaningful, including one that lands in the middle of what the author intended as an instruction: decoding simply resumes at that offset, and the bytes there are decoded as instructions. There is no notion of an instruction boundary at runtime, so there is nothing to check — and because every node decodes the same bytes the same way, the result stays deterministic, which is the only property that matters here.

#### 7.2.2 Opcode space

Bytecode is permanent: once a chain exists, a program's bytes cannot be reinterpreted. The opcode space is therefore partitioned up front in aligned 16-byte blocks, with the room that current instructions do not need left explicitly reserved, so that later additions extend the encoding rather than filling in whatever bytes happened to be free.

| Range | Group | Status |
|---|---|---|
| `0x00` | — | **Permanently unallocated** |
| `0x01`–`0x0F` | Control and return | 4 allocated, 11 reserved |
| `0x10`–`0x1F` | Constants | 4 allocated, 12 reserved |
| `0x20`–`0x2F` | Stack | 3 allocated, 13 reserved |
| `0x30`–`0x3F` | Locals and arguments | 3 allocated, 13 reserved |
| `0x40`–`0x4F` | Arithmetic | 7 allocated, 9 reserved |
| `0x50`–`0x5F` | Bitwise | 6 allocated, 10 reserved |
| `0x60`–`0x6F` | Comparison | 6 allocated, 10 reserved |
| `0x70`–`0x7F` | Host calls | 2 allocated, 14 reserved |
| `0x80`–`0x8F` | Linear memory | Reserved, unallocated |
| `0x90`–`0x9F` | Persistent state | Reserved, unallocated |
| `0xA0`–`0xAF` | Byte-valued operands and results | Reserved, unallocated |
| `0xB0`–`0xBF` | Call frames | Reserved, unallocated |
| `0xC0`–`0xFF` | — | Reserved, unassigned |

`0x00` is permanently unallocated on purpose: zero is what a truncated, padded, or zero-initialized buffer is made of, and the most likely accidental "program" is a run of zero bytes. Keeping `0x00` undefined means such a buffer traps on its first instruction instead of executing something.

Every reserved opcode is undefined and traps at runtime (§7.3). The reservations record intent only — nothing behind them is designed or implemented, and §13 explains why they are worth writing down at this stage.

`0x71` `GETCHAININFO` was allocated before it was built because it was designed: §4.6 specifies it, and an opcode is permanent, so its number is fixed when the instruction is specified and not when it is built. *(Allocation ratified by the Project Lead on 2026-08-31; implemented by Story 5.12.)*

#### 7.2.3 Instruction reference

Stack effects are written left-to-right with the **top of stack on the right**: `[lhs rhs] → [result]` consumes `rhs` from the top and `lhs` beneath it, and leaves `result`. All arithmetic is unsigned `u64`; every instruction costs one fuel unit (§7.3).

**Control and return**

| Op | Mnemonic | Immediate | Stack | Semantics |
|---|---|---|---|---|
| `0x01` | `RET` | — | `[value] → []` | Ends execution; `value` is the program's result. |
| `0x02` | `JMP` | `rel: i16` | `[] → []` | Unconditional branch to `next_pc + rel`. |
| `0x03` | `JMPZ` | `rel: i16` | `[value] → []` | Branch to `next_pc + rel` if `value == 0`. |
| `0x04` | `JMPNZ` | `rel: i16` | `[value] → []` | Branch to `next_pc + rel` if `value != 0`. |

**Constants**

| Op | Mnemonic | Immediate | Stack | Semantics |
|---|---|---|---|---|
| `0x10` | `PUSH_U8` | `imm: u8` | `[] → [value]` | Pushes `imm` zero-extended to `u64`. |
| `0x11` | `PUSH_U16` | `imm: u16` | `[] → [value]` | Pushes `imm` zero-extended to `u64`. |
| `0x12` | `PUSH_U32` | `imm: u32` | `[] → [value]` | Pushes `imm` zero-extended to `u64`. |
| `0x13` | `PUSH_U64` | `imm: u64` | `[] → [value]` | Pushes `imm`. |

**Stack**

| Op | Mnemonic | Immediate | Stack | Semantics |
|---|---|---|---|---|
| `0x20` | `POP` | — | `[value] → []` | Discards the top. |
| `0x21` | `DUP` | — | `[value] → [value value]` | Duplicates the top. |
| `0x22` | `SWAP` | — | `[lhs rhs] → [rhs lhs]` | Exchanges the top two. |

**Locals and arguments**

| Op | Mnemonic | Immediate | Stack | Semantics |
|---|---|---|---|---|
| `0x30` | `LOAD` | `slot: u8` | `[] → [value]` | Pushes local slot `slot` (zero-initialized before execution). |
| `0x31` | `STORE` | `slot: u8` | `[value] → []` | Writes `value` to local slot `slot`. |
| `0x32` | `ARG` | `index: u8` | `[] → [value]` | Pushes argument `index` of the invocation. |

**Arithmetic** — all binary, `[lhs rhs] → [result]`

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x40` | `ADD` | `lhs + rhs`, saturating at `u64::MAX`. |
| `0x41` | `SUB` | `lhs − rhs`, saturating at `0`. |
| `0x42` | `MUL` | `lhs × rhs`, saturating at `u64::MAX`. |
| `0x43` | `DIV` | `lhs / rhs`; **`0` when `rhs == 0`**. |
| `0x44` | `MOD` | `lhs mod rhs`; **`0` when `rhs == 0`**. |
| `0x45` | `MIN` | The smaller of `lhs` and `rhs`. |
| `0x46` | `MAX` | The larger of `lhs` and `rhs`. |

**Bitwise**

| Op | Mnemonic | Stack | Semantics |
|---|---|---|---|
| `0x50` | `AND` | `[lhs rhs] → [result]` | Bitwise `lhs & rhs`. |
| `0x51` | `OR` | `[lhs rhs] → [result]` | Bitwise `lhs \| rhs`. |
| `0x52` | `XOR` | `[lhs rhs] → [result]` | Bitwise `lhs ^ rhs`. |
| `0x53` | `NOT` | `[value] → [result]` | Bitwise complement of `value`. |
| `0x54` | `SHL` | `[lhs rhs] → [result]` | `lhs << rhs`; **`0` when `rhs ≥ 64`**. |
| `0x55` | `SHR` | `[lhs rhs] → [result]` | `lhs >> rhs`; **`0` when `rhs ≥ 64`**. |

**Comparison** — all binary, `[lhs rhs] → [result]`, pushing `1` for true and `0` for false

| Op | Mnemonic | Semantics |
|---|---|---|
| `0x60` | `EQ` | `lhs == rhs` |
| `0x61` | `NE` | `lhs != rhs` |
| `0x62` | `LT` | `lhs < rhs` |
| `0x63` | `LTE` | `lhs ≤ rhs` |
| `0x64` | `GT` | `lhs > rhs` |
| `0x65` | `GTE` | `lhs ≥ rhs` |

**Host calls**

| Op | Mnemonic | Immediate | Stack | Semantics |
|---|---|---|---|---|
| `0x70` | `GETCONFIG` | `key_id: u8`, `argc: u8` | `[arg₀ … arg_{argc−1}] → [result]` | Resolves parameter `key_id` through the host (§7.4) and pushes its value. A parameter takes no arguments, so the host accepts only `argc = 0` (§4.5); the VM itself consumes exactly `argc` operands from the stack, with argument `0` deepest and argument `argc−1` on top — the order in which they were pushed. |
| `0x71` | `GETCHAININFO` | `key_id: u8`, `argc: u8` | `[arg₀ … arg_{argc−1}] → [result]` | Reads chain-info `key_id` through the host (§7.4) and pushes its value. Operand order and consumption are `GETCONFIG`'s exactly; adds no nesting depth (§4.6). |

`GETCONFIG` is how one parameter is defined in terms of another, and `GETCHAININFO` is how a parameter reads the chain. Both dispatch through the general host entry point of §7.4 rather than as special cases, which is why the second capability needed no new machinery. `GETCONFIG`'s nested evaluation draws from the same fuel budget as its caller (§7.3); `GETCHAININFO` cannot re-enter the VM at all, so it adds no nesting depth (§4.6).

**The instruction is self-describing**: it carries the argument count rather than the VM obtaining it from the registry. The alternative would require the machine to ask the host how many operands to take before it could assemble the call, since how many arguments a key accepts is registry knowledge and the registry belongs to the configuration module — which would make the VM's coupling to MoonBlokz a two-way conversation rather than the single callback of §7.4. Encoding the count keeps the machine ignorant of what a parameter is, and it is the form that generalizes: a future call instruction (opcode group `0xB0`–`0xBF`) addresses a callee with no registry behind it at all.

The cost is that `argc` can disagree with what the host accepts — 0 for every parameter (§4.5), the chain-info registry's arity for `GETCHAININFO` (§4.6) — so **the host validates the count**. It is the only party that can: it owns both registries. A mismatch is declined like any unresolved parameter, which is a runtime fallback rather than a live hazard — the `config-encoder` resolves each key through the registry when it assembles the content (§11), so the authoring path cannot emit a mismatch in the first place — which is the whole of the protection, since §6 evaluates no program.

Three definitional choices above are worth naming, because each removes a failure mode rather than merely picking a behaviour: division and modulo by zero yield `0`, shifts of 64 or more yield `0`, and subtraction saturates at `0`. Together with saturating addition and multiplication, this makes **every arithmetic instruction total** — no operand combination can trap. What remains able to fail is structural (fuel, stack depth, nesting), never arithmetic.

#### 7.2.4 Textual form

Bytecode has a readable form, and it is specified here rather than left to the assembler. Two reasons. The byte encoding is permanent, so its human-facing rendering should be too — a program written down in a review, a bug report, or a test fixture must mean the same thing in five years. And the round-trip through `vm-asm` and `vm-dis` is the conformance test for the instruction set (§11); a round-trip is only meaningful if both ends target a defined text, otherwise the two tools merely agree with each other.

**Lexical rules.** One instruction per line. Everything from a `;` to the end of the line is a comment. Blank lines are allowed. Mnemonics are the ones in §7.2.3 and are accepted case-insensitively. Leading and trailing whitespace is insignificant.

**Operands.** A numeric operand is decimal, or hexadecimal with a `0x` prefix. Jump displacements may be written as a signed decimal, but normally a label is used instead.

**Labels.** A label is `name:` — either on a line of its own or preceding an instruction on the same line. A jump takes either a label name or an explicit displacement; the assembler resolves a label to the displacement from the following instruction (§7.2.1). Label names are `[A-Za-z_][A-Za-z0-9_]*`.

**`PUSH` is an alias.** Written without a width, `PUSH n` assembles to the **narrowest** encoding that holds `n` — `PUSH_U8`, then `PUSH_U16`, `PUSH_U32`, `PUSH_U64`. The rule is deterministic, and it matters: programs live in a 255-byte budget, and an author who reaches for `PUSH_U64` out of habit spends five bytes where one would do. The explicit forms remain available and are what the disassembler emits.

**Canonical form.** `vm-dis` emits exactly one text for a given program: uppercase mnemonics, one instruction per line, a single space before an operand and a comma-and-space between the two operands of a host call, decimal immediates, explicit `PUSH_*` widths, no comments, labels named `L0`, `L1`, … numbered by ascending target offset and placed on their own lines, LF line endings.

A jump whose destination does not begin a linearly decoded instruction is rendered as an explicit signed decimal displacement rather than a label: there is no line to attach a label to, and the displacement is what keeps the round trip exact.

Therefore `assemble(disassemble(bytes)) == bytes` for every program `vm-asm` accepts, and `disassemble(assemble(text))` is the canonical rendering of whatever the author wrote. The qualification matters in one case: a program whose jump destination leaves the byte range decodes and disassembles, but `vm-asm` refuses to reassemble it, because diagnosing exactly that is what §11 asks of the assembler. Its bytes remain inspectable through `vm-dis`.

**`GETCONFIG` takes a number, not a name.** The assembler belongs to `moonblokz-vm`, which knows nothing about the parameter registry (§2), so the first operand is the numeric identifier and the second is the argument count. Both operands are written on one line, separated by a comma. Parameter names are a `config-encoder` convenience: in its input, `@inter_block_interval_ms` resolves through the registry to the identifier before the source reaches the assembler, and the encoder is also where an argument count that contradicts the registry is caught. The layering is visible in the syntax on purpose.

**Example — a derived parameter.** The grace-period window as half the inter-block interval, reading parameter 1 rather than restating its value:

```
GETCONFIG 1, 0     ; inter_block_interval_ms, no arguments
PUSH 2
DIV
RET
```

Seven bytes: `70 01 00 10 02 43 01`. Written in the encoder's input the first line would be `GETCONFIG @inter_block_interval_ms, 0`.

**Example — a parameter reading chain-info.** The registration price growing with network size, clamped. It takes effect only where the consuming call site binds a chain-info source (§4.6 rule 5); elsewhere the read declines and the default applies:

```
; registration_price = min(1000 + 5 * registered_node_count, 50000)
GETCHAININFO 1, 0
PUSH 5
MUL
PUSH 1000
ADD
PUSH 50000
MIN
RET
```

Fifteen bytes, and worth reading against the encoding rules once:

```
71 01 00     GETCHAININFO 1, 0
10 05        PUSH_U8 5
42           MUL
11 E8 03     PUSH_U16 1000      ; little-endian
40           ADD
11 50 C3     PUSH_U16 50000
45           MIN
01           RET
```

**Example — a loop.** Compounding growth, one step per hundred registered nodes, which is the shape that needs backward jumps and therefore fuel rather than static analysis:

```
        PUSH 1000          ; price
        GETCHAININFO 1, 0  ; registered_node_count
        PUSH 100
        DIV                ; [price tiers]
loop:   DUP
        JMPZ done
        PUSH 1
        SUB                ; tiers -= 1
        SWAP               ; [tiers price]
        DUP
        PUSH 10
        DIV
        ADD                ; price += price / 10
        SWAP               ; [price tiers]
        JMP loop
done:   POP
        RET
```

Twenty-eight bytes. At a thousand registered nodes the loop runs ten times and the whole evaluation costs 118 fuel units — four in the prologue, eleven per iteration, two to fall out, two to finish — a useful sense of scale for the budget in §12, and a reminder that the interesting limit here is the 255-byte program, not the arithmetic.

A closing observation on the literal-versus-bytecode choice: for a `u64` parameter holding a small number, a program is often *smaller* than the literal — `PUSH 60000 / RET` is four bytes against the literal's eight. Prefer the literal anyway. It is checkable by eye, needs no evaluation at acceptance, and cannot be misread; four bytes is not worth turning a constant into a program.

### 7.3 Limits and failure

Every way a program can fail is a runtime condition. There is **no load-time verification pass**; the end of this section explains why.

A program terminates without a result when:

- **fuel is exhausted** — the fuel counter reaches zero,
- **the operand stack overflows or underflows** — it exceeds its maximum depth, or an instruction consumes an absent operand,
- **the nesting depth is exceeded** — `GETCONFIG` recursion passes the fixed maximum,
- **the opcode is undefined** — a reserved or unassigned byte is decoded (§7.2.2),
- **an instruction is truncated** — an immediate, or the opcode itself, extends past the end of the program; this is what a program running past its last instruction reaches,
- **control flow leaves the program** — a jump computes a destination outside the byte range,
- **an operand index is out of range** — an `ARG` index at or above the invocation's arity, or a `LOAD` / `STORE` slot outside the local-slot array,
- **a host call does not resolve** — `GETCONFIG` names a parameter the host declines, either because it is unallocated or because it declares an argument (parameters take none, §4.5); or `GETCHAININFO` names a chain-info value the host declines, for the same two reasons or because the value is not served at this call site (no source bound, or not available — §4.6 rule 5).

The program counter moves only by sequential advance or by a jump, so the two conditions above that concern leaving the program partition every way of doing so.

**The VM reports; it does not decide.** Execution returns a typed outcome and applies no policy of its own:

```rust
pub enum VmOutcome {
    Completed(u64),
    Trapped(TrapReason),   // every condition listed above except fuel exhaustion
    OutOfFuel,
}
```

The configuration module maps both non-`Completed` outcomes onto the next resolution tier (§5.1), so within this specification every condition above has the same effect: the tier fails, resolution moves on, and nothing is observable to the accessor's caller, whose surface remains total. The separation matters beyond this specification — a different caller may need a different policy for the same outcomes (§13.5) — and a VM that folded the policy into itself could not serve one.

**Fuel is charged per instruction from a cost table**, not one unit per instruction. Every instruction defined in §7.2 costs one unit today, which makes the table trivially uniform at present; `GETCONFIG` additionally consumes whatever the nested evaluation spends from the shared budget. The table exists in this form from the start because it is consensus-critical and effectively permanent: a cost change changes which programs exhaust their budget, and therefore changes returned values. Introducing a table later — when an instruction whose real cost is not one unit first appears — would be a retroactive change to every chain's results.

**Fuel is one budget per accessor invocation, shared across nesting.** A `GETCONFIG` sub-evaluation draws from the same budget as its caller, and exhaustion aborts the whole invocation rather than just the sub-evaluation. Per-sub-evaluation budgets would let a program compose arbitrarily many sub-evaluations, each individually under the limit, and evade the bound entirely. The budget is fresh per tier, not per nesting level (§5.1).

Cyclic references between parameters are not detected statically either. A cycle is caught at runtime by the nesting-depth limit and, failing that, by fuel — with the ordinary fallback outcome.

**Why there is no verifier.** A load-time pass could catch some of the conditions above — undefined opcodes, truncated immediates, out-of-range jump destinations and operand indices — but it could not catch the rest. Fuel exhaustion, stack depth and nesting depth are not decidable ahead of a run once the instruction set has backward jumps, and a jump into the middle of an intended instruction is not an error at all (§7.2.1). The runtime therefore has to be total regardless, and every condition needs defined behaviour there anyway. A verifier would not remove a single runtime check: it would duplicate a subset of them in a second code path, on a device where code size is a budgeted resource, in order to turn a fallback into a rejection for some inputs and not others. The runtime handling is the whole mechanism, and it is one mechanism.

The same argument rules out checking programs at **acceptance** time, and §6 does not: an evaluation pass could not supply chain-info, so it would be the same partial duplicate of the runtime's checks, merely moved earlier. What *is* still caught before a chain commits to a configuration is everything that does not require running anything: the framing-level checks at decode time — unallocated parameter identifier, duplicate key, literal width mismatch, bytecode under a literal-only key (§3.4) — because resolution cannot proceed without them, and the structural bounds on every declared literal (§6). Breakage inside a program reaches the runtime, where it falls back deterministically and identically on every node. The host-side assembler (§11) is where a structurally broken program is meant to be caught, before it is ever signed into a chain.

### 7.4 Host seam

The VM does not know what a parameter is. Host-backed instructions are dispatched through a single general entry point implemented by the configuration module:

```rust
pub trait VmHost {
    fn call(&self, func_id: u16, selector: u8, args: &[u64], fuel: &mut Fuel) -> Option<u64>;
}

pub const HOST_RESOLVE_CONFIG: u16 = 0;    // selector = parameter id, args = empty (§4.5)
pub const HOST_READ_CHAIN_INFO: u16 = 1;   // selector = chain-info id (§4.6, Story 5.12)
```

Two host functions are allocated, and both are implemented. The entry point is general rather than parameter-specific so that later host capabilities are new `func_id` values rather than new trait methods — an added method is a breaking change for every implementor, an added identifier is not. The ratified chain-info space (§4.6) is the second such capability, and the reason the seam was shaped this way: `HOST_READ_CHAIN_INFO` = 1, selector = chain-info identifier, reached by `GETCHAININFO` (opcode `0x71`, §7.2.2). A `func_id` is permanent for the same reason its opcode is.

The selector travels beside the arguments rather than inside them so that the machine can hand over a slice of its operand stack exactly as it stands. Folding the parameter identifier into `args` would mean assembling `[key, arg₀ …]` somewhere, and the only place to assemble it without a second array is the operand stack itself — which borrows a free slot and makes `GETCONFIG` overflow a full stack even where its net stack effect is zero. Keeping them separate is what leaves the instruction's stack effect precisely what §7.2.3 states.

The remaining fuel is threaded through the call so that nested evaluation draws from the caller's budget. `None` propagates as a failed evaluation of the calling program.

`args.len()` is the count the *program* declared, which the machine does not check, so validating it — 0 for a parameter, the chain-info arity for a chain-info read — is the host's responsibility and no one else's: it holds both registries, and the machine deliberately does not (§7.2.3). Declining is the whole of the remedy: it reaches the program as a failed host call and resolution falls to the next tier.

This is the whole of the VM's coupling to MoonBlokz: an identifier it does not interpret, and a callback it does not implement.

### 7.5 Deliberate non-features

Two capabilities are absent by decision, not by omission. Both are cheap to add later and impossible to remove later, which is why they are settled now.

**A program cannot observe its remaining fuel.** There is no instruction that reads the fuel counter. Exposing it would let a program branch on how much budget is left, which makes its result a function of the cost table — and the cost table is then frozen forever, because any repricing would silently change the behaviour of every program that inspects it. The EVM's `GAS` opcode is the cautionary case. Without introspection, the cost table remains something that could in principle be revised for a future chain; with it, it never can.

**A program cannot observe anything node-local or non-deterministic.** No wall-clock time, no randomness, no node-specific quantity — the local node's neighbour count, link qualities, queue depths, or storage occupancy — and no mempool content, which is network-held runtime state that never converges. Every input is another configuration parameter or (§4.6) a quantity derived from the active chain itself. The second class is admissible for the same reason the first is: it is agreed content, so a value computed from it is a value the network can agree on. This is the same rule that keeps radio parameters free of node-local inputs (§10.2), and for the same reason: a value that differs between nodes cannot be a value the network agrees on, and configuration exists precisely to be agreed on.

### 7.6 Instruction-set versioning

Configuration bytecode carries **no instruction-set version marker**, and this is a decision rather than an oversight. The configuration content is signed by node #0, is byte-invariant for the lifetime of the chain, and is reproduced byte-identically in every replay; the chain's configuration therefore pins its own interpretation, and an in-band version field would be a permanently stored constant that can never vary.

That reasoning is specific to configuration content and does not generalize. Any future artifact whose bytecode is authored independently of the chain's genesis — a deployed program, in the sense of §13 — must carry a version marker in its own deployment record, or the engine that executes it can never be revised. The absence of a version field here should not be read as a precedent for that case.

---

## 8. Lifecycle and persistence

### 8.1 Commitment states

The module holds at most one configuration content at a time, in one of three states: **absent** (no configuration; `active_configuration()` returns `None`), **tentative**, or **durable**.

- **Tentative load** — during Collecting phase, the first chain-config block whose FR7 content-signature verifies and whose content passes acceptance is loaded tentatively, so configuration-derived parameters become available for staged validation (FR8).
- **Durable promotion** — at the Processing→Ready transition, once the candidate active-chain segment's chain-config content has been verified byte-identical to the tentative content, the configuration is committed once and locked for the lifetime of the chain (FR8). At genesis the durable lock is established directly (FR54).
- **Discard** — the tentative content is dropped on the FR8 mismatch path, and the module returns to absent before adopting a new tentative.

A second durable promotion is refused, not silently re-applied.

**Single-buffer requirement.** Tentative and durable content are never two different values at once: promotion flips a flag over the same retained bytes. The module retains **one** `MAX_PAYLOAD_SIZE` buffer plus its state flag, which keeps its RAM footprint equal to the retention the blockchain performs today.

### 8.2 Who calls storage

The **blockchain** owns the storage handle and performs every storage call; the configuration module is a pure state machine over content bytes and has no storage dependency. This keeps the timing of the durable commit where the decision that triggers it lives — the FR8 Ready transition — and avoids two owners of one `&mut` storage handle in a no-alloc, single-threaded design.

Concretely: the blockchain calls `StorageTrait::set_chain_configuration` at the durable commit, and `StorageTrait::load_control_data` at startup, passing the chain-config block **payload** — the content region plus its FR7 content signature — to the configuration module in both directions. The payload rather than the content alone, so the module derives the content boundary from the same envelope walk the Tier 1 check already performed, instead of a second content-only walker; the module's content reads then return the content region, which is what FR8 compares and FR17 keys on.

### 8.3 Persistence of the tentative state

The tentative configuration is **RAM-only**. It is not written to a dedicated durable slot, for two reasons.

It does not need one: the tentative chain-config block is already retained in durable block storage as an ordinary block (FR8), and the FR59 restart rebuild walks stored blocks anyway, so the tentative state is re-derived on restart without a separate record.

And it would not fit comfortably: a control-plane replica must fit one 4096-byte flash page, and the record already occupies roughly 2163 bytes (version, key-size field, private key, node id, init-params-size field, init params, `u32` `max_block_size` field, a reserved `MAX_BLOCK_SIZE` chain-config block area, CRC32). A second reserved block-sized area does not fit at all; even a payload-sized area (1894 / 1910 / 1862 B with Schnorr / `bls-min-sig` / `bls-min-pk`) would leave about 39 / 23 / 71 bytes of headroom while requiring a control-plane version bump and a migration of the safety-critical RP2040 flash format.

### 8.4 Startup

At startup the blockchain reads the control plane and, if a durable chain-configuration block is present, hands its payload to the configuration module, which accepts and loads it as **durable**. During an FR59 rebuild that finds no durable configuration, a chain-config block encountered in stored blocks is offered as **tentative** through the ordinary path.

---

## 9. Error branches

Three failure paths need defined behaviour. The common principle across all three: **the module never destroys a durable configuration, and never enters an apparently working state on an incomplete or unverified one.**

**Durable commit returns a storage error.** The Ready transition does not complete; the configuration stays tentative and the next FR3 pass retries. A partially completed commit is worse than a delayed Ready phase. If the flash fault is permanent the node retries and logs indefinitely — an operator-visible condition, not something the module should paper over.

Within this branch, an `AlreadySet` result is distinguished: storage reports a configuration while local state does not. If the stored content is **byte-identical** to ours, this is an idempotent success — a previous commit landed and the process was interrupted before the local lock was recorded. If it **differs**, it is a hard inconsistency and is handled like the third branch below.

**A stored durable configuration cannot be decoded by the current registry** — an unallocated key or a width mismatch, in practice a firmware downgrade or a chain using a newer key. The node does not enter Ready phase and returns a distinguishable initialization error. The stored data is **not** erased: the durable configuration is set-once and cannot be rewritten in any case, a firmware update can resolve the situation, and an erase could not be undone. This is the boot-time counterpart of the unknown-key rule of §3.4.

**A stored durable configuration fails its FR7 content-signature check** — typically because `node_zero_public_key` was initialized for a different chain. Same handling: refuse, report distinguishably, erase nothing. FR69's misconfiguration rule already states that recovery requires external operator action.

---

## 10. Consumers outside the blockchain

### 10.1 Change notification

The configuration module drives change notification itself, at the moment the change happens — not by a counter that a runtime polls, and not through the blockchain's outcome channel. Routing it through that channel would consume an emission slot, need a scheduler priority rule, and force the module to remember whether the notification had already been delivered; none of that is necessary.

The crate defines the seam and calls it on every state transition (tentative load, replacement on the mismatch path, durable promotion):

```rust
pub trait ConfigChangeSink {
    fn on_configuration_changed(&self, config: &ActiveConfig<'_>);
}
```

The sink is a **mandatory generic parameter** of the configuration module, so the no-op implementation used by tests, by the blockchain-only configuration, and by any consumer that does not care optimizes away entirely, and no runtime branch is paid per change.

The transport stays on the firmware side, where its dependencies already are: the node runtime implements the sink, builds the radio snapshot from the handle's accessors, and publishes it. Keeping `embassy-sync` out of the configuration crate is not cosmetic — it is what preserves the dependency gate of §2 for the blockchain.

### 10.2 Radio parameters

The radio subsystem consumes a `RadioConfiguration` snapshot rather than calling accessors. It runs on the other core, its real-time paths must stay non-blocking, and — decisively — it has no chain-info to bind: the only chain-derived quantities live on the blockchain core, and the quantity the radio *does* know locally (its neighbour count) is node-specific and would produce a different value on every node, which is precisely what chain configuration exists to prevent.

**Radio parameters are literal-only by rule.** The registry records the literal form for IDs 11–19, a structural constraint on future allocations in that category rather than an accident of the current set. Literal-only because the radio never calls an accessor: it reads a snapshot, so a program could only ever compute from other configuration parameters — no expressiveness gained — while making a pacing constant's value depend on an evaluation outcome, on a path where the variance is the whole cost. §4.5 rule 8 records it, and the crate asserts it at compile time.

**Distribution.** The node runtime publishes the snapshot through an `embassy_sync::watch::Watch`, whose latest-value, multi-consumer semantics fit the case: several radio tasks hold their own copies of the values, a superseded configuration must never be delivered after a newer one, and no queue may grow. A `Channel` would allow config messages to accumulate behind traffic and deliver a stale snapshot after a fresh one. `embassy-sync` 0.7 — already the pinned version — provides `Watch`, so no version change is required.

**Where the array width is checked.** Nothing asserts that the registry's five-byte `scoring_matrix` agrees with the radio's decoder, and nothing should: the node runtime builds the snapshot by handing the accessor's `[u8; SCORING_MATRIX_LEN]` to `ScoringMatrix::new_from_encoded`, whose parameter is `&[u8; SCORING_MATRIX_ENCODED_LEN]`, so the two array *types* must agree or the snapshot code does not compile. That is stronger than an assertion and it sits at the one site that has to exist anyway. It is also why this case needs no pin of the kind §6 checks 1 and 6 do: those relate a chain value to a per-build capacity by `≤`, which no type expresses, while this relation is equality between two array lengths. A redundant assertion at the wiring site would only restate what the signature already enforces.

**Update semantics.** New values apply to decisions taken **after** the update; deadlines already scheduled run to completion and are not recomputed. Pending echo-request and echo-gathering deadlines, wait-pool entries already queued with the previous relay-position delay, and the TX scheduler's next scheduled instant all stand. The alternative — recomputing pending deadlines — needs a defined answer at every site for a recomputed deadline that has already passed, and buys nothing at the frequency at which configuration actually changes.

That frequency is low by construction. Tentative→durable promotion is byte-identical by FR8 and therefore never changes a value; the runtime compares the newly built snapshot against the last published one and publishes only on difference. In practice a node publishes once, on the `default → tentative` transition, plus the rare FR8 mismatch path.

**Forward path.** Should a network-size-dependent pacing parameter ever be wanted, the transport already exists and only a recomputation trigger on the blockchain core would be added — recompute after each active-chain head change, compare, publish on difference. It is a defined extension, not a redesign. It is not built now: no current radio parameter has a meaningful chain-state input.

---

## 11. Tooling

Three tools, split by the same boundary as the crates: whatever operates on **bytecode** belongs to `moonblokz-vm`, and only what operates on **configuration content** belongs to `moonblokz-configuration`.

| Tool | Repository | Operates on |
|---|---|---|
| `vm-asm` — assembler | `moonblokz-vm` | Assembly source (§7.2.4) → bytecode |
| `vm-dis` — disassembler | `moonblokz-vm` | Bytecode → canonical source (§7.2.4) |
| `config-encoder` | `moonblokz-configuration` | Parameter overrides → signed configuration content |

Each is a `std` binary in a **separate tool package** within its repository, not a feature of the library. Separation at the package level rather than by feature flag is deliberate: Cargo unifies features per package, so a `std` tool target sharing a package with the `no_std` library could pull `std` into the library's own build and quietly break the dependency gate of §2.

**`vm-asm` — assembler.** Translates the textual form of §7.2.4 to bytecode and is the only place where structural mistakes in a program are diagnosed. Because the runtime carries no verifier (§7.3), an undefined opcode, a truncated immediate, or a jump out of range merely trap and fall back on-device — correct behaviour, but a poor diagnostic. Static checking belongs here, where it costs no device code size and can produce a message that names the offending instruction.

An out-of-range operand index is the exception and stays a runtime condition. `ARG` is bounded by the invocation's argument count (zero for a configuration parameter, so every `ARG` traps there) and `LOAD` / `STORE` by the local-slot count, and neither bound is the assembler's to know: the first is the host's knowledge and the second a deployment constant chosen by whoever hosts the VM (§12). The assembler validates immediate *width* only. The assembler also enforces the 255-byte program limit of §7.2.1, which is otherwise only discovered when the framing refuses the value.

**`vm-dis` — disassembler.** Renders bytecode back to readable form: for tests, for reviewing a proposed genesis configuration before it is signed, and for diagnosing a chain whose configuration is known only as bytes. It is the counterpart the assembler is tested against — a round-trip through both is the conformance test for the ISA, and it is meaningful because §7.2.4 pins the canonical text both ends target.

Both belong to `moonblokz-vm` because they encode the instruction set, and the instruction set is what that crate owns. A disassembler in the configuration repository would mean two places that must agree on opcode meanings.

**`config-encoder`.** Produces the configuration content handed to `initiateGenesis(...)`: it takes a description of parameter overrides — literal values, and assembly source for computed parameters, where a parameter may be referenced by name as `@name` (§7.2.4) — resolves each name to its registry identifier, frames the override set per §3, and appends the node #0 content-signature. It is built for one signature scheme (`schnorr` default, `bls-min-sig`, `bls-min-pk`), signs with it and takes its reference `BuildLimits::signature_scheme` from the build, so it founds a chain of each scheme (DEC-252; built in Story 6.17). A BLS build writes the ID 33 literal itself when the input omits it, so the chain it founds names the encoder's scheme; the Project Lead confirmed this added entry (DEC-252, O-041). Beyond the network's checks it refuses a host call the device would only ever decline — a `GETCONFIG` or `GETCHAININFO` naming an unallocated identifier or declaring the wrong argument count, an `@name` on a `GETCHAININFO` line, where a parameter name would silently become a chain-info identifier, and an `ARG`, which in a parameter program always traps. Otherwise it applies the framing checks of §3.4 and the acceptance checks of §6 — no more and no less, so that a configuration the tool accepts is one the network accepts, and one it rejects the network would reject too. **Founder warnings (DEC-179).** Beside those checks it prints warnings that change neither verdict. From the declared literals `vote_interest` (ID 7) and `vote_scale` (ID 6) — the code-baked default standing in for an absent one — it reports the network size above which the anti-capture interest stops a minority coalition's private branch, `N* = ⌈5 · vote_scale / vote_interest⌉` (50 at the defaults, DEC-343; BC-FR37, AR-020). It warns when `vote_interest / vote_scale < 5 %` (`N* > 100`), when `vote_scale > 5100` (no `vote_interest` up to 255 brings `N*` down to 100), and when `vote_interest = 0` (no anti-capture interest and no FR37 liveness credit, AR-022). Given an optional expected network size (`--network-size N`), it also warns when that size is below `N*`. A program-valued `vote_interest` or `vote_scale` is reported as not evaluated. The warnings go to standard error after the encoding (built in Story 7.2). Like the fee-range check of §4.5 rule 6, these are founder-facing diagnostics, not a guarantee. Structural mistakes *inside* a program are the assembler's to diagnose, above.

**Parameter names live in the encoder, not in the registry.** The runtime registry records identifiers, widths, value forms and defaults, but no names: a name table would be flash the firmware pays for a facility only this tool uses. The encoder holds the table and a test there pins it against the registry — every allocated identifier named exactly once, every name allocated — so the two cannot drift.

Its input is one `name = value` assignment per line, with `#` beginning a comment. A value is an integer (decimal or `0x`-prefixed), a byte list such as `[255, 243, 65, 82, 143]` for an array-typed parameter, or an assembly program in braces where a parameter may be referenced as `@name`. An argument count that contradicts the registry is caught here rather than left to fall back silently on-device.

For the bytecode entries it **calls `vm-asm` as a library**: `moonblokz-configuration` already depends on `moonblokz-vm`, so the `config-encoder` package depends on the `moonblokz-vm-asm` package directly, which exposes the assembler as a library beside its binary, rather than reimplementing an assembler or forcing the author to run a two-step pipeline by hand. The dependency direction matches the crate layering — configuration knows about bytecode, the VM knows nothing about configuration.

The specification fixes each tool's input and output formats and the checks it must apply; the implementations are separate work.

---

## 12. Constants and budgets

Named here, valued after measurement — this specification does not invent numbers it cannot ground:

| Constant | Meaning | Value |
|---|---|---|
| `MAX_PAYLOAD_SIZE` | Retained content buffer | 1894 / 1910 / 1862 B on the reference tier with Schnorr / `bls-min-sig` / `bls-min-pk` (`MAX_BLOCK_SIZE − HEADER_SIZE`, DEC-251) |
| `BuildLimits::utxo_unspent_bits` | Per-block available-UTXO bitfield width, **supplied by the caller** at construction (§6 check 1) | 256 on the reference build |
| `BuildLimits::snake_chain_length_max` | Active-chain capacity, **supplied by the caller** at construction; bounds the chain-configured `W` (§6 check 6) | 504 on the reference build |
| `BuildLimits::max_blocks` | Block-storage capacity, **supplied by the caller** at construction; bounds `W + 2·H` (§6 check 16) | 654 on the reference build (DEC-560) |
| `BuildLimits::block_size_max` | Block capacity, **supplied by the caller** at construction (the build's `MAX_BLOCK_SIZE`); bounds `block_size_limit` (§6 check 5) | 2015 on the reference build |
| `BuildLimits::node_count_max` | Node capacity, **supplied by the caller** at construction (the build's `MAX_NODES`); bounds `max_node_count` (§6 check 18) | 1000 on the reference build |
| `BuildLimits::signature_scheme` | The build's signature scheme, **supplied by the caller** from `moonblokz_crypto::SIGNATURE_SCHEME`; must equal `signature_scheme` (§6 check 19) | 0 on the reference (`schnorr`) build |
| `SIGNATURE_SIZE` | Content-signature width | from `moonblokz-crypto` (64 / 48 / 96 B) |
| Maximum program length | Bytecode value size, bounded by the framing | 255 B (`value_length: u8`) |
| VM operand stack depth | Fixed maximum | 16 |
| VM local slot count | Fixed array size | 8 |
| `GETCONFIG` nesting depth | Fixed maximum | 3 |
| `vm_fuel_limit` default | Code-baked default of ID 29 | 20_000 |
| `VM_FUEL_LIMIT_MAX` | Ceiling on the chain-declared `vm_fuel_limit` (§6 check 12) | 20_000 — equal to the default, making the budget downward-only |

The module's own RAM footprint is one `MAX_PAYLOAD_SIZE` buffer plus its state flag — unchanged from the retention the blockchain performs today — plus the VM's fixed stack and slot array, which are the only new allocations and are sized by the four values above.

The VM's operand stack and slot array are stack-resident rather than owned, so they cost a frame rather than a static footprint. Measured on `thumbv6m-none-eabi` at the firmware's release profile, one interpreter frame is `8 × (stack depth + slot count) + 112` bytes — 304 B at the values above. The nesting depth costs nothing itself, but it multiplies the frame count, because a nested evaluation re-enters the interpreter through the host: the worst case is four frames, 1216 B, plus the host's own frame at each level. This has to fit beside the FR45 block-creation peak within the blockchain task's stack, since parameter resolution runs at that peak.

`vm_fuel_limit` bounds evaluation *time*, not program size — a program with a backward jump has no size-derived bound — so it is set against how long a runaway evaluation may hold the core. A static estimate of 55–70 cycles per instruction puts 20_000 units near 9 ms at 133 MHz, against the 118 units the most expensive worked example of §7.2.4 spends. The timing half of that estimate has not been confirmed on hardware.

---

## 13. Future direction: smart contracts

**Nothing in this section is in scope.** No part of it is designed, specified, or built by this document, and no implementation obligation follows from it. It is recorded for one reason: `moonblokz-vm` is the intended substrate of a later smart-contract capability, and a handful of decisions taken now either keep that path open or quietly close it. When the capability is picked up, this is where the thinking starts — not from a blank page, and not from a general-purpose contract platform's assumptions, which do not survive contact with this environment.

### 13.1 The constraint envelope

Four numbers decide the shape of anything that could run here. Contract code must fit **one block** (`block_size_limit`, at most 2015 B on the reference LoRa build, less header and signature). The chain's whole throughput is on the order of **tens of bytes per second**. There is **no global time** — only block sequence. And persistent state is subject to `snake_chain` bounded retention, so it is either **small and replayed, or gone**.

The consequence is that a contract interaction is a **rare, high-value event** — "the work was accepted", "the shipment arrived", "the lease expired" — never a per-second micro-interaction. A design that assumes otherwise is designing for a different network.

One environmental property works in the opposite direction, and it is decisive: participants are **registered, identified nodes**, not anonymous keys. That is what dissolves the oracle problem, which is normally the hardest part of making contracts useful. A fact about the physical world enters the chain as a **signature by a known node** — the site supervisor, the inspector, the weighbridge, the gate controller. Essentially every viable contract family below runs on that one pattern.

### 13.2 Contract families that fit

Grounded in the use cases the project targets (industrial worksites, agriculture, logistics and ports, community backup payments, disaster response, off-grid communities, machine-to-machine coordination, research expeditions, humanitarian relief):

- **Conditional payment / escrow** — funds locked, released when M-of-N designated nodes attest completion, refunded past a deadline sequence. State is a few tens of bytes; the aggregated-signature primitive already exists for exactly this shape of evidence.
- **Custody handoff** — a shipment moves node to node, each transfer a signed step; payment releases only when the step sequence is complete and in order. State: one position index and the expected next party.
- **Service metering and tariffs (M2M)** — a pump, scale, charger, or gate registers an event; the contract prices it from a tariff function and settles. The tariff is precisely the kind of function the configuration VM already evaluates.
- **Access rights** — who may open which gate or start which machine, in which shift. A small ACL, granted and revoked by signed instruction, read by the device from the chain.
- **Shared-resource booking** — crane, irrigation quota, charging bay, weighing slot. Deterministic ordering by `(sequence, node_id)`, the tie-break discipline the chain already uses; no clock required.
- **Work attestation and payroll** — check-in/out attested by a supervisor node, accrual per worker, payout on a sequence interval. A few bytes per worker — the same shape the chain already replays for balances.
- **Bond and slashing** — a deposit forfeited on attested misconduct. Workable precisely because participants are identified.
- **Revenue splitting** — an incoming amount divided among parties in fixed shares. Nearly stateless, and therefore the cheapest family of all; it would still work even if contracts were restricted to pure functions.
- **Local issuance and rationing** — ration, fuel, or water credits issued by an authorized node and spent by holders. Per-holder balances, structurally identical to what the chain already carries.
- **Mutual risk pool** — small communal fund paying out on attested events; escrow inverted, with many contributors.

### 13.3 What does not fit

Anything needing **external data** (price feeds, weather, an internet API): there is no oracle and determinism forbids one. Anything keyed to **wall-clock time**: only sequence exists. Anything with **large or growing state** — AMMs, order books, metadata-bearing tokens, long-history logic — because bounded retention removes the history underneath it. Anything iterating a **large collection**: fuel and a few hundred bytes of memory do not permit it. And anything **interaction-frequent**: at a 60-second inter-block interval over LoRa, a contract call is an occasional event.

These are consequences of the hyper-local, infrastructure-independent positioning, not temporary gaps to be closed later.

### 13.4 State under `snake_chain`: the rent model

This is the hard problem, and MoonBlokz already contains its solution in miniature.

Persistent state on this chain is not a one-off cost but a **recurring** one: essential state must be replayed into fresh head blocks before it falls out of the window (FR49 for chain configuration, FR50 for balances, FR51 for unspent UTXOs). Contract state would inherit that obligation — permanently, for every node, at every node's expense. That does not scale on a 264 KB device.

**The precedent.** A UTXO already pays for its own persistence. FR51 reduces every carried-forward UTXO by the configured custodian fee and **discards any whose amount would fall below that fee**; the PRD calls this self-clearing — each preservation step strictly reduces the residue, so carry-forward-only value disappears instead of accumulating forever. A contract-rent rule is therefore not a new principle but the generalization of an existing one:

| | UTXO (FR51) | Contract (candidate) |
|---|---|---|
| What it pays for | Carrying across the window | Carrying across the window **and** continuous slot occupancy |
| Payment source | The carried value itself | A separately fundable rent balance |
| Termination condition | Amount falls below the fee | Rent balance is exhausted |
| How it terminates | **Omitted** from the carry-forward | **Omitted** from the replay |

**Death by omission** is the property that makes this cheap: no deletion transaction, no cleanup block, no consensus event. When state would be replayed, the creator checks whether it is still funded and simply does not carry it. Garbage collection costs zero chain traffic.

**Lazy accounting.** Rent must never be a per-block transaction — that alone would swamp the chain. Store only `(last_topup_sequence, balance_at_topup, rate)` and derive the rest:

```
remaining     = balance_at_topup − (current_sequence − last_topup_sequence) × rate_per_block
death_sequence = last_topup_sequence + balance_at_topup / rate_per_block
```

Deterministic on every node, and the termination point is known **in advance**, which is what lets a replaying creator decide without consulting anything beyond the contract record.

**Where the money goes — follow the existing idiom.** The custodian fee is credited to no one: FR36 (b) states that a zero-input carry-forward contributes zero fee "because its output value already reflects custodian-fee reduction". The fee is absorbed by the network, exactly as `registration_price` is, while the creator doing the replay work is compensated by the separately issued `replay_block_reward` (FR36 (c)). The chain's idiom is therefore **the state holder burns, the worker is minted**, and contract rent should follow it rather than introduce a second, contradictory flow.

**Charge basis.** FR51 charges per replay event — roughly once per window traversal. A contract is better charged **per block**, because a UTXO is only bytes inside a block, while a contract additionally occupies a slot in every node's contract table, continuously and independently of where the window happens to be. The two bases are convertible in expectation (`fee_per_replay ≈ rate_per_block × W`) but they price different resources, and the contract genuinely consumes the one the per-block basis prices.

**The asymmetry that forbids copying FR51 outright.** When a UTXO dies, only its own residual value is lost. When a contract dies it may take **someone else's money** with it — an escrow's locked deposit. Hence: the rent balance must be **separate** from value held in custody; a beneficiary designated at creation receives held value on termination; and a contract whose semantics depend on surviving to a deadline (a deadline-bearing escrow) should be required to pre-fund rent to that sequence, which is checkable at creation.

**Open questions this leaves.** Whether top-up is permissionless (recommended — it defuses the obvious griefing move, a counterparty letting an escrow lapse); a minimum creation deposit, to stop slot-squatting with a few blocks of rent; a hard `MAX_CONTRACTS` capacity, since rent bounds economic demand but not instantaneous count, plus a deterministic rule for a full table (rejection is safer than eviction, which is gameable); and the explicit rule that **there is no resurrection** — once state leaves the window, bounded retention makes it unrecoverable.

**A wider observation.** Contract state would be the first state class that pays for its own permanence in full. The open-gaps register notes that bounded UTXO retention has no saturation handling in the MVP; the same mechanism is a candidate answer there later. Not a reason to touch it now — a reason to know the pattern generalizes.

### 13.5 What this asks of the VM today

Most of what a contract system needs is **additive** and can be built later without disturbing anything specified here: linear memory, persistent state behind host functions, byte-valued results, call frames, execution context, cryptographic host functions, and an effect-list model in which the VM returns proposed effects for the blockchain to validate and apply rather than mutating anything itself.

A small number of decisions are **not** additive, because bytecode and its cost model are permanent once a chain exists: how fuel is priced per instruction, what the VM returns when execution does not complete, how the opcode space is partitioned, how the host interface is shaped, what the machine deliberately does not expose, and how the initial machine state is defined. Those are the only smart-contract-driven items worth settling while the VM is being specified at all, and they are settled — in §7.1 through §7.6, as part of the current scope. Each is a shape decision with no functional cost today: the cost table is uniform, two host functions are defined, the reserved opcode ranges are empty, and the two non-features are prohibitions rather than mechanisms. Nothing else from this section is anticipated in the design.

---

## Related Documents

- [MoonBlokz Blockchain Product Requirements Document](./moonblokz-blockchain-prd.md) — FR56 assigns parameter ownership to this module, FR7 / FR8 / FR17 define the commitment obligations it serves (FR49's replay copies the content byte-identically from storage, with no call into this module, DEC-512), and FR54 / FR69 fix the genesis and trust-anchor boundaries it must not cross.
- [MoonBlokz Blockchain Architecture Decision Document](./moonblokz-blockchain-architecture.md) — §2 places the two crates in the crate-split, §5 carries the const-generic catalog including the `SNAKE_CHAIN_LENGTH_MAX` capacity, and §11 records the `ChainConfigTrait` surface the blockchain sees.
- [MoonBlokz Blockchain Algorithm Model](./moonblokz-blockchain-algorythm.md) — §8 states the chain-config payload envelope and key-byte encoding in the blockchain's own terms and points here for the parameter registry.
- [MoonBlokz Radio Implementation Notes](./moonblokz-radio-implementation.md) — the `RadioConfiguration` fields that become registry identifiers 11–19, and the snapshot distribution defined in §10.2 here.
- [MoonBlokz System Constraints & Limits Reference](./moonblokz-system-constraints.md) — the RAM, flash and capacity budgets this module's footprint and the VM's fixed structures must fit inside.
- [MoonBlokz Glossary](./moonblokz-glossary.md) — disambiguates *chain configuration* and *active configuration*, and the active-chain window `W` versus its compile-time capacity.
