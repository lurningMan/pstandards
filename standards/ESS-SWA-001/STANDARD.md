# ESS-SWA-001 — Software Functional Composition

| Metadata | Value |
| --- | --- |
| Identifier | ESS-SWA-001 |
| Version | 0.2.0 |
| Status | Draft for Review — not approved |
| Classification | Engineering standard |

## 1. Purpose and scope

Defines software units, modules, components and cross-disciplinary features, with ownership, boundaries, cohesion, coupling, and traceability.

This standard is technology-independent. Applicability and deviations should be evaluated in the context of the engineering project.

## 2. Normative language

**SHALL** denotes a mandatory conformance requirement. **SHOULD** denotes a recommendation whose deviation warrants engineering rationale. **MAY** denotes a permitted option. Only explicitly identified requirement statements in Section 3 are normative; other sections provide definitions, interpretation, and informative guidance unless they explicitly reference a requirement.

## 3. Requirements

**ESS-SWA-001-FC-001** — Each module SHALL have exactly one owning software component.

**ESS-SWA-001-FC-002** — Each component SHALL be associated with at least one feature, including a platform or infrastructure feature when appropriate.

**ESS-SWA-001-FC-003** — A component SHALL specify its public provided interfaces and required external interfaces; declaration and implementation placement are independent design decisions.

**ESS-SWA-001-FC-004** — Component-internal module interfaces MAY remain private to that component.

**ESS-SWA-001-FC-005** — A component SHALL NOT directly access another component's private interfaces or state.

**ESS-SWA-001-FC-006** — A subset of modules SHOULD be considered for extraction when it forms a distinct, internally cohesive responsibility with a coherent public boundary; extraction SHALL NOT be automatic.

**ESS-SWA-001-FC-007** — Unusually high intercomponent coupling SHOULD trigger an architectural review; the disposition and rationale SHOULD be recorded.

**ESS-SWA-001-FC-008** — Refactoring SHALL keep component ownership, public contracts, feature relationships, and dependency descriptions consistent.

**ESS-SWA-001-FC-009** — A feature SHALL represent a system-level capability rather than a software containment tier.

**ESS-SWA-001-FC-010** — Features MAY be realized by software, electrical, mechanical, or other engineering elements.

**ESS-SWA-001-FC-011** — A component MAY contribute to multiple features.

**ESS-SWA-001-FC-012** — Feature-to-component realization relationships SHALL be traceable.

**ESS-SWA-001-FC-013** — Public interfaces SHOULD group cohesive contracts; a component MAY expose multiple logical interfaces.

**ESS-SWA-001-FC-014** — Cyclic component dependencies SHOULD be avoided and justified when retained.

**ESS-SWA-001-FC-015** — Each intercomponent interface in a resolved engineering configuration SHALL have exactly one providing component responsible for its semantic contract. Required interfaces and alternate provider selections SHALL resolve unambiguously to that provider.

**ESS-SWA-001-FC-016** — The software architecture specification SHALL identify component namespaces, provided and required interfaces, and externally invocable component entry points. Identifiers SHALL conform to [ESS-SWD-001](../ESS-SWD-001/STANDARD.md).

## 4. Functional entities

### 4.1 Unit
The smallest independently specified behavior, usually a function in embedded C. Unit-testability does not require exposing every private helper through a public header.

### 4.2 Module
A cohesive implementation unit, ordinarily one `.c` translation unit and associated declarations. A module may implement several functions. Header files are declaration artifacts (module interface, component-public, component-internal, shared type contract, or configuration contract), not automatically standalone modules. Header-only modules are permissible when justified.

### 4.3 Component
One or more modules implementing a coherent responsibility. A one-module component is valid. A component is an encapsulation and ownership boundary, not a requirement to create a separate repository or deployable binary. Its public contracts may include control, diagnostics, data, configuration, and execution interfaces.

### 4.4 Feature
A system capability and traceability grouping across engineering disciplines. Feature membership and component ownership are different relationships. Features and components can relate many-to-many; a feature may require abstract capabilities rather than name a specific provider.

## 5. Cohesion, coupling, and extraction

Prefer strong cohesion within components and minimal unnecessary coupling across component boundaries. Review interface breadth, shared-data dependencies, behavioral knowledge, temporal dependencies, change propagation, and cycles separately. A high operation count is not by itself high coupling; several operations can constitute one coherent contract.

When a cluster of modules has distinct responsibilities, stronger internal than external cohesion, and a clean contract, consider extraction. Compare extraction against the additional interface, timing, and integration costs. Valid review outcomes include retaining the boundary, splitting or merging components, relocating modules, refining contracts, or introducing a shared data-exchange abstraction.

## 6. Feature and product composition

Products select features and resolve their required capabilities to concrete component configurations. Configuration resolution and deployment allocation are separate activities. Exact versions, baselines, and qualification evidence are governed by [ESS-CM-001](../ESS-CM-001/STANDARD.md).

## 7. Illustrative example

A torque-control feature may involve motor-control, rotor-position, inverter-output, and fault-management components. Rotor-position may also support a diagnostics feature. The motor-control component owns its control modules; participating in two features does not give those features shared ownership of its modules.

```text
TorqueControl feature ------> MotorControl component
             |--------------> RotorPosition component
             |--------------> InverterOutput component
Diagnostics feature --------> RotorPosition component
```


## Execution allocation and functional ownership (informative)

Functional components own behavior and modules, not necessarily threads, interrupts, or dispatchers. A single execution context can invoke activities from multiple components, while one component can contribute activities to multiple contexts. Activation, execution-context allocation, scheduling, orchestration, and temporal feasibility are governed by [ESS-SWA-003](../ESS-SWA-003/STANDARD.md). Centralized and distributed orchestration are both permissible; neither changes module/component ownership.

## Interface ownership and component identity (informative)

A provider owns the meaning and obligations of its public contract, not necessarily its declarations, storage or implementation. A component entry point implements functional behavior; an intercomponent interface exposes an interaction contract. An entry point can implement an interface or be invoked through a dispatcher, middleware, or other reviewed mechanism. One interface provider may serve many consumers; alternate providers are selected per configuration. Feature membership and deployment do not define component namespace. See ESS-SWA-002 for authority and implementation pattern selection and ESS-SWA-003 for invocation bindings.

## 12. Conformance review checklist (informative)

- [ ] Does every module have exactly one component owner?
- [ ] Can external users identify provided and required contracts, a single provider for each, and the component entry points?
- [ ] Are private interfaces shielded from other components?
- [ ] Are feature realizations traceable, including cross-disciplinary elements?
- [ ] Have high-coupling and cyclic dependencies been reviewed?

## 13. Revision status and future work

This is a first working draft. Open issues and examples are not automatically normative. Reconcile terminology and cross-references with the companion standards before approval.

See [revision history](CHANGELOG.md) and [repository conventions](../../README.md).
