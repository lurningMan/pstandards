# ESS-SWA-003 — Software Execution Architecture

| Metadata | Value |
| --- | --- |
| Identifier | ESS-SWA-003 |
| Version | 0.2.0 |
| Status | Draft for Review — not approved |
| Classification | Engineering standard |

## 1. Purpose and scope

Defines technology-independent principles and design patterns for the activation, scheduling, coordination, synchronization, allocation, and supervision of embedded software execution. It applies to bare-metal, interrupt-driven, RTOS, and hybrid designs. No specific kernel, scheduler, processor, or programming language is required.

This standard governs **execution architecture**, not functional decomposition, interface data semantics, or the meaning of system operating modes. Companion standards: [ESS-SWA-001](../ESS-SWA-001/STANDARD.md) (functional ownership), [ESS-SWA-002](../ESS-SWA-002/STANDARD.md) (data and interaction contracts), and [ESS-CM-001](../ESS-CM-001/STANDARD.md) (controlled engineering configurations).

## 2. Normative language and applicability

**SHALL** denotes a conformance requirement, **SHOULD** a recommendation for which deviations warrant rationale, and **MAY** a permitted choice. Only identified requirements in Section 3 are normative. Pattern descriptions, examples, and checklists are informative. Conditional phrases such as *where applicable* mean a project may justify non-applicability, not silently omit the analysis.

## 3. Requirements

**ESS-SWA-003-EA-001** — An architecture SHALL identify executable activities and the execution contexts in which they may run.

**ESS-SWA-003-EA-002** — An architecture SHALL identify activation sources and dispatch authority for each executable activity.

**ESS-SWA-003-EA-003** — Executable activity allocation SHALL NOT be assumed to be identical to functional component ownership.

**ESS-SWA-003-EA-004** — An architecture SHALL identify the timing constraints applicable to time-constrained activities, including the relevant reference event and completion criteria.

**ESS-SWA-003-EA-005** — An architecture SHALL specify the behavior when a new activation occurs before a prior activation is completed, where reactivation is possible.

**ESS-SWA-003-EA-006** — Ordering dependencies that affect functional correctness SHALL be identified and satisfied by the selected execution design.

**ESS-SWA-003-EA-007** — An architecture MAY use centralized orchestration, distributed orchestration, or a combination of both.

**ESS-SWA-003-EA-008** — Regardless of orchestration pattern, the authority responsible for activation, dispatch, and execution ordering SHALL be identifiable.

**ESS-SWA-003-EA-009** — Shared resources and data accessed from potentially concurrent contexts SHALL have an identified synchronization or ownership-transfer strategy.

**ESS-SWA-003-EA-010** — Execution contexts SHALL respect the blocking, reentrancy, ISR-safety, and synchronization constraints of invoked interfaces.

**ESS-SWA-003-EA-011** — Timing-critical activities SHALL have an appropriate feasibility argument, based on execution demand, scheduling behavior, interference, and timing requirements.

**ESS-SWA-003-EA-012** — An architecture SHALL define the expected handling of relevant execution overruns, missed deadlines, or unserviceable activation backlogs.

**ESS-SWA-003-EA-013** — Required initialization and readiness dependencies SHALL be satisfied before dependent activities enter their intended operational execution.

**ESS-SWA-003-EA-014** — Execution monitoring and escalation responsibilities SHALL be identifiable for faults that can compromise required execution behavior.

**ESS-SWA-003-EA-015** — An architecture SHOULD minimize unnecessary coupling between functional components and specific scheduling mechanisms.

**ESS-SWA-003-EA-016** — A project SHOULD document the rationale for its execution model and major scheduling or orchestration decisions.

**ESS-SWA-003-EA-017** — Execution and synchronization designs SHALL preserve the validity, freshness, ordering, and completion semantics of the applicable interaction contracts.

**ESS-SWA-003-EA-018** — The design SHALL identify how activity suspension, restart, and shutdown affect pending work and shared resources when those operations are supported.

**ESS-SWA-003-EA-019** — Priority and resource-access decisions SHOULD consider bounded blocking, starvation, deadlock, and priority inversion risks.

