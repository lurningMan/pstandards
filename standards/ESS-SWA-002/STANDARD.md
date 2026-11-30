# ESS-SWA-002 — Data and Interface Design Patterns

| Metadata | Value |
| --- | --- |
| Identifier | ESS-SWA-002 |
| Version | 0.2.0 |
| Status | Draft for Review — not approved |
| Classification | Engineering standard |

## 1. Purpose and scope

Provides selectable patterns for data definition, physical storage, behavioral authority, access contracts, communication and execution semantics.

This standard is technology-independent. Applicability and deviations should be evaluated in the context of the engineering project.

## 2. Normative language

**SHALL** denotes a mandatory conformance requirement. **SHOULD** denotes a recommendation whose deviation warrants engineering rationale. **MAY** denotes a permitted option. Only explicitly identified requirement statements in Section 3 are normative; other sections provide definitions, interpretation, and informative guidance unless they explicitly reference a requirement.

## 3. Requirements

**ESS-SWA-002-DI-001** — Each externally exchanged data contract SHALL define its meaning, type, units where applicable, and validity semantics.

**ESS-SWA-002-DI-002** — Designs SHALL distinguish logical behavioral authority from physical storage ownership.

**ESS-SWA-002-DI-003** — A data/interface design SHALL identify its contract owner, storage owner, sole mutation authority where applicable, and authorized physical writers acting on that authority's behalf.

**ESS-SWA-002-DI-004** — Physical memory placement and protection requirements SHALL be identified separately from logical ownership.

**ESS-SWA-002-DI-005** — Cross-component data exchange SHALL occur through an explicit public contract, including when data is stored centrally.

**ESS-SWA-002-DI-006** — The selected interaction contract SHALL specify applicable execution constraints, including ISR safety, blocking, synchronization, and freshness.

**ESS-SWA-002-DI-007** — Stubs or absent providers SHALL NOT silently report invented valid data unless explicitly required by the contract.

**ESS-SWA-002-DI-008** — Shared data dependencies SHOULD be included in coupling and change-impact reviews.

**ESS-SWA-002-DI-009** — A project MAY combine multiple permitted patterns across different data domains.

**ESS-SWA-002-DI-010** — A command contract SHALL distinguish acceptance from completion when execution is asynchronous.

**ESS-SWA-002-DI-011** — Coherent multi-field snapshots SHALL use an appropriate synchronization mechanism; volatile alone SHALL NOT be treated as an atomicity guarantee.

**ESS-SWA-002-DI-012** — Each data entity SHALL have exactly one component with authority to establish its engineering value. Multiple sources proposing values SHALL use distinct proposal contracts and an identified authoritative arbitration component rather than independently establish the same authoritative value.

**ESS-SWA-002-DI-013** — The software architecture specification SHALL identify each intercomponent data entity, event and operation by its identifier and record its semantic role, meaning, provider, mutation or emission authority as applicable, authorized users, interaction semantics and selected implementation pattern. For data it SHALL also record engineering quantity or logical kind, mathematical form, applicable units and reference frame, validity, and temporal behavior.

**ESS-SWA-002-DI-014** — Event contracts SHALL define the occurrence represented, authorized emitter, payload if any, delivery and ordering semantics, loss/coalescing policy, and relevant completion or failure behavior. Event occurrences SHALL be distinguished from data representations of occurrences.

**ESS-SWA-002-DI-015** — Interface implementation and physical storage placement SHALL be identified separately from the providing component and reviewed against applicable interaction and execution constraints. Provider-implemented, middleware-implemented and other suitable patterns MAY be selected.

**ESS-SWA-002-DI-016** — System-level retention and persistence policies applicable to software data SHALL be identified or referenced in the architecture; allocated requirements and implementation decisions SHALL remain traceable without requiring retention classifications in identifiers.

## 4. Independent design dimensions

For each data domain, record: (1) semantic/type definition ownership, (2) physical storage ownership, (3) behavioral authority and authorized writers, (4) access-contract and accessor implementation ownership, (5) memory placement and protection, (6) communication semantics, and (7) execution and synchronization semantics.

A centrally defined signal does not necessarily require centrally allocated storage. Conversely, middleware-owned storage does not grant middleware behavioral authority. A shared-data graph can create coupling without direct function calls.

## 5. Pattern catalog

| ID | Pattern | Contract / storage / behavior | Typical use |
| --- | --- | --- | --- |
| P1 | Encapsulated component state | Component / component / component | Internal control algorithm state |
| P2 | Shared contract, provider storage | Shared definition / component / component | Stable types with interchangeable providers |
| P3 | Centralized data and access | Shared contract definition / middleware / middleware access API | Common telemetry and shared signals |
| P4 | Central data with component behavior | Shared contract definition / middleware / component-owned access behavior | Stable product-family data with replaceable real/stub providers |
| P5 | Service abstraction | Service contract / provider / service API | Commands, transactions, validation |
| P6 | Message exchange | Message schema / queue or buffer / producer and router | Events, asynchronous telemetry |

Patterns are composable, not mutually exclusive. Pattern selection is per interface or data domain, not necessarily per project. The contract column describes definition placement, not the semantic provider; each intercomponent contract still has a single providing component under ESS-SWA-001.

### 5.1 P1 — Encapsulated component state
**Select when:** state is implementation-specific, external clients need behavior rather than raw storage, and ownership is unambiguous. **Tradeoff:** limited generic introspection.

