# ESS-CM-001 — Engineering Configuration and Baseline Management

| Metadata | Value |
| --- | --- |
| Identifier | ESS-CM-001 |
| Version | 0.1.0 |
| Status | Draft for Review — not approved |
| Classification | Engineering standard |

## 1. Purpose and scope

Defines tool-independent configuration items, complete engineering configurations, revisions, development streams, integration, qualification, baselines and status accounting.

This standard is technology-independent. Applicability and deviations should be evaluated in the context of the engineering project.

## 2. Normative language

**SHALL** denotes a mandatory conformance requirement. **SHOULD** denotes a recommendation whose deviation warrants engineering rationale. **MAY** denotes a permitted option. Only explicitly identified requirement statements in Section 3 are normative; other sections provide definitions, interpretation, and informative guidance unless they explicitly reference a requirement.

## 3. Requirements

**ESS-CM-001-CM-001** — Every controlled configuration item SHALL have a stable identity independent of storage location and engineering tool.

**ESS-CM-001-CM-002** — An engineering configuration SHALL identify the applicable requirements, architecture, implementation, verification specifications, and other defining artifacts.

**ESS-CM-001-CM-003** — Controlled revisions SHALL be identifiable and traceable to their predecessor or origin configuration.

**ESS-CM-001-CM-004** — Each controlled development stream SHALL have an identifiable origin configuration and declared purpose.

**ESS-CM-001-CM-005** — Changes to controlled items SHALL be recorded with sufficient information to identify their content, origin, and rationale.

**ESS-CM-001-CM-006** — Parallel development streams MAY be used when appropriate to project needs.

**ESS-CM-001-CM-007** — Integration between streams SHALL preserve traceability to originating revisions.

**ESS-CM-001-CM-008** — Conflicts SHALL be resolved before a combined configuration is accepted.

**ESS-CM-001-CM-009** — Integrated configurations SHALL receive verification commensurate with change impact and intended use.

**ESS-CM-001-CM-010** — Every established baseline SHALL be immutable and identify its complete constituent engineering configuration.

**ESS-CM-001-CM-011** — Released configurations SHALL be reproducible from controlled artifacts, dependencies, and relevant build/environment information.

**ESS-CM-001-CM-012** — Qualification evidence SHALL identify the exact configuration and environment evaluated.

**ESS-CM-001-CM-013** — Configuration-item identity, version, and relationships SHALL NOT depend on repository topology or vendor-specific tools.

**ESS-CM-001-CM-014** — Feature and product configurations SHALL identify or unambiguously resolve constituent configuration-item versions and capability providers.

**ESS-CM-001-CM-015** — Configuration status accounting SHALL permit determination of applicable revisions, baseline status, and change history.

**ESS-CM-001-CM-016** — Projects SHALL define the development, integration, review, and baselining controls applicable to their work in a configuration-management plan or equivalent controlled record.

**ESS-CM-001-CM-017** — Change-impact assessment SHOULD account for dependent configurations and potentially invalidated qualification evidence.

## 4. Configuration model

A **configuration item (CI)** is an independently identified engineering entity under change control. A **configuration** is the selected state of that entity and its defining artifacts, which may include requirements, architecture, code, tests, and relevant external references. A **revision** identifies a particular state during evolution. A **development stream** is a mutable line of work with an identifiable origin. A **baseline** is a deliberately established, immutable configuration for a declared purpose.

A component version identifies the **complete engineering configuration**, not only compiled code. A feature configuration may reference component configurations and contain its own requirements, integration architecture, and qualification tests. Product configurations resolve feature, component, and other engineering dependencies. Resolution and deployment allocation are separate activities.

## 5. Development streams and revisions

Projects may use a common integration stream, short-lived feature streams, parallel component streams, release streams, and maintenance streams. These are selectable strategies, not mandatory repository layouts. Stream creation, change identification, integration authority, and revision traceability must be defined by the project's configuration-management plan.

| Strategy | Suitable context | Main risk |
| --- | --- | --- |
| Single integration stream | Coordinated work and frequent integration | Unfinished changes affecting integration |
| Short-lived change streams | Isolated defects, experiments, features | Delayed conflicts and verification |
| Release streams | Concurrently supported product generations | Divergence and repeated propagation |
| Maintenance streams | Controlled corrections to fielded baselines | Backport and regression risk |
| Independent CI streams | Components evolving at different rates | Cross-item compatibility |

## 6. Change integration and conflict resolution

**Artifact integration** combines modifications to individual files, models, requirements, or tests. **Configuration integration** additionally establishes that the combined engineering state is coherent, traceable, and verified as appropriate. A conflict-free source merge is not sufficient evidence of configuration consistency.

A practical conceptual lifecycle is: working revision → candidate integration → accepted integration → baseline candidate → established baseline. Projects MAY combine gates when controls remain effective; these are conceptual states, not five mandatory approvals.

## 7. Baselines, release, and qualification

A baseline identifies the precise versions of constituent artifacts and dependencies, its intended purpose, approval status, and associated evidence. Verification results apply to the configuration actually tested; component-level unit-test success does not establish every possible feature integration or hardware variant. Large evidence artifacts MAY be stored outside the primary source repository when integrity and retrievability are preserved.

## 8. Configuration status accounting and change impact

A project should be able to answer: What is the currently selected configuration? What changed, why, and from which revision? Which baselines include the change? What dependent features/products may be affected? Which verification evidence remains applicable?

## 9. Configuration management plan (CMP)

The project CMP selects development strategies, CI boundaries, roles, change controls, integration criteria, baseline approval rules, evidence retention, status reporting, and implementation tools. ESS-CM-001 defines acceptable engineering semantics; a CMP selects applicable controls; implementation guides explain specific tool procedures.

## 10. Tool independence

This standard does not require Git, monorepos, multiple repositories, YAML, a particular ALM system, or a named branching convention. A Git commit and an engineering CI revision are related but not equivalent: the former captures a repository snapshot, while the latter identifies an engineering item's controlled state.

## 11. Illustrative composition

```text
Product configuration
  -> TorqueControl feature baseline
       -> MotorControl component baseline
       -> RotorPosition component baseline
       -> Feature requirements and qualification evidence
  -> Hardware revision and deployment allocation
```

The actual resolution mechanism is an implementation concern, but ambiguity, incompatibility, and unqualified combinations must be surfaced rather than silently accepted.


## 12. Conformance review checklist (informative)

- [ ] Are all CIs and streams uniquely identified?
- [ ] Can the complete engineering configuration be reconstructed?
- [ ] Are change origin and integration decisions traceable?
- [ ] Is baseline immutability enforced?
- [ ] Does evidence identify the exact evaluated configuration?
- [ ] Does the project CMP define applicable development and release controls?

## 13. Revision status and future work

This is a first working draft. Open issues and examples are not automatically normative. Reconcile terminology and cross-references with the companion standards before approval.

See [revision history](CHANGELOG.md) and [repository conventions](../../README.md).
