# Motor-controller data dictionary (informative)

These 24 cases preserve the adjudicated workbook's engineering meanings; identifiers are corrected against the project vocabulary. Architecture rows are public contracts with namespace as authority/provider. Detailed design rows inherit the indicated component scope; their trace key is component::identifier (module/unit may be appended where necessary). The preceding generation is retained as a migration reference, not a valid naming exemplar.

| ID | Generation 3 (historical) | Corrected identifier | Role | Meaning | Quantity / kind; form; units/frame | Governing specification / scope | Lifecycle / temporal / validity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | MotCfg_MtrPolePairScl | MotCfg_MotPolePairScl | Parameter | Motor pole-pair count | count; scalar; dimensionless | Architecture | Configuration-valid; provider establishes; config-time |
| 02 | CurSns_PhMeasIVec | ISen_PhaIMeasdVect | Signal | Validated abc phase currents | current; vector(3); A, abc | Architecture | 10 kHz; acquisition-qualified |
| 03 | AdcDrv_PhAdcRawSeq | AdcDrvr1_PhaRawSampleSeq | Signal | Raw ADC conversion samples in rank order | ADC code; sequence; count | Architecture | 10 kHz; coherent DMA sample set |
| 04 | MotObs_RtrMechEstSpdScl | MotObsvr_RotorNMeclEstimdScl | Signal | Estimated mechanical rotor speed | rotational speed; scalar; rad/s | Architecture | 10 kHz; observer-qualified |
| 05 | CurCtl_QAxisRefIScl | ICtrl_QAxisIRefScl | Signal | Accepted q-axis current reference | current; scalar; A, q axis | Architecture | 10 kHz; accepted reference |
| 06 | QAxisIntgUScl | QAxisUIntglScl | State | PI integral voltage contribution | voltage; scalar; V, q axis | Detailed design: ICtrl | Updated at control rate; reset on disable |
| 07 | CurCtl_QAxisActPropGainScl | ICtrl_QAxisPropGainActvScl | Parameter | Active q-axis proportional gain | gain; scalar; V/A | Architecture | Activated by regulator; validated calibration |
| 08 | MotObs_SttrEstRScl | MotObsvr_StatorREstimdScl | Signal | Online resistance estimate | resistance; scalar; ohm | Architecture | Estimator-qualified |
| 09 | SttrEstPrevRScl | StatorREstimdPrevScl | State | Prior resistance estimate | resistance; scalar; ohm | Detailed design: MotObsvr | Estimator recurrence |
| 10 | MotCfg_SttrEffRScl | MotCfg_StatorREfcScl | Parameter | Effective model resistance | resistance; scalar; ohm | Architecture | Selected by configuration authority |
| 11 | TrqCtl_MtrArbReqTqScl | TqCtrl_MotTqReqArbdScl | Signal | Arbitrated motor torque request | torque; scalar; Nm | Architecture | Arbitrator only establishes final value |
| 12 | TrqCtl_MtrSpdLimTqCrv | TqCtrl_MotTqLimByNCrv | Parameter | Torque limit versus rotational speed | torque characteristic; curve; Nm vs rad/s | Architecture | Validated axis and bounds |
| 13 | PwmDrv_PhDutyCycVec | PwmDrvr1_PhaDutyCycVect | Signal | Per-phase duty command | ratio; vector(3); dimensionless | Architecture | Control-rate; constrained by modulation |
| 14 | MotSup_InvOperStEnum | MotSupv_IvtrOperModEnum | State | Authoritative inverter operating mode | mode; enumeration; dimensionless | Architecture | 100 Hz or fault-triggered |
| 15 | DiagMgr_InvOvcLatchedScl | DiagcMgr_IvtrOverIFltLtchScl | State | Latched inverter overcurrent fault | Boolean; scalar; dimensionless | Architecture | Latched until authorized reset |
| 16 | RxFrmCntrScl | RxFrmAcptdCntrScl | State | Accepted receive frame counter | count; scalar; dimensionless | Detailed design: ComMgr | Increment on accepted frame |
| 17 | ComMgr_RxPayloadSeq | ComMgr_RxPayloadSeq | Signal | Received message payload in byte order | byte data; sequence; bytes | Architecture | Receive event; length and validity contract |
| 18 | CalMgr_MtrActCalRevScl | CalMgr_MotCalActvVersIdScl | Parameter | Active calibration dataset version identifier | identifier; scalar; dimensionless | Architecture | Changes on activation |
| 19 | ThmProt_MtrThermLimTqScl | ThermProtn_MotTqLimThermScl | Signal | Thermal torque-limit proposal | torque; scalar; Nm | Architecture | 100 Hz; proposal to arbitrator |
| 20 | QAxisCommittedPropGainScl | QAxisPropGainCmtdScl | Parameter | Committed q-axis proportional gain | gain; scalar; V/A | Detailed design: CalMgr | Retention policy reference; no technology in name |
| 21 | QAxisCandPropGainScl | QAxisPropGainCandScl | Parameter | Candidate gain awaiting validation | gain; scalar; V/A | Detailed design: CalMgr | Candidate isolated from active gain |
| 22 | AdcDrv_CnvnCmplEvt | AdcDrvr1_CnvnCmplEve | Event | ADC conversion completed | occurrence; no data form | Architecture | One emitter; see execution bindings |
| 23 | DcSns_DcLinkMeasUScl | DcUSen_DcLinkUMeasdScl | Signal | Measured DC-link voltage | voltage; scalar; V | Architecture | Control-rate; acquisition-qualified |
| 24 | ObsStTransGainMat | ObsvrStTranGainMtrx | Parameter | Observer state-transition gain matrix | gain; matrix; dimension-dependent | Detailed design: MotObsvr | Activated with validated model |

## Component registry

| Identifier | Responsibility |
| --- | --- |
| MotCfg | Motor configuration |
| ISen | Electric current sensing |
| AdcDrvr1 | ADC device driver |
| MotObsvr | Motor observer |
| ICtrl | Electric current control |
| TqCtrl | Torque arbitration/control |
| PwmDrvr1 | PWM device driver |
| MotSupv | Motor supervisor |
| DiagcMgr | Diagnostic manager |
| ComMgr | Communication manager |
| CalMgr | Calibration manager |
| ThermProtn | Thermal protection |
| DcUSen | DC voltage sensing |
| CycCtrl | Cyclic orchestration owner |

Each architecture-level data contract has exactly one authority/provider. Example Get and Set names are mechanically derived by inserting Get/Set after the namespace separator; only authorized publication and consumption are exposed, not necessarily both. For example ISen_SetPhaIMeasdVect is restricted to ISen; ICtrl consumes ISen_GetPhaIMeasdVect. Physical DMA writes act for AdcDrvr1; CalMgr proposes validated calibration to ICtrl, which alone establishes the active controller gain. TqCtrl owns the resolved torque request, ThermProtn owns its proposal. No consumer writes the resolved torque directly.

Retention policy applies to committed calibration, not the spelling or storage implementation. Detailed design entries illustrate the semantic classification; concrete internal implementation, bounds, synchronization and requirement IDs are to be supplied in a real project.