### 5.2 P2 — Shared contract, provider storage
**Select when:** data semantics are stable across interchangeable implementations, but storage and acquisition belong with the provider. **Tradeoff:** common types can evolve into an overbroad dependency.

### 5.3 P3 — Centralized data and access
**Select when:** many consumers need stable, common data, diagnostics, or telemetry; uniform freshness and storage policies add value. **Tradeoff:** hidden producer/consumer coupling and possible synchronization overhead.

### 5.4 P4 — Central data with component-owned behavior
**Select when:** stable product-family data needs centralized allocation or memory policy while providers, validators, and stubs change between products. **Tradeoff:** split responsibility must be explicit to avoid unclear initialization or authority.

### 5.5 P5 — Service abstraction
**Select when:** operations carry validation, state transitions, errors, or long-running work. **Tradeoff:** service lifecycle and completion semantics require care.

### 5.6 P6 — Message exchange
**Select when:** producer and consumer schedules differ or every event matters. **Tradeoff:** capacity, ordering, overflow, and delivery guarantees must be designed.

## 6. Qualitative decision questions

**Stability:** Is the meaning stable across products? Are there alternate or absent providers? Is common diagnostic visibility needed?

**Storage:** Is special ECC, retained, redundant, MPU-protected, or linker-controlled memory required? Could a centralized *placement policy* with component-owned storage satisfy the need without centralizing the data itself?

**Authority:** Who may validate, transform, and write? Are physical writers acting for one authority, or are proposals being confused with authoritative values? Is the operation a query, a command, or a transaction?

**Execution:** Is access permitted from an ISR? May it block? Is latest-value sampling sufficient, or must every event be delivered? What are the freshness, atomicity, DMA coherency, and multicore requirements?

**Failure:** How are invalid, stale, absent, simulated, and substituted values represented? What happens on queue overflow or provider failure?

## 7. Interface contracts and C examples

A data contract describes meaning, units, validity, and type. An interaction contract describes how and when the data moves. The same measurement may be offered as a coherent high-rate snapshot, a diagnostic query, a telemetry sample, and a fault event.

The motor-controller example defines `MotObsvr_RotorPosnRec` and its `MotObsvr_GetRotorPosnRec` accessor. The coherent record includes angle, rotational speed, validity and sample time; the Get operation reports failure if no coherent valid sample is available. Provider implementation (P2) and middleware implementation (P4 with component behavior behind the contract) may be reviewed against the same freshness and synchronization requirements.

A service request such as `MotSupv_ReqMotEna` (P5) returns acceptance separately from completion; the current operational mode is a distinct authoritative data entity. See the [example dictionary and vocabulary](../../examples/motor-controller/README.md).

For a motor controller, fast FOC working state is normally P1; rotor measurements may be P2 or P4; a torque-enable request is P5; fault events can be P6; Ethernet telemetry can use P3 or P6. An ISR-to-task snapshot needs an explicit atomicity strategy; `volatile` is insufficient on its own.

## 8. Known design questions

ESS-SWD-001 defines semantic identifier naming. Optional validity/freshness encodings, concurrency primitives, asynchronous service protocols and detailed header conventions remain open for future development.


## Execution architecture relationship (informative)

This standard specifies the meaning and interaction semantics of data and interfaces, including freshness, validity, blocking, ISR safety, and synchronization expectations. [ESS-SWA-003](../ESS-SWA-003/STANDARD.md) specifies activity activation, scheduling, execution contexts, and the synchronization mechanisms used to satisfy those contracts. Centralized and distributed orchestration are both allowed; neither relaxes the interface contract. Data contract ownership and execution authority are distinct.

## Semantic classification and contract traceability (informative)

Parameter: a value characterizing configuration or behavior, including runtime-adjustable or adaptive parameters. Signal: information representing a measured, estimated, commanded or otherwise communicated value. State: retained information representing history or an authoritative operational condition. Event: occurrence, potentially with payload; not a Boolean variable by implication. Operation: invocable behavior or service. Classify each entity by its engineering purpose, not its C type or storage duration. A state flag or occurrence counter is data, separate from the event.

A physical writer (DMA, middleware, a generated accessor, or a storage service) may act on behalf of the sole engineering authority. Requests and proposals do not grant the requester authority over the resulting value. Each proposal is independently identified and owned; the arbitrator owns the resolved output. Interface ownership follows ESS-SWA-001. The existing P1–P6 patterns remain selectable; no universal middleware boundary is required. See [ESS-SWD-001](../ESS-SWD-001/STANDARD.md) for identifier grammar and [architecture dictionary template](../../templates/software-architecture-dictionary.md).

## 12. Conformance review checklist (informative)

- [ ] Are semantic, storage, authority, and interface owners distinguished, with one authority for each data entity?
- [ ] Are semantic classifications, event contracts and retention-policy references documented?
- [ ] Does the contract state validity, freshness, and failure behavior?
- [ ] Are execution and synchronization assumptions explicit?
- [ ] Was the chosen pattern compared against relevant alternatives?
- [ ] Are shared-data dependencies visible in architecture reviews?

## 13. Revision status and future work

This is a first working draft. Open issues and examples are not automatically normative. Reconcile terminology and cross-references with the companion standards before approval.

See [revision history](CHANGELOG.md) and [repository conventions](../../README.md).
