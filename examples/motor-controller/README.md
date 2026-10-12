# Motor controller — cross-standard worked example

**Status:** Illustrative outline; not normative.

This example will apply the standards to an STM32-based motor controller with a fast control ISR, supervisory task, rotor-position provider, inverter output, fault management, and asynchronous telemetry.

## Architecture

- **ESS-SWA-001:** identify FOC and supervisory modules; define component ownership, interfaces, and feature participation.
- **ESS-SWA-002:** use encapsulated FOC state (P1), shared rotor-position snapshot contract (P2), enable service (P5), and fault/telemetry messaging (P6).
- **ESS-CM-001:** establish independently identifiable component and torque-control feature engineering configurations; tie integration and qualification evidence to selected versions and hardware revision.

## Intended follow-up

Add complete example requirements, interface headers, configuration diagrams, and illustrative qualification traceability after the standards' initial review.

## Execution architecture (ESS-SWA-003)

The fast ISR, 100 Hz supervisory task, and event-driven network task are execution contexts, not functional components. One context can execute activities from multiple components. Centralized control-chain coordination or distributed event-driven orchestration can both conform when activation ownership, ordering, timing, and handoff semantics are explicit.
