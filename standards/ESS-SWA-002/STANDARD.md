# ESS-SWA-002 — Data and Interface Design Patterns

| Metadata | Value |
| --- | --- |
| Identifier | ESS-SWA-002 |
| Version | 0.1.1 |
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

**ESS-SWA-002-DI-003** — A data/interface design SHALL identify the owners of its contract, storage, and authorized mutations.

**ESS-SWA-002-DI-004** — Physical memory placement and protection requirements SHALL be identified separately from logical ownership.

**ESS-SWA-002-DI-005** — Cross-component data exchange SHALL occur through an explicit public contract, including when data is stored centrally.

**ESS-SWA-002-DI-006** — The selected interaction contract SHALL specify applicable execution constraints, including ISR safety, blocking, synchronization, and freshness.

**ESS-SWA-002-DI-007** — Stubs or absent providers SHALL NOT silently report invented valid data unless explicitly required by the contract.

**ESS-SWA-002-DI-008** — Shared data dependencies SHOULD be included in coupling and change-impact reviews.

**ESS-SWA-002-DI-009** — A project MAY combine multiple permitted patterns across different data domains.

**ESS-SWA-002-DI-010** — A command contract SHALL distinguish acceptance from completion when execution is asynchronous.

**ESS-SWA-002-DI-011** — Coherent multi-field snapshots SHALL use an appropriate synchronization mechanism; volatile alone SHALL NOT be treated as an atomicity guarantee.

## 4. Independent design dimensions

For each data domain, record: (1) semantic/type definition ownership, (2) physical storage ownership, (3) behavioral authority and authorized writers, (4) access-contract and accessor implementation ownership, (5) memory placement and protection, (6) communication semantics, and (7) execution and synchronization semantics.

A centrally defined signal does not necessarily require centrally allocated storage. Conversely, middleware-owned storage does not grant middleware behavioral authority. A shared-data graph can create coupling without direct function calls.

## 5. Pattern catalog

| ID | Pattern | Contract / storage / behavior | Typical use |
| --- | --- | --- | --- |
| P1 | Encapsulated component state | Component / component / component | Internal control algorithm state |
| P2 | Shared contract, provider storage | Shared definition / component / component | Stable types with interchangeable providers |
| P3 | Centralized data and access | Middleware / middleware / middleware access API | Common telemetry and shared signals |
| P4 | Central data with component behavior | Middleware / middleware / component-owned access behavior | Stable product-family data with replaceable real/stub providers |
| P5 | Service abstraction | Service contract / provider / service API | Commands, transactions, validation |
| P6 | Message exchange | Message schema / queue or buffer / producer and router | Events, asynchronous telemetry |

Patterns are composable, not mutually exclusive. Pattern selection is per interface or data domain, not necessarily per project.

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

**Authority:** Who may validate, transform, and write? Are there multiple writers? Is the operation a query, a command, or a transaction?

**Execution:** Is access permitted from an ISR? May it block? Is latest-value sampling sufficient, or must every event be delivered? What are the freshness, atomicity, DMA coherency, and multicore requirements?

**Failure:** How are invalid, stale, absent, simulated, and substituted values represented? What happens on queue overflow or provider failure?

## 7. Interface contracts and C examples

A data contract describes meaning, units, validity, and type. An interaction contract describes how and when the data moves. The same measurement may be offered as a coherent high-rate snapshot, a diagnostic query, a telemetry sample, and a fault event.

```c
/* Shared contract; implementation and storage may be provider-owned (P2). */
typedef struct {
    float mechanical_rad;
    float mechanical_rad_per_s;
    bool valid;
    uint32_t sample_time_us;
} RotorPositionSnapshot;

/* Returns false when no coherent valid sample is available.
 * Concurrency and freshness guarantees must be specified separately. */
bool RotorPosition_TryRead(RotorPositionSnapshot *out);
```

```c
/* Service command (P5): accepted does not imply completed. */
typedef enum {
    MOTOR_CMD_REJECTED,
    MOTOR_CMD_ACCEPTED
} MotorCommandResult;

MotorCommandResult Motor_RequestEnable(void);
bool Motor_IsEnabled(void);
```

For a motor controller, fast FOC working state is normally P1; rotor measurements may be P2 or P4; a torque-enable request is P5; fault events can be P6; Ethernet telemetry can use P3 or P6. An ISR-to-task snapshot needs an explicit atomicity strategy; `volatile` is insufficient on its own.

## 8. Known design questions

Future revisions may standardize optional validity/freshness encodings, generated API naming, concurrency primitives, asynchronous service protocols, and detailed header conventions. These are intentionally not universal requirements in v0.1.0.


## Execution architecture relationship (informative)

This standard specifies the meaning and interaction semantics of data and interfaces, including freshness, validity, blocking, ISR safety, and synchronization expectations. [ESS-SWA-003](../ESS-SWA-003/STANDARD.md) specifies activity activation, scheduling, execution contexts, and the synchronization mechanisms used to satisfy those contracts. Centralized and distributed orchestration are both allowed; neither relaxes the interface contract. Data contract ownership and execution authority are distinct.

## 12. Conformance review checklist (informative)

- [ ] Are semantic, storage, authority, and interface owners distinguished?
- [ ] Does the contract state validity, freshness, and failure behavior?
- [ ] Are execution and synchronization assumptions explicit?
- [ ] Was the chosen pattern compared against relevant alternatives?
- [ ] Are shared-data dependencies visible in architecture reviews?

## 13. Revision status and future work

This is a first working draft. Open issues and examples are not automatically normative. Reconcile terminology and cross-references with the companion standards before approval.

See [revision history](CHANGELOG.md) and [repository conventions](../../README.md).
