# Temporary engineering standards roadmap

> **Planning note, not a standard.** Tentative names, identifiers, sequence, and scope may change. Remove this file when planning has been migrated into the standards themselves or a durable project-management system. No entry below creates a requirement.

| Tentative ID | Topic | Status / notes |
| --- | --- | --- |
| ESS-SWA-001 | Software Functional Composition | Existing |
| ESS-SWA-002 | Data and Interface Design Patterns | Existing |
| ESS-SWA-003 | Software Execution Architecture | Existing draft; bare metal, RTOS, scheduling, orchestration, concurrency, timing |
| ESS-SWA-004 | Software State and Lifecycle Architecture | Proposed; operating modes, state machines, transitions, startup and recovery |
| ESS-SWA-005 | Fault Management and Diagnostic Architecture | Proposed; fault detection, qualification, reaction, propagation, supervision |
| ESS-SWA-006 | Software Resource and Memory Architecture | Proposed; memory, stack/heap, CPU budgets, peripheral ownership, protection |
| ESS-SWA-007 | Software Deployment and Distribution Architecture | Proposed; cores, processors, nodes, allocation, distributed execution |
| ESS-SWD-001 | Software Naming and Identifier Conventions | Draft for review; coordinated architecture amendments |
| ESS-CM-001 | Engineering Configuration and Baseline Management | Existing |

## Cross-cutting topics to develop in tandem

- **Temporal contracts and schedulability:** part of SWA-003 initially; coordinate with interface and verification work.
- **Concurrency and synchronization:** SWA-003 execution mechanisms with SWA-002 interaction contracts.
- **Initialization and readiness:** execution dependencies in SWA-003; operational state policy in proposed SWA-004.
- **Fault response timing:** SWA-003 monitoring/dispatch; proposed SWA-005 diagnostic policy.
- **Resource allocation:** basic context-to-processor mapping in SWA-003; deeper ownership and deployment in proposed SWA-006/007.
- **Architecture verification and traceability:** possible future topic; decide whether a dedicated standard is warranted after reviewing existing standards.

## Near-term review sequence

1. Review SWD-001 and coordinated amendments to SWA-001/002/003.
2. Verify the worked example and project dictionary/vocabulary approach.
3. Develop SWA-004 state/lifecycle concepts, then SWA-005 fault management.
4. Revisit resource/deployment standards and any gaps identified by worked examples.