**ESS-SWA-003-EA-020** — Execution architecture descriptions SHALL identify relevant processing-resource allocation and interrupt/task interaction boundaries.

**ESS-SWA-003-EA-021** — The software architecture specification SHALL identify component entry points and orchestration activities by identifier, functional purpose, owner, activation bindings, execution contexts, dispatch authority and relevant temporal, ordering and synchronization contracts.

**ESS-SWA-003-EA-022** — For event-triggered component entry points, the architecture SHALL identify event-to-entry-point bindings and their delivery, dispatch, ordering, reactivation and failure semantics consistent with ESS-SWA-002. A functional entry point MAY be bound to multiple activation mechanisms when its execution contract permits them.

**ESS-SWA-003-EA-023** — The identifiers of component entry points and orchestration activities SHALL follow [ESS-SWD-001](../ESS-SWD-001/STANDARD.md); callback status alone SHALL NOT determine a functional entry point's identity.

## 4. Execution architecture conceptual model

- **Functional component:** encapsulation and ownership entity defined by ESS-SWA-001.
- **Executable activity:** architecturally identifiable work, such as a periodic runnable, event handler, task step, callback, or interrupt handler. It need not map one-to-one to a function or OS task.
- **Activation source:** cause that releases work, such as a timer, interrupt, event, explicit call, or scheduler tick.
- **Release / activation:** an activity becomes eligible to execute; this does not imply immediate execution.
- **Dispatcher:** mechanism that invokes eligible work.
- **Execution context:** environment in which work runs, such as a main loop, ISR, RTOS task, cooperative dispatcher, or deferred-work context.
- **Processing resource:** processor, core, or execution domain on which a context is allocated.
- **Orchestration:** coordination of multiple activities to achieve a functional sequence, including ordering and dependency management.
- **Scheduling:** policy and mechanism determining when eligible activities execute and how they contend for processing time.

A component may contribute activities to several contexts. A context may execute activities belonging to several components. Activation sources, execution contexts, and processing resources likewise have non-one-to-one relationships. This orthogonality avoids requiring components to mirror RTOS tasks.

A practical architecture record maps: **component → activity → activation source → execution context → processing resource**, plus temporal constraints, required interfaces, and ordering/synchronization relationships.

## 5. Activation and dispatch

Identify periodic, event-triggered, interrupt-triggered, explicit-call, and conditionally enabled activation. For each relevant activity consider its activation source, eligibility, dispatch mechanism, concurrency/reentrancy, and backlog semantics.

When an activation arrives during ongoing work, permitted strategies include queuing, coalescing, latest-value replacement, rejecting an activation, or allowing concurrent instances when safe. These choices affect timing, freshness, and loss semantics and should not be left to accidental scheduler behavior.

**Activation is not authorization:** the activity may execute while operational state prohibits some effects (for example, a control ISR may run while motor torque is disabled). Operational permission policy belongs to a future state/lifecycle standard.

## 6. Execution model pattern catalog

Patterns are composable; a system may combine them.

| Pattern | Model | Advantages | Risks and selection considerations |
| --- | --- | --- | --- |
| P1 | Superloop / foreground-background | Minimal infrastructure; visible call order | Long work delays later work; interrupt interactions |
| P2 | Time-triggered cyclic executive | Explicit rates and sequencing; analyzable timing | Overruns, rate alignment, inflexible dispatch |
| P3 | Cooperative event dispatcher | Event responsiveness without task preemption | Long handlers stall others; queue/backlog design |
| P4 | Preemptive task scheduling | Independent task priorities and blocking waits | Races, priority inversion, stack and scheduler costs |
| P5 | Hybrid ISR and deferred execution | Prompt hardware reaction with bounded deferred work | Handoff races, interrupt load, queue loss |

### P1 — Superloop
A foreground loop repeatedly invokes activities, possibly with interrupt-set flags. Prefer for modest timing and concurrency needs. Specify worst-case iteration delay and interrupt interactions.

