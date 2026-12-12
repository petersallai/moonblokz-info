# MoonBlokz Knowledge Base Index

## Purpose

This document serves as the table of contents for the `moonblokz-info` knowledge base. It helps readers quickly find the most relevant project-level documents and understand what each file covers before opening it.

## Find by Topic

If you already know your topic, use this table to jump straight to the relevant document(s); the full per-document descriptions live in the Contents section below. Documents marked *(authoritative)* win on any divergence.

| Topic | Where to look |
| --- | --- |
| Project vision, motivation, open-source rationale, use cases, MVP scope | [Overview](./moonblokz-overview.md) |
| System-wide architecture and how subsystems connect | [Technology & Architecture](./moonblokz-technology.md) |
| Functional and non-functional requirements (FR/NFR numbers) | Start here to find which requirement covers a topic (each FR has a short digest) and how to read just that one: [Blockchain FR/NFR Index](./moonblokz-blockchain-prd-fr-index.md), [Storage FR/NFR Index](./moonblokz-storage-prd-fr-index.md). Full requirement wording: [Blockchain PRD](./moonblokz-blockchain-prd.md) *(authoritative)*, [Storage PRD](./moonblokz-storage-prd.md) *(authoritative)* |
| Architecture decisions, crate boundaries, public APIs, data-structure layouts | [Blockchain Architecture](./moonblokz-blockchain-architecture.md) *(authoritative)*, [Storage Architecture](./moonblokz-storage-architecture.md) *(authoritative)*, [Blockchain ADR Index](./blockchain-adrs/ADR-INDEX.md) |
| Chain configuration — wire format, parameter registry, the mini virtual machine, commitment lifecycle | [Configuration Module Specification](./moonblokz-configuration-specification.md) *(authoritative)* |
| Blockchain runtime logic at a glance — lifecycle phases × events, block statuses and check tiers, invariants, derived projections, main flows, what is built | [Blockchain Operating Model](./moonblokz-blockchain-operating-model.md) (first stop; consolidation, the PRD wins) |
| Blockchain behavior — block-tree, branching, `snake_chain`, phases, queries | [Blockchain Operating Model](./moonblokz-blockchain-operating-model.md), [Blockchain Concept](./moonblokz-blockchain-concept.md), [Blockchain Algorithm](./moonblokz-blockchain-algorythm.md), [Blockchain Implementation](./moonblokz-blockchain-implementation.md) |
| Blockchain Algorithm Summary — compact, implementation-free statement of the consensus and ledger rules with math notation, for attack and weakness analysis | [Blockchain Algorithm Summary](./moonblokz-blockchain-algorithm-summary.md) (consolidation, the PRD wins) |
| Algorithmic risks — ranked consensus and ledger weaknesses, candidate treatments, sprint backlog source | [Algorithmic Risk Register](./moonblokz-algorithmic-risk-register.md) (assessment; the PRD wins) |
| Security guarantees — what the consensus guarantees, under which assumptions, and how each is verified | [Blockchain Security Model](./moonblokz-blockchain-security-model.md) (derived; the PRD wins) |
| Cryptography — signatures, aggregation, Schnorr/BLS backends | [Crypto Concept](./moonblokz-crypto-concept.md), [Crypto Algorithm](./moonblokz-crypto-algorythm.md), [Crypto Implementation](./moonblokz-crypto-implementation.md) |
| Radio mesh — connection matrix, echo mapping, relaying, packetization | [Radio Concept](./moonblokz-radio-concept.md), [Radio Algorithm](./moonblokz-radio-algorythm.md), [Radio Implementation](./moonblokz-radio-implementation.md) |
| Simulation, historical replay, desktop validation | [Simulator Concept](./moonblokz-simulator-concept.md), [Simulator Algorithm](./moonblokz-simulator-algorythm.md), [Simulator Implementation](./moonblokz-simulator-implementation.md) |
| Field testing — telemetry, Probe, HUB, OTA updates, CLI, analyzer | [Telemetry Concept](./moonblokz-telemetry-concept.md), [Telemetry Algorithm](./moonblokz-telemetry-algorythm.md), [Telemetry Implementation](./moonblokz-telemetry-implementation.md) |
| Storage and flash persistence — backends, block layout, integrity, wear | [Storage PRD](./moonblokz-storage-prd.md), [Storage Architecture](./moonblokz-storage-architecture.md), [Storage Concept](./moonblokz-storage-concept.md), [Storage Algorithm](./moonblokz-storage-algorythm.md), [Storage Implementation](./moonblokz-storage-implementation.md) |
| Memory and RAM budgets, embedded-minimal coding discipline, capacity caps, const-generics, flash and airtime limits | [System Constraints](./moonblokz-system-constraints.md) (first stop; see §0 for project-wide embedded implementation discipline), then [Blockchain Architecture](./moonblokz-blockchain-architecture.md) §7/§12 and [Radio Implementation](./moonblokz-radio-implementation.md) |
| Project Lead decisions — what was decided, when, where it is recorded, what is still open | [Decision Register](./moonblokz-decision-register.md) |
| Open gaps, unresolved verification items, known telemetry drift, post-MVP recovery questions | [Open Gaps Register](./moonblokz-open-gaps-register.md) |
| Term meanings, cross-subsystem disambiguation, shared notation and preferred terms | [Glossary](./moonblokz-glossary.md); symbols defined in the [PRD Notation section](./moonblokz-blockchain-prd.md#notation) |
| Public website | [Website Summary](./website.md) |
| AI-assisted review &amp; tooling process skills (not domain knowledge) | [Process Skills](#process-skills) → e.g. [Story Review HTML Companion](./skills/story-review-html-companion.md) |

## Document Authority Model

The subsystem documents fall into two deliberately different classes:

- **Requirements-driven (authoritative).** Blockchain and storage each have a Product Requirements Document and an Architecture Decision Document, authored ahead of their implementation-facing docs. These carry the *(authoritative)* marker above and win on any divergence; their concept, algorithm, and implementation docs describe how that intent is realized. The [Configuration Module Specification](./moonblokz-configuration-specification.md) belongs to the same class: it was ratified ahead of the `moonblokz-configuration` and `moonblokz-vm` crates and remains authoritative for everything it covers now that both exist.
- **Current-code-grounded.** Crypto, radio, simulator, and telemetry have no PRD or Architecture Decision Document. Their concept, algorithm, and implementation docs are grounded in the current code, which is the source of truth for those subsystems and wins on any divergence — except sections marked as ratified, which the code is being brought to (none at present; Story 6.17 built the last ones).

The asymmetry is intentional: the requirements-first workflow that produces the PRD and Architecture documents was introduced only partway through the project, so blockchain and storage were captured under it while the earlier subsystems were documented from their existing code and have not been retrofitted with requirements artifacts.

## Cross-Cutting References

These documents are organized by topic rather than by subsystem. They consolidate facts that are otherwise spread across multiple subsystem documents so that cross-cutting questions can be answered from one place. They are lookup references, not part of the linear reading order below.

### [MoonBlokz Blockchain Operating Model](./moonblokz-blockchain-operating-model.md)

A one-read consolidation of the blockchain module's runtime logic, built from the FRs it cites.

This document explains:

- the execution model (synchronous core; processing never observable between calls),
- the lifecycle phases and every transition between them, with trigger, effect and failure path,
- what each phase does with each event — block, transaction, local submit, support message, tick, query, creator determination,
- the block status machine: Stored / Connected / Active, the Tier 1–3 check sets, and every transition including deletion and eviction,
- a catalog of the 41 chain invariants with where each is checked,
- the derived projections, how each is updated and reverted on a chain switch, and where it lives,
- the main flows step by step: FR3 pass, forward extension, chain switch, tail advance and replay, block creation, deviation and approval, transaction lifecycle, restart,
- and, per row, whether it is built yet and which story owns it.

It is explicitly **not authoritative**: the [Blockchain PRD](./moonblokz-blockchain-prd.md) wins on any divergence. Use it as the first stop for any blockchain-logic question, then read the cited FRs.

### [MoonBlokz Blockchain Algorithm Summary](./moonblokz-blockchain-algorithm-summary.md)

A compact, implementation-free restatement of the blockchain consensus and ledger algorithm with math notation, written as self-contained input for adversarial analysis.

This document explains:

- the system model, primitives (hash, signature and aggregation equations) and the wire-level data model with signature scopes,
- the lifecycle, the Tier 1–3 validity rules and per-type transaction rules,
- the vote dynamics, creator selection, grace-period fallback and approval (subgroup, support, `supporter_vote_sum`),
- the fork-choice rule, `snake_chain` replay obligations, supply flows, genesis and the parameter defaults,
- and the open specification gaps and security-relevant facts, stated without evaluation.

It is explicitly **not authoritative**: the [Blockchain PRD](./moonblokz-blockchain-prd.md) wins on any divergence, and every rule carries its source tag. Use it as the single context file for security, attack-surface or weakness analysis of the algorithm; use the [Blockchain Algorithm Model](./moonblokz-blockchain-algorythm.md) for full detail.

### [MoonBlokz Blockchain Security Model](./moonblokz-blockchain-security-model.md)

The consensus guarantees in two layers: node-local guarantees that hold for every honest node (local finality, ledger validity, equivocation accountability) and cross-node properties that hold under stated conditions (convergence, creator share, liveness, approval safety).

This document explains the assumptions (cryptography, clocks, network, adversary, storage), each guarantee with the rules it rests on and its exceptions, the approval-capture probabilities, and how each guarantee is established — by construction, by the Quint formal model, by analysis or by the radio simulator. It is derived, not authoritative: the [Blockchain PRD](./moonblokz-blockchain-prd.md) wins on any divergence. Use it to state what MoonBlokz promises and to scope the formal model.

### [MoonBlokz Algorithmic Risk Register](./moonblokz-algorithmic-risk-register.md)

A living, ranked register of weaknesses in the blockchain consensus and ledger algorithm, evaluated against the [Blockchain Algorithm Summary](./moonblokz-blockchain-algorithm-summary.md), with candidate treatments for sprint planning.

This document explains:

- the threat-model boundary, the severity scale and the status lifecycle from *Open* to *Mitigated*,
- each risk with its severity, treatment options, linked open decision or owner story, and sources,
- the evidence behind the ratings (vote-concentration, switch-depth, subgroup-majority and approval-liveness models) and their assumptions,
- and the assessment of the summary's §16 security-relevant facts.

It is explicitly **not authoritative**: ratings and treatments are assessments, and a treatment binds only through a [Decision Register](./moonblokz-decision-register.md) entry. Use it to pick risk-reduction work for a sprint and to check whether a weakness is already known.

### [MoonBlokz Decision Register](./moonblokz-decision-register.md)

An index of the Project Lead's decisions on the blockchain stack: behavior, requirements, public API, configuration, and plan.

This document explains:

- each decision with its date, scope, where it is recorded (KB document, BMAD story, epics, deferred work), and its owner story,
- which decisions still hold and which were superseded or withdrawn, and by what,
- and which decisions are still open, with the recommendation on the table and where they will be decided.

It is not authoritative for the rules themselves — the owning document wins — and it does not repeat the architecture decision log (§14) or the ADRs. Use it to check whether a question has already been decided before raising it.

### [MoonBlokz System Constraints & Limits Reference](./moonblokz-system-constraints.md)

A consolidation and navigation layer for the numeric constraints, capacity caps, memory budgets, embedded implementation discipline, and physical limits that are spread across the knowledge base.

This document explains:

- the project-wide embedded-minimal coding discipline: add only code the current task requires; minimize both RAM data-structure size and compiled binary size; avoid unused fields/functions, unnecessary getters, convenience derives, and needless host/simulator divergence unless there is a current or explicitly planned consumer,
- the design-decision discipline (§0.1): check a proposed implementation choice against the ratified principles, keep specified incremental mechanisms, and prefer event-time information to new stored state,
- the blockchain capacity caps (const-generics such as `MAX_NODES`) and what they imply for deployment,
- the crypto constants and bounded-aggregation limits for Schnorr, `bls-min-sig` and `bls-min-pk`, and the per-scheme block sizes,
- the 264 KB RP2040 RAM/SRAM budget, per-structure costs, and the measured per-scheme profiles (fitted on the node's own build, the blockchain task on Core 0: `MAX_NODES` 1 000 / 258 / 211 since Story 12.2's stack diet; on the RP2040 `bls-min-pk` fits fewer nodes than `bls-min-sig`),
- the flash and storage geometry constants,
- the LoRa and airtime physical constraints and the radio memory profiles,
- and the currently known cross-document discrepancies and gaps, with their impact.

It is explicitly **not authoritative** for the values it lists — each value links to its authoritative source document, which wins on any divergence. Use this file as the first stop for hardware-sizing, capacity-planning, and memory-budgeting questions, then follow the links for the full rationale.

### [MoonBlokz Glossary (Cross-Subsystem & Ambiguous Terms)](./moonblokz-glossary.md)

A disambiguation index for terms that span subsystems or carry more than one meaning — for example `score` (radio relay metric vs. radio-side vote-target input; the blockchain-side per-node value is the separate, non-overloaded term **accumulated vote**) and `verification horizon` versus the active-chain window. It also lists the shared notation (the fixed symbols `W`, `H`, `S_head`, `S_tail`, `D`, `a`, linking the PRD's legend) and the preferred terms — the one word used for each concept and the retired forms `terminology-check.py` reports.

It is explicitly **not authoritative**: each entry links to the term's authoritative definition site, which wins on any divergence. Use this file when a term reads ambiguously across documents and you need to confirm which meaning and which source applies.

### [MoonBlokz Open Gaps Register](./moonblokz-open-gaps-register.md)

A cross-cutting register for unresolved gaps, verified documentation drift, and explicitly post-MVP design questions that affect MoonBlokz planning, implementation, deployment, or operations.

This document explains:

- radio and airtime deployment gaps such as the missing regional LoRa duty-cycle limit,
- flash gaps such as unquantified wear-lifetime,
- telemetry deployment-model and docs-vs-code drift across Probe, HUB, Collector, CLI, and Update Server,
- the accepted MVP no-saturation-handling stance for bounded UTXO retention,
- the post-MVP sequence wrap-around question (the MVP blockchain specification gaps were all closed by 2026-10-28),
- and the post-MVP open questions around dynamic custodian fees, long-disconnect recovery, and promoting processing to a concurrent-ingestion lifecycle phase.

It is explicitly **not authoritative**: each entry links to the source document where the underlying gap, drift, limitation, or open question is defined. Use this file before planning work that depends on unresolved deployment constraints, telemetry interoperability assumptions, UTXO saturation behavior, or long-disconnect recovery.

## Process Skills

The [`skills/`](./skills/) directory holds reusable, English process playbooks for AI-assisted MoonBlokz work — how to carry out a recurring task such as reviewing, documenting, or validating a change — rather than MoonBlokz domain facts. They are **not authoritative** and state no MoonBlokz knowledge; on any domain question the subsystem documents win. They are lookup recipes, not part of the linear reading order below.

### [Story Review HTML Companion](./skills/story-review-html-companion.md)

A recipe for building a single self-contained, navigable HTML page that makes the deep review of one implemented story tractable: per-file, per-method whole-method git-diffs, each preceded by a plain-language what/why explanation and carrying hover tooltips on the changed lines, plus orientation diagrams, an API-surface table, an AC-to-code-to-test traceability table, a code-review findings panel, a node footprint panel (binary size, RAM, and stack, each before / after / change), and a reviewer checklist — written as a local file next to the earlier pages, never uploaded.

Use this after a story's implementation is complete, when a reviewer wants a companion that explains the diff before reading the source line by line.

## Contents

### 1. [MoonBlokz Overview](./moonblokz-overview.md)

A strategic introduction to the MoonBlokz project based on Part I of the Medium series, with the project motivation and open-source rationale added from Part IX.

This document explains:

- why MoonBlokz exists,
- what problem it is trying to solve,
- which environments and use cases it targets,
- what its core goals and assumptions are,
- why the project is fully open source (MIT) and what motivates a multi-year effort,
- and what conceptual boundaries define the MVP.

Use this file when you want to understand the project from a product, vision, and requirements perspective before diving into implementation details.

### 2. [MoonBlokz Technology and Architecture](./moonblokz-technology.md)

A project-level technology and architecture summary that keeps the Part II foundations but is updated using the broader MoonBlokz knowledge base.

This document explains:

- why Rust and embedded-first design still shape the project,
- which architectural invariants connect blockchain, crypto, radio, storage, telemetry, and simulator work,
- how the major subsystems fit together as one bounded portable system,
- which implementation-grounded updates sharpen the original Part II framing,
- and which technology boundaries and open questions must remain explicit.

Use this file when you want a single architectural summary of how MoonBlokz is built before reading the subsystem-specific documents, or when you need the canonical statement of the project's foundational environmental assumptions and architectural invariants.

### 3. [MoonBlokz Blockchain Concept Model](./moonblokz-blockchain-concept.md)

A conceptual blockchain behavior document based on Parts III, IV, and V of the MoonBlokz series.

This document explains:

- how MoonBlokz distinguishes nodes from addresses,
- why unreliable radio communication turns the chain into a block-tree,
- why bounded storage leads to the `snake_chain` model,
- how the Collecting and Ready phases, joined by the validating Processing phase, shape blockchain behavior,
- why parseability, connectivity, and full validity may emerge in stages,
- why the blockchain module is now best understood as a semantic event state machine,
- which blockchain-facing states are primary versus derived operational views,
- how balances, UTXOs, configuration, registration, and no-global-time assumptions fit together,
- and what conceptual limitations follow from long disconnections and bounded retention.

Use this file when you want to understand the operating idea of MoonBlokz blockchain behavior before reading more formal algorithm or implementation notes.

### 4. [MoonBlokz Blockchain Product Requirements Document](./moonblokz-blockchain-prd.md) — Authoritative

The authoritative source for the `moonblokz-blockchain` module's functional requirements (FR1–FR72) and Non-Functional Requirements (NFR1–NFR26).

This document explains:

- the executive summary, success criteria, and product scope of the `moonblokz-blockchain` crate,
- the Notation section: the fixed symbols and the legend of the mechanism letters that every blockchain document uses,
- the user journeys driving radio intake, local interface interaction, branch divergence, creator role, and simulator-driven validation,
- the domain-specific requirements and main conceptual limitations under bounded retention and constrained connectivity,
- the full FR1–FR72 functional requirement catalog covering chain lifecycle, block and transaction intake, branching, mempool, queries, block creation, `snake_chain` and tail preservation, genesis and bootstrap, external input contracts, storage and retention policy, lifecycle and recovery, module boundary, simulation and observability, and initialization parameters,
- and the NFR1–NFR26 catalog covering performance, reliability, security and integrity, capacity and resource bounds, integration, and observability and testability.

Use this file as the canonical reference whenever any other knowledge-base document — concept, algorithm, implementation, or ADR — cites an FR by number. Other knowledge-base files reference this document instead of restating its content, so divergence from the PRD must be treated as evidence of a knowledge-base inconsistency.

For FR/NFR lookups, start with its companion navigation index, [MoonBlokz Blockchain PRD — FR/NFR Navigation Index](./moonblokz-blockchain-prd-fr-index.md): per-FR titles with a one-to-three-sentence digest of each requirement's normative core, grouped by section, the NFR1–NFR26 catalog by category, and a recipe for reading a single requirement without loading the whole PRD. The index is a non-authoritative navigation aid; this PRD remains authoritative.

### 5. [MoonBlokz Blockchain Architecture Decision Document](./moonblokz-blockchain-architecture.md) — Authoritative

The authoritative source for the architecture of the `moonblokz-blockchain` crate and its sibling sub-crates (`moonblokz-mempool`, `moonblokz-vote`, `moonblokz-node-runtime`, `moonblokz-configuration`).

This document explains:

- the crate-split architecture (4 new crates, 2 extended crates, 2 existing crates, 1 future crate) and how they relate,
- the single-outcome scheduling-pull API pattern with `CallResult<OutcomeEnum> + NextCall` shape,
- the 20-method public API surface of the `Blockchain<C, S, X, ...>` struct (3 init methods, 4 intake, 1 tick, 12 read-only),
- the three-type model (Owned + View + Builder) for `Block` / `Transaction` and friends,
- the 13 + 1 internal modules of `moonblokz-blockchain` (`lifecycle`, `blocks`, `chain_heads`, `snake_chain`, `branch_value`, `intake`, `staged_validation`, `reconciliation`, `node_info`, `available_utxo`, `creator`, `approval`, `queries`, + the `api` surface: `api/mod.rs` and its 14 child modules by FR area, Story 6.18),
- the const-generic catalog (`MAX_NODES`, `SNAKE_CHAIN_LENGTH_MAX`, `MAX_BLOCKS`, `MAX_BRANCH_COUNT`, etc. with default values),
- the sized data-structure catalog with bit-level layouts (`BlockEntry` 80 B padded, `ChainHeadEntry` 64 B padded, `NodeInfo` SoA, `ApprovalAccumulator` ~3.7 KB Schnorr) and the computed FR46 deadline registry (DEC-454),
- the 264 KB SRAM RAM budget, measured per scheme on the node's own build (Story 12.1): `MAX_NODES` 800 Schnorr, 240 `bls-min-sig`, 95 `bls-min-pk`, re-fitted from the probe-model 1 000 / 258 / 211 (DEC-297),
- the FR1–FR69 coverage matrix showing 63 hard-covered FRs, 5 delegated to the `moonblokz-configuration` crate, and 1 MVP-skip (FR52),
- the `ChainConfigTrait` surface exposed by the `moonblokz-configuration` crate,
- the BLS deployment-tuning levers and the measured RP2040 profiles per scheme, with the per-scheme blockchain stack (Core 1 until Story 12.1, Core 0's main stack since; DEC-137, DEC-254, DEC-289),
- the consolidated 22-row decisions log, the risks list, and the implementation roadmap.

Use this file as the canonical reference whenever any other knowledge-base document — concept, algorithm, or implementation — describes a blockchain data structure, module boundary, public API method, RAM/stack budget, const-generic value, crate dependency edge, or initialization parameter. Divergence from the Architecture Decision Document must be treated as evidence of a knowledge-base inconsistency.

### 6. [MoonBlokz Blockchain Algorithm Model](./moonblokz-blockchain-algorythm.md)

A more formal, algorithm-oriented document based on Parts III, IV, and V of the MoonBlokz series.

This document explains:

- how the block-tree is reconstructed,
- how missing parents are detected and recovered,
- how startup collecting and the processing transition lead into Ready operation,
- how creator selection now consumes radio-derived scoring input at the blockchain boundary,
- how grace periods and approval fallback work,
- how `snake_chain` preserves balances, configuration, and live UTXOs,
- how side-branch eviction, block status progression, active-chain switching, and active-chain-centered local queries affect the algorithm,
- what the main block, transaction, balance, and payload structures are,
- how uniqueness, serialization, and fragmentation boundaries affect algorithmic behavior,
- and what efficiency and failure conditions shape the algorithm.

Use this file when you want the full algorithmic flow described in Parts III, IV, and V, including the detailed main blockchain data structures, without dropping to low-level implementation detail.

### 7. [MoonBlokz Blockchain Implementation Notes](./moonblokz-blockchain-implementation.md)

An implementation-support document derived from Parts III, IV, and V of the MoonBlokz series.

This document explains:

- what state an implementation will need to track,
- how the blockchain boundary separates semantic-event handling from transport, storage mechanics, crypto backends, and radio-derived scoring,
- how bounded storage changes blockchain engineering responsibilities,
- how restart, persistence, and reconciliation should be anchored in a compact authoritative base,
- how canonical binary representation, serialization, and radio packetization affect design,
- how Processing-phase restart policy, tail-drop cost, mempool behavior, and chain-switch recomputation affect engineering design,
- which values should remain configurable,
- and which article-era gaps are now settled, with pointers to the requirement, architecture, or configuration source that settles each.

Use this file when you want implementation guidance that complements the conceptual and algorithm documents without guessing beyond the source material.

### 8. [MoonBlokz Blockchain ADR Index](./blockchain-adrs/ADR-INDEX.md)

A compact index of the accepted architecture decision records for the current `moonblokz-blockchain` design direction.

This document explains:

- which blockchain architecture decisions are currently accepted,
- how those decisions group into module identity, boundary, state model, mempool behavior, and rare-runtime handling,
- in what order the accepted ADRs should be read,
- and which deeper design artifacts still follow from them.

Use this file when you want the shortest path into the current accepted blockchain design decisions before reading the full implementation notes or individual ADR files.

### 9. [MoonBlokz Configuration Module Specification](./moonblokz-configuration-specification.md) — Authoritative

The authoritative source for the `moonblokz-configuration` crate and its companion `moonblokz-vm` crate — the subsystem that resolves every parameter which must hold the same value on every node of a chain.

This document explains:

- the chain-config payload envelope, the key-byte encoding, and the value forms that make the decoder total,
- the shared parameter registry — one flat, permanent key space across blockchain, radio and VM parameters — with its defaults and value forms (parameters take no arguments; chain-derived inputs come through chain-info),
- **§4.5, the rules to check when allocating a new parameter**: why the identifier, width and default are permanent, how the *bound* decides the value form (universal limit, per-build limit, or a chain-declared ceiling with a clamp), and why a relation between two parameters is resolved by the consumer rather than by the configuration module,
- **§4.6, the chain-info space** (ratified 2026-08-19; implemented by Story 5.12, gate replaced 2026-10-09 — identifier 1 is the registered-node count; Story 7.6 allocates identifier 2, the circulating currency): a second host capability that lets a program read quantities derived from the active chain, why it is a separate identifier space from the parameter registry — separate, but equally permanent — and the five rules that keep it deterministic: a value must be a function of the active chain alone (the FR34 projections are where allocation starts, the mempool excluded), raw block content no further than the chain-configured `W`, an FR23 inverse for any new projection, the source bound at the handle inside the FR35 application step, and where a value is served (Ready; the scheduler at the head),
- the three-tier resolution model (chain-config override, code-baked default, code-baked fallback literal) and the optional active-configuration handle that carries the tentative-versus-durable commitment state,
- content acceptance and the structural bound checks on declared literals, including the chain's signature scheme against the build's (ID 33, check 19; acceptance runs no program — a partial check in front of the total runtime fallback would buy no coverage),
- the virtual machine: machine model, full instruction set with opcode map and textual form, fuel accounting, trap model, host seam, and the capabilities deliberately left absent,
- the commitment lifecycle, who calls storage, what is persisted, and the defined error branches,
- how parameters reach consumers outside the blockchain — the change-notification seam and the radio snapshot,
- the host-side tooling, and the constant and budget catalogue including the measured interpreter frame cost,
- and, explicitly out of scope, the direction a later smart-contract capability would take, including the rent model that would bound its state.

Use this file whenever a question concerns a chain-configurable parameter's identity, encoding, default or resolution, the bytecode format or the VM's behaviour, or the configuration commitment surface the blockchain consumes. **Adding or changing a chain-config parameter starts at §4.5**, which is the checklist those additions are examined against. Divergence from it in any other document is a knowledge-base inconsistency.

### 10. [MoonBlokz Crypto Concept Model](./moonblokz-crypto-concept.md)

A conceptual cryptography document grounded in the current `moonblokz-crypto-lib` codebase and aligned with the earlier Part VI direction.

This document explains:

- why MoonBlokz cryptography is driven by radio, storage, and microcontroller constraints,
- why the current library distinguishes direct signatures, aggregation-ready signatures, and aggregated evidence,
- why compile-time backend replaceability is a core design principle,
- why Schnorr remains the practical default while BLS remains an important alternative,
- how deterministic signing behavior and bounded aggregation fit MoonBlokz’s embedded context,
- and what strategic limitations remain, including the absence of a post-quantum path in the current library.

Use this file when you want to understand the purpose, trade-offs, and current conceptual direction of MoonBlokz cryptography before reading the formal or implementation-facing companion documents.

### 11. [MoonBlokz Crypto Algorithm Model](./moonblokz-crypto-algorythm.md)

A formal, algorithm-oriented cryptography document based on the current `moonblokz-crypto-lib` implementation.

This document explains:

- what public traits, constants, and error types define the current crypto subsystem,
- how the compile-time scheme feature (`schnorr`, `bls-min-sig`, `bls-min-pk`) selects the backend,
- what the formal roles of `Crypto`, `PublicKey`, `Signature`, `MultiSignature`, and `AggregatedSignature` are,
- how deterministic Schnorr signing, deterministically weighted aggregation, and aggregate verification work in the current code,
- the ratified Story 6.16 target: BIP-340 Schnorr through `k256`, the DEC-194 aggregate encoding, the proof-of-possession methods, and the two IETF BLS suites (`bls-min-sig`, `bls-min-pk`),
- and what explicit bounds such as `MAX_AGGREGATED_SIGNATURES = 50` mean for the formal model.

Use this file when you want the exact current crypto API and behavior without dropping into maintenance or evolution guidance.

### 12. [MoonBlokz Crypto Implementation Notes](./moonblokz-crypto-implementation.md)

An implementation-support cryptography document derived from the current `moonblokz-crypto-lib` codebase.

This document explains:

- what implementation responsibilities follow from the current crypto design,
- why compile-time backend selection and stable re-exports are important,
- how the chosen library structure avoids excessive generics, trait-object complexity, and unnecessary heap dependence,
- how backend choice affects maintenance, compatibility, low-level safety, and dependency risk, and what the built backends cost (measured on the RP2040, DEC-249, beside DEC-180's superseded earlier measurements; Story 6.17's cheaper BLS aggregation: 5.85 s (`bls-min-sig`) and 20.0 s (`bls-min-pk`) for 40 on the RP2040),
- why bounded aggregation, buffer-based serialization, and multi-feature testing must be preserved,
- and which kinds of crypto evolution remain feasible versus compatibility-sensitive.

Use this file when you want engineering guidance that complements the conceptual and algorithm crypto documents while staying grounded in the actual codebase.

### 13. [MoonBlokz Radio Concept Model](./moonblokz-radio-concept.md)

A conceptual radio document grounded in the current `moonblokz-radio-lib` codebase.

This document explains:

- why MoonBlokz treats radio as a blockchain-state synchronization layer rather than a guaranteed-delivery transport,
- how local-only topology awareness, echo mapping, the connection matrix, and adaptive relaying fit together,
- why bounded queues, static memory, and deterministic degradation are core design principles,
- how the runtime pipeline supports the higher-level mesh behavior,
- and where the current implementation is narrower or more specific than earlier article-era summaries.

Use this file when you want to understand the role, design philosophy, and current conceptual boundaries of the MoonBlokz radio subsystem before reading the more formal or implementation-facing radio notes.

### 14. [MoonBlokz Radio Algorithm Model](./moonblokz-radio-algorythm.md)

A formal, algorithm-oriented radio document grounded in the current `moonblokz-radio-lib` implementation.

This document explains:

- the actual implemented message and packet model,
- the queue-backed runtime pipeline,
- the echo-mapping and connection-matrix update behavior,
- the current TX scheduling, RX handling, relay scoring, and reactive recovery rules,
- the precise wait-pool and timed-task behavior visible in code,
- and the exact boundaries of what the current codebase still does not define.

Use this file when you want the main formal description of currently implemented MoonBlokz radio behavior.

### 15. [MoonBlokz Radio Implementation Notes](./moonblokz-radio-implementation.md)

An implementation-support radio document grounded in the current `moonblokz-radio-lib` codebase.

This document explains:

- what engineering responsibilities follow from the current crate structure and public API,
- how feature flags, memory profiles, queues, and backends shape implementation behavior,
- which board-specific and backend-specific constraints are explicit today,
- why Embassy-based async execution, static allocation, and bounded queues are central to the design,
- how the current implementation differs from or sharpens earlier article-era summaries,
- and which details still remain open for later code evolution.

Use this file when you want practical engineering guidance for implementing or extending the documented MoonBlokz radio behavior without inventing details beyond the current sources.

### 16. [MoonBlokz Simulator Concept Model](./moonblokz-simulator-concept.md)

A conceptual simulator document grounded in the current `moonblokz-radio-simulator` codebase.

This document explains:

- how the application now combines simulation, live tracking, and historical replay on one desktop surface,
- why reuse of the real `moonblokz-radio-lib` remains central,
- what realities the current simulator tries to preserve,
- what deliberate simplifications still define its scope,
- and how scene files, measurements, visualization, and connection-matrix inspection fit together conceptually.

Use this file when you want to understand what the simulator currently is and what role it plays in MoonBlokz before reading the more formal or implementation-facing companion documents.

### 17. [MoonBlokz Simulator Algorithm Model](./moonblokz-simulator-algorythm.md)

A formal, algorithm-oriented simulator document grounded in the current `moonblokz-radio-simulator` implementation.

This document explains:

- the actual mode-dispatch and runtime structure,
- the validated scene-file model,
- the simulation-side node/network event flow,
- the current path-loss, airtime, CAD, SINR, collision, and obstacle rules,
- the analyzer-side log replay and real-time tracking behavior,
- the simulator-side control invocation boundary,
- and the exact bounded histories and queues visible in code.

Use this file when you want the main formal description of the current simulator and analyzer behavior without dropping all the way to code-level maintenance detail.

### 18. [MoonBlokz Simulator Implementation Notes](./moonblokz-simulator-implementation.md)

An implementation-support simulator document grounded in the current `moonblokz-radio-simulator` crate.

This document explains:

- the current crate structure and module responsibilities,
- how embedded radio-library code is reused through Embassy and `'static` queue strategies,
- how simulation, analyzer, UI, and control modules are separated,
- what bounded queues, bounded histories, and time-driver invariants shape implementation behavior,
- how `egui/eframe`, `egui_extras`, and Telemetry Hub integration fit into the application,
- and which implementation limitations should remain explicit.

Use this file when you want practical engineering guidance that complements the conceptual and algorithm simulator documents.

### 19. [MoonBlokz Telemetry Concept Model](./moonblokz-telemetry-concept.md)

A conceptual telemetry document grounded in Part VII/5 and reconciled with the current telemetry repositories.

This document explains:

- why MoonBlokz field testing needs an out-of-band telemetry architecture,
- how the Test Station, Probe, Telemetry HUB, Update Server, Log Collector, CLI, and Analyzer fit together,
- why logging, command execution, and OTA updates are treated as one operational concern,
- what architectural boundaries keep telemetry from distorting LoRa measurements,
- how analyzer/live-tracking workflows fit into the telemetry architecture,
- and how the telemetry story relates to the simulator and field-analysis workflows.

Use this file when you want to understand why the MoonBlokz telemetry system exists and how its main parts fit together before reading the more formal or implementation-facing telemetry notes.

### 20. [MoonBlokz Telemetry Algorithm Model](./moonblokz-telemetry-algorythm.md)

A formal, algorithm-oriented telemetry document grounded primarily in the reviewed telemetry repositories and aligned with Part VII/5 where still relevant.

This document explains:

- the end-to-end flow of logs, commands, polling intervals, and ordered downloads,
- the Telemetry HUB’s persistence and serving rules,
- how CLI commands are addressed and routed,
- how Probe and Node OTA flows differ formally,
- and how analyzer-side live tracking, playback, and connection-matrix reconstruction depend on the telemetry pipeline.

Use this file when you want the main formal description of the telemetry architecture described in the field-testing article.

### 21. [MoonBlokz Telemetry Implementation Notes](./moonblokz-telemetry-implementation.md)

An implementation-support telemetry document grounded in the current telemetry repositories and used to capture deployment, configuration, repository structure, and engineering cautions.

This document explains:

- what engineering responsibilities are assigned to the Probe, HUB, Update Server, Collector, CLI, and analyzer-integration layers,
- why the node–Probe USB boundary is operationally important,
- what safety and failure-mode concerns matter for OTA updates,
- how TM-tagged logs shape compatibility between deployed systems and analysis tools,
- where current deployment and documentation drift must remain explicit,
- and which implementation boundaries should remain explicit as the telemetry stack evolves.

Use this file when you want implementation guidance that complements the conceptual and algorithm telemetry documents without scattering those details across the simulator files.

### 22. [MoonBlokz Storage Product Requirements Document](./moonblokz-storage-prd.md) — Authoritative

The authoritative source for the `moonblokz-storage` library's functional requirements (FR1–FR54) and Non-Functional Requirements (NFR1–NFR20).

This document explains:

- the executive summary, success criteria, and product scope of the `moonblokz-storage` crate and its companion `moonblokz-chain-types` crate,
- the user journeys covering chain-runtime success path, edge-case recovery, chain-developer integration, node-operator troubleshooting, and backend-implementer baseline,
- the domain-specific requirements including embedded constraints, control-plane schema, layout rules, and simplicity-first policy,
- the full FR1–FR54 functional requirement catalog covering storage lifecycle, control-plane management, indexed persistence and retrieval, integrity and error semantics, chain integration, backend abstraction, blockchain-types boundary, developer distribution, and documentation,
- and the NFR1–NFR20 catalog covering performance, security, reliability, integration, and implementation simplicity.

Use this file as the canonical reference whenever any other storage knowledge-base document — concept, algorithm, implementation, or architecture — cites an FR or NFR by number. Other knowledge-base files reference this document instead of restating its content, so divergence from the PRD must be treated as evidence of a knowledge-base inconsistency.

For FR/NFR lookups, start with its companion navigation index, [MoonBlokz Storage PRD — FR/NFR Navigation Index](./moonblokz-storage-prd-fr-index.md): per-FR and per-NFR titles grouped by section, and a recipe for reading a single requirement without loading the whole PRD. The index is a non-authoritative navigation aid; this PRD remains authoritative.

### 23. [MoonBlokz Storage Architecture Decision Document](./moonblokz-storage-architecture.md) — Authoritative

The authoritative source for the architecture of the `moonblokz-storage` library and its companion `moonblokz-chain-types` crate.

This document explains:

- the project context analysis covering requirements overview, technical constraints, and cross-cutting concerns,
- the dual-library Cargo starter selection with compile-time feature-selected backends,
- the core architectural decisions covering crate split, backend exclusivity, synchronous `no_std` API, and backend-local integrity behavior,
- the implementation patterns and consistency rules across naming, structure, format, communication, and process,
- the complete two-repo project structure and the FR-to-structure mapping,
- the architecture validation results, gap analysis, and implementation handoff guidance,
- and the data structure contract appendix covering canonical block layout, RP2040 placement contract, serialization and hashing contracts, and backend conformance data requirements.

Use this file as the canonical reference whenever any other storage knowledge-base document — concept, algorithm, or implementation — describes a crate boundary, backend isolation rule, feature gating model, public API surface, naming convention, or block/storage data-structure contract. Divergence from the Architecture Decision Document must be treated as evidence of a knowledge-base inconsistency.

The document was originally authored on 2026-02-25 and was reconciled on 2026-06-18 with the current `moonblokz-storage` and `moonblokz-chain-types` codebases. The reconciliation updated the FR-count framing to FR1–FR54, the RP2040 slot geometry to the shipped per-slot hash layout, and the Project Structure section to the actual repository file set.

### 24. [MoonBlokz Storage Concept Model](./moonblokz-storage-concept.md)

A conceptual storage document grounded in the current `moonblokz-storage` and `moonblokz-chain-types` codebases.

This document explains:

- why the storage crate is modeled as a narrow embedded contract rather than a full blockchain database,
- how the current crate separates control-plane persistence from indexed block persistence,
- why backend portability is implemented through compile-time feature selection,
- how the canonical block and hash contracts from `moonblokz-chain-types` constrain storage behavior,
- how the current memory and RP2040 backends differ conceptually,
- and where the current implementation narrows or sharpens the earlier Part VIII article framing.

Use this file when you want to understand the role, current design philosophy, and conceptual trade-offs of MoonBlokz storage before reading the more formal or implementation-facing storage notes.

### 25. [MoonBlokz Storage Algorithm Model](./moonblokz-storage-algorythm.md)

A formal, algorithm-oriented storage document grounded in the current `moonblokz-storage` implementation and the canonical `moonblokz-chain-types` block and hash contracts.

This document explains:

- the current public storage API contract,
- the control-plane record and replica-repair model,
- the upstream block-size and hash constraints storage depends on,
- the memory-backend slot rules,
- the RP2040 page and slot mapping rules,
- the current integrity and error semantics,
- and the backend conformance expectations visible in tests.

Use this file when you want the main formal description of the currently implemented MoonBlokz storage behavior.

### 26. [MoonBlokz Storage Implementation Notes](./moonblokz-storage-implementation.md)

An implementation-support storage document grounded in the current `moonblokz-storage` repository and its dependency on `moonblokz-chain-types`.

This document explains:

- the current crate structure and feature model,
- what engineering consequences follow from the memory and RP2040 backend split,
- how the canonical block layout and hash contract shape storage geometry and parsing behavior,
- how the RP2040 backend encodes flash geometry and host-side testing,
- what compatibility and binary-size considerations are explicit today,
- and which implementation boundaries remain open.

Use this file when you want implementation guidance that complements the conceptual and algorithm storage documents while staying grounded in the current codebase.

### 27. [MoonBlokz Website Summary](./website.md)

A concise summary of the current public MoonBlokz website.

This document explains:

- where the public website is available,
- what major homepage sections it currently contains,
- that the site exposes dedicated public use-case pages while the detailed use-case list is maintained in the overview document,
- what kind of public-facing material the website currently links to,
- and how the current public site is packaged for static deployment.

Use this file when you need a quick orientation to the current public web presence and its deployment form without reading the full website source.


## Suggested Reading Order

1. Start with [MoonBlokz Overview](./moonblokz-overview.md) to understand the mission, use cases, and high-level constraints.
2. Continue with [MoonBlokz Technology and Architecture](./moonblokz-technology.md) to understand the implementation strategy and architectural foundation.
3. Then read [MoonBlokz Blockchain Concept Model](./moonblokz-blockchain-concept.md) to understand the operating idea of MoonBlokz blockchain behavior.
4. Then read [MoonBlokz Blockchain Product Requirements Document](./moonblokz-blockchain-prd.md) for the authoritative FR1–FR72 functional requirements and NFR1–NFR26 Non-Functional Requirements; this is the canonical anchor every other blockchain document references by FR number.
5. Then read [MoonBlokz Blockchain Architecture Decision Document](./moonblokz-blockchain-architecture.md) for the authoritative crate-split, public API, internal modules, data-structure layouts, RAM budget, and decisions log; this is the canonical anchor every other blockchain document references for blockchain implementation shape.
6. Continue with [MoonBlokz Blockchain Algorithm Model](./moonblokz-blockchain-algorythm.md) for the full Parts III, IV, and V algorithmic flow and the detailed main data structures.
7. Then read [MoonBlokz Blockchain Implementation Notes](./moonblokz-blockchain-implementation.md) for implementation-facing constraints, configuration boundaries, and cautions.
8. Then read [MoonBlokz Blockchain ADR Index](./blockchain-adrs/ADR-INDEX.md) for the currently accepted architecture decisions and their recommended reading order before moving into adjacent subsystem documents.
9. Then read [MoonBlokz Configuration Module Specification](./moonblokz-configuration-specification.md) for the authoritative chain-config wire format, the shared parameter registry, the mini virtual machine, and the configuration commitment surface the blockchain consumes.
10. Continue with [MoonBlokz Crypto Concept Model](./moonblokz-crypto-concept.md) to understand the role, trade-offs, and constraints of MoonBlokz cryptography.
11. Then read [MoonBlokz Crypto Algorithm Model](./moonblokz-crypto-algorythm.md) for the formal crypto structure, signature roles, deterministic signing and aggregation behavior, and explicit size and count limits.
12. Continue with [MoonBlokz Crypto Implementation Notes](./moonblokz-crypto-implementation.md) for implementation-facing cryptography guidance, dependency cautions, and testing implications.
13. Then read [MoonBlokz Radio Concept Model](./moonblokz-radio-concept.md) to understand why MoonBlokz radio behaves as a synchronization-first, bounded embedded subsystem.
14. Continue with [MoonBlokz Radio Algorithm Model](./moonblokz-radio-algorythm.md) for the current code-grounded runtime flow of messages, packets, scheduling, relaying, and recovery.
15. Continue with [MoonBlokz Radio Implementation Notes](./moonblokz-radio-implementation.md) for the actual API, feature model, backend behavior, and implementation-facing cautions.
16. Then read [MoonBlokz Simulator Concept Model](./moonblokz-simulator-concept.md) to understand how MoonBlokz currently validates, observes, replays, and controls radio-network behavior through the desktop simulator application.
17. Continue with [MoonBlokz Simulator Algorithm Model](./moonblokz-simulator-algorythm.md) for the formal simulation, analyzer, timing, and control behavior.
18. Continue with [MoonBlokz Simulator Implementation Notes](./moonblokz-simulator-implementation.md) for the current crate structure, queue/lifetime strategy, UI modules, analyzer pipeline, and implementation cautions.
19. Then read [MoonBlokz Telemetry Concept Model](./moonblokz-telemetry-concept.md) to understand why field testing needs a separate telemetry architecture and how the operational components fit together.
20. Continue with [MoonBlokz Telemetry Algorithm Model](./moonblokz-telemetry-algorythm.md) for the formal flow of logs, commands, polling control, OTA, and analyzer interaction.
21. Continue with [MoonBlokz Telemetry Implementation Notes](./moonblokz-telemetry-implementation.md) for repository-level responsibilities, update-path cautions, and telemetry-specific engineering constraints.
22. Then read [MoonBlokz Storage Product Requirements Document](./moonblokz-storage-prd.md) for the authoritative FR1–FR54 functional requirements and NFR1–NFR20 Non-Functional Requirements that anchor the storage subsystem.
23. Then read [MoonBlokz Storage Architecture Decision Document](./moonblokz-storage-architecture.md) for the authoritative crate-split, backend feature model, naming and structure patterns, and data structure contracts that realize those requirements.
24. Then read [MoonBlokz Storage Concept Model](./moonblokz-storage-concept.md) to understand why bounded blockchain persistence on flash is possible at all and how MoonBlokz separates recoverable block data from recovery-critical control data.
25. Continue with [MoonBlokz Storage Algorithm Model](./moonblokz-storage-algorythm.md) for the formal storage-unit layout, integrity-check rules, redundancy behavior, crash recovery, and wear-lifetime model.
26. Continue with [MoonBlokz Storage Implementation Notes](./moonblokz-storage-implementation.md) for RP2040/XIP/Embassy engineering consequences, capacity-planning cautions, and explicitly open storage design questions.
27. Then read [MoonBlokz Website Summary](./website.md) when you need a compact summary of the public website, its location, current public-facing structure, and deployment form.

> **Cross-cutting reference (not part of the linear flow):** Consult [MoonBlokz System Constraints & Limits Reference](./moonblokz-system-constraints.md) whenever you need a numeric cap, memory budget, flash or airtime limit, or a known cross-document constraint discrepancy. It restates each value with a one-line implication and links to the authoritative source.

> **Cross-cutting reference (not part of the linear flow):** Consult [MoonBlokz Blockchain Algorithm Summary](./moonblokz-blockchain-algorithm-summary.md) when you need the whole blockchain algorithm in one compact file, for example as context for a security or weakness analysis.

> **Cross-cutting reference (not part of the linear flow):** Consult [MoonBlokz Open Gaps Register](./moonblokz-open-gaps-register.md) when planning around unresolved deployment constraints, telemetry docs-vs-code drift, UTXO saturation behavior, or post-MVP recovery questions.

> **Cross-cutting reference (not part of the linear flow):** Consult [MoonBlokz Blockchain Security Model](./moonblokz-blockchain-security-model.md) when stating what the consensus guarantees, or before scoping a formal-model or simulator check.

> **Cross-cutting reference (not part of the linear flow):** Consult [MoonBlokz Algorithmic Risk Register](./moonblokz-algorithmic-risk-register.md) when planning security or robustness work on the blockchain algorithm, or before changing a rule or default that a listed risk depends on.

> **Cross-cutting reference (not part of the linear flow):** Consult the [MoonBlokz Glossary](./moonblokz-glossary.md) when a term such as `score` or `verification horizon` reads ambiguously across documents; it disambiguates the senses and links to each authoritative definition site.

> **Process skill (not part of the linear flow):** Consult [Process Skills](#process-skills) when you need a reusable recipe for AI-assisted MoonBlokz work — for example the [Story Review HTML Companion](./skills/story-review-html-companion.md) for building a reviewer-facing HTML page from a completed story's diff.
