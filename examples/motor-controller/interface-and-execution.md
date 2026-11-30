# Interface and execution dictionary (informative)

This example uses provider storage for acquisition and centralized middleware for the phase-current exchange. Both remain reviewable choices. The interface provider namespace is unchanged if implementation location changes. The table is a contract illustration, not runnable code.

| Interface identifier | Provider | Meaning / role | Authorized caller | Implementation owner / pattern | Interaction semantics |
| --- | --- | --- | --- | --- | --- |
| ISen_GetPhaIMeasdVect | ISen | Operation; obtain current vector | ICtrl | Middleware / P3 | Coherent latest value, status if invalid; bounded nonblocking |
| ISen_SetPhaIMeasdVect | ISen | Operation; publish current vector | ISen | Middleware / P3 | Single authority; atomic snapshot publication |
| AdcDrvr1_GetPhaRawSampleSeq | AdcDrvr1 | Operation; obtain raw samples | ISen | Provider / P2 | Coherent conversion set; no new acquisition implied |
| AdcDrvr1_EmitCnvnCmplEve | AdcDrvr1 | Operation; emit conversion occurrence | AdcDrvr1 | Event router / P6 | Bind to CycCtrl_RunFastGroup; no payload in this example |
| MotObsvr_GetRotorPosnRec | MotObsvr | Operation; obtain rotor-position record | ICtrl | Provider / P2 | Coherent angle, rotational speed, validity and timestamp; report invalid/stale status |
| MotSupv_ReqMotEna | MotSupv | Operation; request motor enable | Authorized supervisory client | Provider / P5 | Acceptance separate from achieved state |
| TqCtrl_ReqMotTq | TqCtrl | Operation; submit requested torque | Authorized requesting component | Provider / P5 | Proposal only; validation and arbitration |
| TqCtrl_GetMotTqReqArbdScl | TqCtrl | Operation; obtain arbitrated request | ICtrl | Provider / P2 | Latest resolved value |
| CalMgr_ReadCalDataRec | CalMgr | Operation; explicit calibration resource retrieval | Authorized commissioning client | Provider / P5 | Failure and completion specified by resource service |
| CalMgr_WrCalDataRec | CalMgr | Operation; explicit calibration resource write | Authorized commissioning client | Provider / P5 | Validates and commits under system retention policy; completion distinct from acceptance |

Supplementary data entities: MotObsvr_RotorPosnRec (Signal, record of angle in rad, rotational speed in rad/s, validity and sample time); CalMgr_CalDataRec (Parameter, record of calibration values with version and integrity semantics). Both are architecture-level contracts. Data role and engineering classification belong to the dictionary rather than to the names.

## Activation bindings

| Identifier | Owner | Role / purpose | Activation | Dispatch and context | Order and constraints |
| --- | --- | --- | --- | --- | --- |
| AdcDrvr1_ProcCnvn | AdcDrvr1 | Operation; finalize coherent conversion data | DMA/ADC completion | ISR | Publish raw set, then emit occurrence |
| ISen_ProcCnvn | ISen | Operation; convert ADC samples to phase currents | Fast sequence released by AdcDrvr1_CnvnCmplEve | CycCtrl/control ISR | Get raw set, validate and publish vector |
| MotObsvr_UpdRotorPosn | MotObsvr | Operation; update rotor estimate | Fast sequence | CycCtrl/control ISR | After acquisition, before current control |
| ICtrl_ProcICtrl | ICtrl | Operation; execute current regulation | Fast sequence associated with conversion completion | CycCtrl/control ISR | After ISen and observer updates; consume valid snapshots |
| ICtrl_RstIntgl | ICtrl | Operation; reset integrator | Disable transition | Supervisory dispatch with synchronized handoff | Serialize with integrator update |
| ICtrl_Init | ICtrl | Operation; initialize current control | Startup | Startup orchestrator | Before fast activation |
| CycCtrl_RunFastGroup | CycCtrl | Operation; coordinate fast chain | AdcDrvr1_CnvnCmplEve / nominal 10 kHz | Event router/control ISR | ISen, observer, controller, PWM update in order |
| CycCtrl_RunSlowGroup | CycCtrl | Operation; coordinate supervision | Periodic 100 Hz | Supervisory task | Thermal proposal, arbitration, diagnostics |
| PwmDrvr1_UpdPwm | PwmDrvr1 | Operation; apply duty command | Fast sequence | Control ISR | After control; observe safe output state |

The fast chain can alternatively be implemented via distributed event bindings, with the same functional entry points. In the selected configuration the event router invokes the fast orchestrator rather than directly invoking each consumer. Select one binding configuration to avoid duplicate executions. The example's selected route is emission → CycCtrl_RunFastGroup → ISen_ProcCnvn → MotObsvr_UpdRotorPosn → ICtrl_ProcICtrl → PwmDrvr1_UpdPwm. Do not simultaneously bind the direct fan-out alternative. For illustration the fast deadline is 100 µs from conversion completion to PWM update; overrun invalidates the cycle and escalates under the project's fault policy. Actual worst-case execution demand, coherence mechanisms, event loss behavior and safe reaction require project evidence. The supervisor reset uses an authorized serialized handoff, not a concurrent direct write. Callback status is not a naming qualifier.

See [data dictionary](data-dictionary.md) and [vocabulary](project-vocabulary.md).
