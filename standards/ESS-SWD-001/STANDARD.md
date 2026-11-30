# ESS-SWD-001 — Software Naming and Identifier Conventions

| Metadata | Value |
| --- | --- |
| Identifier | ESS-SWD-001 |
| Version | 0.1.0 |
| Status | Draft for Review — not approved |
| Classification | Engineering standard |

## 1. Purpose and scope

Establishes technology-independent semantic identifier conventions for project-authored embedded software constructs, including model-based and hand-written implementations. It applies to component namespaces, data, events, interface operations, functional entry points, orchestration and internal constructs. External vendor APIs, language-defined tokens and generated symbols constrained by external tooling are not renamed by this standard; their mapping to project identifiers is documented when necessary. This standard governs identification, not interface placement, storage technology or execution architecture.

## 2. Normative language and references

**SHALL** denotes a mandatory conformance requirement. **SHOULD** denotes a recommendation whose deviation warrants rationale. **MAY** denotes a permitted choice. Only the identified requirements in Section 3 are normative; subsequent grammar and definitions explain those requirements.

Normative vocabulary reference: AUTOSAR Classic Platform R25-11, *SW-C and System Modeling Guide*, document ID 207, published 2025-11-27, Appendix A, AI Specification Keyword Set (AISpecificationKeywordSet), pp. 62–116. Use the **Abbreviation** column paired with the **Long Name** column and description, not the separate Short Name column. This is an ESS vocabulary selection rule, not adoption of all AUTOSAR modeling or RTE naming rules.

Companion standards: [ESS-SWA-001](../ESS-SWA-001/STANDARD.md), [ESS-SWA-002](../ESS-SWA-002/STANDARD.md), [ESS-SWA-003](../ESS-SWA-003/STANDARD.md), [ESS-CM-001](../ESS-CM-001/STANDARD.md).

## 3. Requirements

**ESS-SWD-001-NI-001** — Project-authored identifiers SHALL express the engineering purpose of the entity using controlled English vocabulary and SHALL be valid in the applicable implementation environment.

**ESS-SWD-001-NI-002** — Identifier words SHALL use the applicable Abbreviation from the referenced R25-11 Appendix A for the intended Long Name and meaning, or a documented project-specific supplemental keyword when no suitable entry exists. The project SHALL retain the exact reference release and its applicable supplement as controlled artifacts.

**ESS-SWD-001-NI-003** — Supplemental vocabulary SHALL identify the short name, long name, meaning and usage restrictions where applicable. Supplements SHALL NOT redefine an existing short name to an unrelated meaning or introduce ambiguous abbreviations. Project-specific additions SHALL reside in project documentation rather than an ESS-wide keyword extension list.

**ESS-SWD-001-NI-004** — Names SHALL concatenate keyword tokens with their registered capitalization and use a single underscore between a component namespace and its semantic identifier. Identifiers SHALL be unique in their applicable scope and SHALL NOT differ only by letter case.

**ESS-SWD-001-NI-005** — Each component SHALL have a registered, unambiguous identifier describing its functional responsibility. The identifier SHALL NOT encode its feature membership, architectural layer, execution context or deployment location.

**ESS-SWD-001-NI-006** — Externally visible data entities SHALL use the namespace of the authoritative component; intercomponent interfaces SHALL use the namespace of their providing component regardless of declaration, storage or implementation placement. Internally scoped identifiers MAY inherit the component namespace when the scope is unambiguous.

**ESS-SWD-001-NI-007** — Data identifiers SHALL comprise a descriptive semantic name followed by a mandatory mathematical-form token, using the controlled vocabulary. Mathematical form SHALL describe engineering meaning rather than implementation container or primitive type.

**ESS-SWD-001-NI-008** — Identifiers SHALL NOT encode a semantic-role prefix, a separate engineering quantity/logical-kind classification slot, or storage, protection or retention classifications. Physical quantity terms and meaningful lifecycle, source or reference-frame qualifiers MAY appear within the descriptive name where needed to distinguish engineering meaning.