### P2 — Cyclic executive
A dispatcher runs an explicit schedule or rate groups. Prefer when periodic behavior and deterministic ordering dominate. Specify phase, release, overrun, and skipped-cycle policy.

### P3 — Cooperative event dispatcher
An event loop invokes handlers that return promptly. Prefer when event-driven work dominates and bounded run-to-completion steps are possible. Specify event delivery, queue capacity, and handler limits.

### P4 — Preemptive multitasking
Tasks compete under a priority- or time-based scheduling policy. Prefer when independent timing and blocking behavior justify concurrency. Specify priorities, stacks, preemption, synchronization, and feasibility.

### P5 — Hybrid ISR/deferred
Minimal interrupt work performs urgent acquisition or control and defers noncritical work to a loop or task. Some hard-real-time control loops may intentionally perform substantial bounded work in an ISR; the design decision depends on latency, interference, and hardware constraints.

## 7. Scheduling and temporal architecture

Specify as applicable: period or minimum interarrival time, release event, phase, start-time jitter, execution demand (including WCET assumptions), response time, deadline, and end-to-end latency. These are distinct concepts: a period does not automatically equal a deadline; response time includes waiting/interference, not merely CPU execution time.

For periodic activities, analyze scheduling feasibility under the chosen policy, including interrupt load, nonpreemptible sections, blocking, nested preemption, and communication overhead. For event-driven work, consider bursts, backlogs, service rates, and queue limits. Utilization alone is not always a sufficient schedulability proof.

Timing assurance may use measurement, analytical bounds, simulation, or a justified combination, proportionate to risk and criticality. Define what happens when the assumptions fail.

## 8. Concurrency and synchronization

Consider:
- Single-writer ownership and ownership-transfer protocols.
- Atomic scalar exchange and coherent multi-field snapshots.
- Critical sections, mutexes, semaphores, event flags, queues, and double buffers.
- Lock-free or wait-free exchange when justified by platform guarantees.
- ISR/task handoff, nested interrupts, reentrancy, DMA visibility, memory ordering, and cache coherency.
- Bounded blocking, priority inversion, deadlock, starvation, and resource-ordering rules.

Distinguish **mutual exclusion**, **notification**, **data transfer**, and **completion acknowledgment**. `volatile` is not by itself an atomicity or synchronization mechanism. ESS-SWA-002 defines the meaning and interaction semantics of data; this standard addresses the execution mechanisms that satisfy them.

## 9. Execution sequencing and orchestration

An orchestration model describes ordered and conditional execution dependencies across activities, including cross-component workflows. The architecture may select:

- **Centralized orchestration:** a coordinator, cyclic dispatcher, or scheduler-controlled sequence owns ordering. Easier to inspect global dependencies; can become tightly coupled or a single coordination bottleneck.
- **Distributed orchestration:** components or activities react to explicit events, readiness, or completion signals. Supports autonomy and extensibility; may obscure end-to-end order, timing, and failure propagation.
- **Hybrid orchestration:** critical sequences centrally coordinated while independent services react to events.

**All three are permitted.** Identify who owns each activation, ordering constraint, dependency, timeout, and error path. Do not imply that the existence of an RTOS task is sufficient to define orchestration.

### Example: motor-control chain

```text
ADC acquisition → rotor-position update → current control
  → voltage command → PWM update
```

These operations may belong to different components yet execute in one ISR, or may be split into synchronized contexts. Preserve data age, ordering, and end-to-end deadline in either case. A queue between steps changes the timing and loss semantics and requires explicit consideration.

## 10. Execution contexts and allocation

Record where each activity may run and what it may do: interrupt priority/nesting, RTOS thread affinity, blocking permissions, reentrancy, maximum nonpreemptible work, and resource access. Component ownership is independent of context allocation. A public API may be callable from one context but unsafe from another; interface constraints must agree with ESS-SWA-002.

For multicore or distributed systems, identify processing allocation and cross-domain handoffs here; detailed node/core deployment and network architecture can be addressed in a future dedicated standard.

## 11. Initialization and execution lifecycle

