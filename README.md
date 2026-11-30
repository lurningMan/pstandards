# PStandards — Embedded Engineering Standards

> **Entry point for humans and AI agents.** This repository contains technology-independent engineering standards, explanatory examples, templates, and optional tool-specific implementation guides.

## Start here

1. Read this file to understand the repository conventions.
2. Browse `standards/` for normative engineering requirements. Each standard lives in `standards/<STANDARD-ID>/STANDARD.md`.
3. Read the relevant standard's `README.md` for its purpose and navigation; consult `CHANGELOG.md` for revisions.
4. Browse `examples/` for illustrative applications of the standards; examples are **not normative**.
5. Browse `templates/` for reusable project artifacts, including configuration-management plans.
6. Browse `guides/` for implementation-specific practices. Guides explain how to meet standards using particular tools; they do **not** redefine requirements.

## Standards register

| ID | Title | Purpose |
| --- | --- | --- |
| ESS-SWA-001 | Software Functional Composition | Units, modules, components, features, ownership, interfaces, cohesion, and coupling |
| ESS-SWA-002 | Data and Interface Design Patterns | Data ownership, storage, access, exchange, execution, and pattern selection |
| ESS-SWA-003 | Software Execution Architecture | Execution activities, activation, scheduling, orchestration, synchronization, timing, and supervision |
| ESS-SWD-001 | Software Naming and Identifier Conventions | Semantic names, controlled vocabulary, namespaces, mathematical forms and traceability |
| ESS-CM-001 | Engineering Configuration and Baseline Management | Configuration items, development streams, revisions, change integration, baselines, and qualification |

Standards are being developed as **Draft for Review**; consult each standard's version and changelog. A draft is not an approved organizational policy.

The [temporary roadmap](ROADMAP.md) records tentative future topics; it is not normative.

## Repository map

```text
/
├── README.md                      # This entry point and asset naming rules
├── ROADMAP.md                    # Temporary, nonnormative topic plan
├── .gitignore
├── standards/
│   └── <STANDARD-ID>/
│       ├── README.md              # Summary, status, and navigation
│       ├── STANDARD.md            # Normative document and informative rationale
│       └── CHANGELOG.md           # Document revision history
├── examples/                      # Informative worked examples
├── templates/                     # Reusable project documents
└── guides/                        # Tool- and environment-specific procedures
```

Directories appear as material is authored; Git does not track empty directories.

## Asset identity and naming

- **Standard ID:** `ESS-<DOMAIN>-<NNN>`, with uppercase domain code and three-digit sequence, e.g. `ESS-SWA-001` or `ESS-CM-001`. IDs are stable even when titles or paths evolve.
- **Requirement ID:** `<STANDARD-ID>-<LOCAL-ID>` where local IDs are stable and uniquely numbered within the standard (e.g. `ESS-CM-001-CM-012`). Cross-references should use the full ID. Do not silently reuse retired IDs.
- **Document versions:** semantic-style `MAJOR.MINOR.PATCH` values, beginning at `0.1.0` for drafts. The document header and changelog must agree. Git revisions and document versions serve different purposes.
- **Standard filenames:** `STANDARD.md`, `README.md`, `CHANGELOG.md` within the directory named by the standard ID.
- **Other assets:** descriptive lowercase kebab-case filenames, with `.md` for prose and language-appropriate extensions for examples and schemas.
- **References:** use relative links for navigation and stable IDs for architectural and normative traceability.

## Interpretation and authority

- **SHALL:** mandatory requirement for conformance.
- **SHOULD:** recommended practice; deviations merit rationale.
- **MAY:** permitted option.
- Clearly distinguish **normative requirements** from informative rationale, examples, and open questions.
- A project-specific plan selects permitted approaches and documents applicability; a tool-specific guide provides implementation steps.
- **Repository layout, Git branching, and file formats are not themselves mandated by ESS-CM-001.** Configuration-management principles are independent of storage and tooling.

## Contribution workflow

Propose substantive changes on a review branch and submit a pull request. Preserve requirement identifiers, update the affected document version and changelog when revising published drafts, and check cross-standard references. Do not treat examples as normative rules. Avoid introducing requirements by implication in a guide.

## Guidance for AI assistants

- Read the repository README first, then the relevant `STANDARD.md` and its `CHANGELOG.md`.
- Use the standards register to locate governing documents; search by stable standard/requirement IDs when names change.
- Do not invent missing standards, requirements, approvals, or baseline status.
- Keep normative and informative content distinguishable; flag unresolved decisions instead of assuming them.
- Preserve consistency across ESS-SWA-001, ESS-SWA-002, ESS-SWA-003, ESS-SWD-001, and ESS-CM-001 when changing shared concepts.
- Prefer reviewable changes and explain the rationale for new or altered SHALL statements.