**ESS-SWD-001-NI-009** — Callable data access operations SHALL use the provider namespace, Get or Set as appropriate, and the complete semantic data name including its mathematical form. Get denotes obtaining the exposed value; Set denotes establishing it under the authorized mutation contract. Naming alone does not grant authorization.

**ESS-SWD-001-NI-010** — Read and Write operations (using the approved vocabulary spelling) SHALL be reserved for deliberate resource retrieval or storage/transfer rather than ordinary value access. A request operation SHALL be distinguished from a Set when the caller submits a proposal or requests behavior without establishing the authoritative result.

**ESS-SWD-001-NI-011** — Event identifiers SHALL use the emitting provider namespace, descriptive occurrence name and terminal event keyword. Event identifiers SHALL NOT require a data mathematical-form suffix or a flag classification. An event's payload or separate data representation follows the applicable data grammar.

**ESS-SWD-001-NI-012** — Event emission operations SHALL use the provider namespace, the emission action keyword and the complete semantic event name including the event keyword. The event keyword SHALL use the referenced Appendix A spelling Eve. The emission action uses the project-defined keyword for Emit when absent from the baseline.

**ESS-SWD-001-NI-013** — Functional component entry points SHALL use the owning component namespace followed by an action and, where necessary, a description of the functional behavior. Their identifiers SHALL NOT be qualified merely to indicate event callback status or a particular activation source.

**ESS-SWD-001-NI-014** — Other public service operations and orchestration activities SHALL use the responsible component or registered orchestration-owner namespace and a descriptive action-oriented name. An orchestration identifier MAY describe the functional sequence or rate group it coordinates, but SHALL NOT redefine the identity of the invoked component entry points.

**ESS-SWD-001-NI-015** — Intercomponent interfaces, associated data and events, orchestration and component entry points SHALL be explicitly classified and documented in the software architecture specification, using their identifiers as traceability keys. Internal component constructs SHALL be explicitly classified and documented in the software detailed design specification or equivalent records, using the full enclosing scope where needed to disambiguate identifiers.

**ESS-SWD-001-NI-016** — The governing specification SHALL document semantic role and, for data, engineering quantity or logical kind, mathematical form, applicable units/reference frame, authority and relevant contracts. Retention requirements SHALL trace to applicable system-level policy rather than be encoded as identifier classifications.

**ESS-SWD-001-NI-017** — Where implementation identifiers are constrained or transformed by external tools, languages or generated interfaces, the project SHALL retain an unambiguous traceable mapping to the governing identifier; deviations and conflicts SHALL be reviewed.

## 4. Identifier design principles

Semantic identity is distinct from role classification, storage, calibration policy, execution context, and physical representation. Parameter, Signal, State, Event and Operation are primary engineering roles; see ESS-SWA-002. A parameter can change at runtime, a signal can be buffered, and a state can be volatile or retained. Their role is determined by purpose. Authority is independent of physical write location. Names must remain meaningful when storage or scheduling mechanisms change.

## 5. Vocabulary and capitalization

Use the exact Abbreviation column specified in Section 2; for example, Mot (Motor), Ctrl (Control), Pha (Phase), Measd (Measured), Vect (Vector), Mtrx (Matrix), Eve (Event), Wr (Write). Both device driver and vehicle driver use Drvr in the Abbreviation column; the intended meaning is determined by the descriptive context and documented contract. Where a keyword's long name or description does not express the intended meaning, do not reuse it simply because its spelling is attractive. The project supplement provides missing engineering terms, including mathematical forms and action words. Do not copy numeric disambiguators from the Short Name column. Where the same abbreviation denotes multiple meanings, use descriptive context and the governing specification to distinguish them; numeric index tokens from the Abbreviation column may be used where semantically applicable. Preserve capitalization, avoid leading or repeated underscores and avoid language-reserved identifiers.

## 6. Grammatical profiles

The following metasyntax uses braces for slots, brackets for optional parts, and literal underscores for namespace separation. The braces are not part of an identifier.