Identify startup prerequisites, dependency readiness, scheduler/interrupt enable ordering, and safe activation of periodic work. Also consider suspension, restart, shutdown, and what happens to pending work and shared resources.

This section covers **execution readiness and coordination**. The functional meaning of states such as *Disabled*, *Calibrating*, *Enabled*, and *Faulted* is outside this standard's detailed scope.

## 12. Execution monitoring and overload management

Define monitoring appropriate to execution risks: deadline misses, ISR/task overruns, missed releases, queue overflow, starvation, stack margin, watchdog supervision, and CPU load. Specify containment and escalation responsibilities, including the case where the monitored context itself is unable to report failure.

Execution monitoring identifies violations; a separate fault-management architecture may decide system-level mitigation. Watchdog feeding should reflect meaningful progress rather than merely timer activity.

## 13. Pattern selection and tradeoffs

Evaluate determinism, worst-case latency, event burstiness, coupling, execution complexity, available RAM/CPU, debugging, portability, safety criticality, and evidence burden. Avoid mandatory task counts, priority values, CPU-utilization thresholds, or a universal RTOS requirement. Record material design decisions and assumptions.

## 14. Worked examples (informative)

### 14.1 Bare-metal periodic dispatcher

A foreground dispatcher invokes the fast group when its release is pending and the slow group when its release is pending, then processes queued events. Release consumption must use an atomic or otherwise safe handoff from the timer/ISR. This is not inherently deadline-safe: analyze loop interference and backlog behavior.

### 14.2 RTOS with fast ISR and supervisory task

```text
ADC/DMA completion ISR (~10 kHz)
  -> acquire coherent samples
  -> execute bounded FOC chain
  -> update PWM
  -> publish latest snapshot

Supervisory task (~100 Hz)
  -> consume snapshot
  -> update supervisory state and diagnostics
  -> process commands

Network task (event-driven)
  -> receive protocol messages
  -> publish telemetry / dispatch requests
```

If the control chain runs in a deferred high-priority task instead, quantify wakeup latency and interference. Either design can be valid. The example assumes a specified synchronization contract for snapshots and command handoffs.

### 14.3 Centralized vs distributed coordination

A centralized coordinator can invoke `Acquire → Estimate → Control → Actuate` in one bounded sequence. A distributed design can emit completion events and allow each activity to trigger its successor. The latter must still specify event delivery, loss, timeouts, and the end-to-end deadline. Neither model is mandated.

## Functional entry points and bindings (informative)

An entry point names the behavior exposed by a component; a callback is a relationship between an activation source and that behavior. For example, the conversion-completion event `AdcDrvr1_CnvnCmplEve` may activate `ISen_ProcCnvn`, without the latter's name encoding callback status. A periodic dispatcher or test harness could invoke the same entry point when its contract permits it. Middleware, provider code, an event router or a scheduler can establish the binding according to the selected interface and orchestration patterns. A single emitter may have multiple consumers; synchronous fan-out is not implied. Record the bindings explicitly in the architecture specification. See the [motor-controller worked example](../../examples/motor-controller/README.md).

## 15. Conformance review checklist (informative)

- [ ] Are executable activities, entry points, event bindings, contexts, activation sources, and processing resources identified?
- [ ] Are functional component ownership and execution allocation distinguished?
- [ ] Are dispatch authority and ordering dependencies explicit, regardless of orchestration style?
- [ ] Are timing assumptions, deadlines, interference, and overload policies documented?
- [ ] Are shared-data and shared-resource synchronization strategies defined?
- [ ] Do invoked interfaces permit their actual ISR/task context and blocking behavior?
- [ ] Are startup/readiness, restart, and shutdown dependencies addressed?
- [ ] Are execution monitoring and escalation responsibilities assigned?
- [ ] Is the chosen execution pattern justified for the system's constraints?

## 16. Open decisions and future work

Potential future refinements include a common execution-allocation artifact schema, timing-evidence guidance, detailed multicore treatment, quantitative criticality-dependent assurance criteria, and reusable synchronization examples. Do not treat these proposals as current requirements.

See [revision history](CHANGELOG.md) and [repository conventions](../../README.md).
