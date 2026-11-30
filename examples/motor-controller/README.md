# Motor controller — cross-standard worked example

**Status:** Illustrative design, not normative or production-qualified.

An embedded motor controller uses a fast control ISR, supervisory task, observer, inverter output, diagnostics and asynchronous telemetry. [Component and data dictionary](data-dictionary.md) covers the 24 adjudicated taxonomy cases. [Interface and execution dictionary](interface-and-execution.md) shows contracts and orchestration. [Project vocabulary supplement and audit](project-vocabulary.md) identifies the source of every identifier token.

- ESS-SWA-001: component ownership and feature participation are separate. Torque control and diagnostics may both use the observer.
- ESS-SWA-002: P1 encapsulated control state, P2 provider-owned acquisition and observer storage, P3 centralized telemetry, P4 centralized data with component behavior, P5 service requests, P6 event notification. Review interface placement per contract; no universal middleware implementation is required.
- ESS-SWA-003: 10 kHz ADC/control activity, 100 Hz supervision and event-driven communications are contexts/activations rather than component identities. Timing and concurrency values below are illustrative assumptions, not demonstrated feasibility.
- ESS-SWD-001: identifier grammar and exact R25-11 Abbreviation tokens, plus project-only additions; roles and quantities reside in specifications.
- ESS-CM-001: baseline the dictionaries, vocabulary, architecture and implementation together with qualification evidence.

Illustrative system policy: committed calibration survives the specified power-cycle condition; candidate and active values have separately specified lifecycle semantics. The retention technology remains a design choice. Actual retention duration, integrity/recovery requirements, timing bounds and safety verification must be supplied by a real project.