| Entity | Grammar |
| --- | --- |
| Component | {DescriptiveName} |
| Externally visible data | {Authority}_{DescriptiveName}{Form} |
| Internal data | [{Authority}_]{DescriptiveName}{Form} |
| Data accessor | {Provider}_{Get or Set}{DescriptiveName}{Form} |
| Event | {Provider}_{DescriptiveName}Eve |
| Event emission | {Provider}_{EmitAction}{DescriptiveName}Eve |
| Service operation | {Provider}_{Action}[{Description}] |
| Functional entry point | {Component}_{Action}[{Description}] |
| Orchestration | {Owner}_{Action}[{Description}] |
| Internal operation | [{Component}_]{Action}[{Description}] |

The provider namespace is not a middleware prefix. Accessors include the exact data-name stem, regardless of whether authority and provider are implemented in separate artifacts. For a data-access contract the provider is the authoritative component; a service exposing a transformed or arbitrated value identifies its own distinct entity. Role, quantity, and implementation-type slots are deliberately absent.

## 7. Mathematical forms

Identify one form according to the data contract. A scalar is one value (including Boolean); a vector represents ordered coordinate components, a matrix a two-dimensional mathematical object, a sequence an ordered series, a curve a one-independent-variable characteristic, a map a multivariable characteristic, a record heterogeneous named fields, and an enumeration one of a discrete set of alternatives. Enumeration is an engineering domain distinction, not an implementation enum requirement. Additional forms may be defined by projects where needed. Use Appendix A Vect, Mtrx, Seq, Crv, Map and Rec for corresponding meanings. Scalar and enumeration tokens require project supplements when absent from the baseline. A C array can represent a vector, sequence, curve, map or matrix; the container does not determine the identifier form. An axis or set may be separately classified in a project if needed.

## 8. Data access, events and operations

Get/Set describe access semantics, not whether an accessor is blocking or atomic. Read/Wr describe intentional resource operations, such as accessing a memory service. Request (Req) submits work or a proposal; acceptance need not mean completion. Use the applicable interaction contract for permissions, failures, atomicity and freshness.

Event emission is occurrence publication. Its interface may dispatch synchronously or asynchronously; placement and delivery are architectural decisions. Do not rename a functional entry point merely because it is bound to an event; a callback is a relationship, not a functional role. Entry points should begin with the action appropriate to their behavior, for example Proc (Process), Rst (Reset), or a project-defined initialization verb. Orchestration uses a registered owner and names the sequence it coordinates, not the implementation location of each entry point.

## 9. Documentation and traceability

The architecture specification records publicly visible data and interfaces, events and entry-point/orchestration bindings. The detailed design specification records internal parameters, signals, states, helpers and algorithms. Use the exact identifier plus enclosing scope for internal constructs. The data dictionary may be distributed across these specifications; equivalent model metadata is acceptable if controlled and reviewable. System-level retention policy determines allocated retention requirements, not the spelling of an identifier. Reference ESS-SWA-001/002/003 for architectural obligations and ESS-CM-001 for controlled artifacts.

## 10. Informative examples and review

See the [motor-controller example](../../examples/motor-controller/README.md), its project vocabulary supplement, and the [templates](../../templates/README.md). The examples demonstrate ESS grammar with Appendix A Abbreviations plus explicitly declared project-only vocabulary. They are not an assertion of full AUTOSAR modeling compliance.

- [ ] Does each token match its intended Long Name/description or a controlled project supplement?
- [ ] Is the namespace the registered authority/provider/functional owner as appropriate?
- [ ] Does each data identifier end in the correct engineering form?
- [ ] Do Get/Set and emission operations preserve the underlying semantic stem?
- [ ] Are event occurrences distinct from data and entry points?
- [ ] Are role, kind, units and applicable contracts traceable in the governing specifications?
- [ ] Are retention policies referenced without embedding storage or persistence classifications?
- [ ] Are implementation mappings, scope and deviations reviewable?

See [revision history](CHANGELOG.md).
