# Motor-controller project vocabulary (informative)

Baseline: AUTOSAR CP R25-11, SW-C and System Modeling Guide, document 207, Appendix A, pp. 62–116. Exact **Abbreviation** column is used, as paired with Long Name and description. This sample project supplement is proposed for review, not an ESS vocabulary extension. The standard does not reproduce the source table.

## Appendix A token audit

The following limited subset records only the tokens used in corrected identifiers; numbers indicate PDF page numbers. Long names are included for disambiguation.

| Abbreviation | Long Name / intended meaning | Page |
| --- | --- | --- |
| Acptd | Accepted | 62 |
| Actv | Active | 63 |
| Adc | ADC | 63 |
| Arbd | Arbitrated | 65 |
| Axis | Axis | 67 |
| By | By | 70 |
| Cal | Calibration | 70 |
| Cfg | Configuration | 71 |
| Cmpl | Complete | 72 |
| Cntr | Counter | 73 |
| Cnvn | Conversion | 73 |
| Com | Communication | 74 |
| Crv | Curve | 75 |
| Ctrl | Control | 76 |
| Cyc | Cycle | 76 |
| Data | Data | 76 |
| Dc | DC | 77 |
| Diagc | Diagnostic | 78 |
| Drvr | Driver (device driver) | 80 |
| Duty | Duty | 80 |
| Efc | Effective | 81 |
| Ena | Enable | 81 |
| Estimd | Estimated | 82 |
| Eve | Event | 82 |
| Fast | Fast | 84 |
| Flt | Fault | 84 |
| Frm | Frame | 85 |
| Gain | Gain | 85 |
| Get | Get | 85 |
| Group | Group | 86 |
| I | I (electric current) | 88 |
| Id | Identifier | 88 |
| Intgl | Integral | 91 |
| Ivtr | Inverter | 91 |
| Lim | Limit | 93 |
| Ltch | Latch | 94 |
| Measd | Measured | 94 |
| Mecl | Mechanical | 94 |
| Mgr | Manager | 94 |
| Mod | Mode | 95 |
| Mot | Motor | 95 |
| Mtrx | Matrix | 96 |
| N | Speed (rotational) | 96 |
| Obsvr | Observer | 97 |
| Oper | Operation | 97 |
| Over | Over | 98 |
| Pha | Phase | 99 |
| Pole | Pole | 100 |
| Posn | Position | 100 |
| Prev | Previous | 100 |
| Proc | Process | 100 |
| Prop | Proportional | 101 |
| Protn | Protection | 101 |
| Pwm | PWM | 101 |
| R | Resistance | 102 |
| Raw | Raw | 102 |
| Read | Read | 102 |
| Rec | Record | 103 |
| Ref | Reference | 103 |
| Req | Request | 103 |
| Rotor | Rotor | 104 |
| Rst | Reset | 104 |
| Run | Run | 105 |
| Rx | Receive | 105 |
| Sample | Sample | 105 |
| Sen | Sensing | 106 |
| Seq | Sequence | 106 |
| Set | Set | 106 |
| Slow | Slow | 107 |
| St | State | 109 |
| Stator | Stator | 109 |
| Therm | Thermal | 111 |
| Tq | Torque | 112 |
| Tran | Transition | 112 |
| U | Voltage | 113 |
| Upd | Update | 113 |
| Vect | Vector | 114 |
| Vers | Version | 114 |
| Wr | Write | 115 |

## Proposed project-only supplemental keywords

| Abbreviation | Long Name | Meaning and restriction |
| --- | --- | --- |
| Scl | Scalar | Single engineering value, including Boolean; form suffix |
| Enum | Enumeration | Value from discrete named alternatives; form suffix |
| Q | Quadrature | q-axis in synchronous rotating frame; used with Axis |
| Pair | Pair | Two related poles, used in motor pole-pair count |
| Supv | Supervisor | Component responsible for operational supervision |
| Payload | Payload | Message contents excluding transport framing |
| Cmtd | Committed | Accepted configuration version; no storage technology implied |
| Cand | Candidate | Proposed configuration awaiting acceptance |
| Link | Link | DC intermediate power bus link |
| Emit | Emit | Publish an event occurrence; not physical emission |
| Init | Initialize | Establish initial component behavior/state; distinct from Ini (Initial) and Inin (Initialization) |

The example selects Eve and Wr to realize the previously discussed event and write semantics, rather than introducing competing Evt or Write spellings. Vect and Mtrx replace Vec and Mat (Mat means Mathematical). Drvr is the Abbreviation for device driver (Short Name Drvr1); the same abbreviation also denotes a vehicle driver. Component responsibility resolves the meaning. R25-11 Appendix A is used as a vocabulary baseline only; the ESS grammar is not the full AUTOSAR naming convention.
