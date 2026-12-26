# Product scope and boundaries

## Product boundary

MiningEquipmentHealthForge is a proposed mining-equipment condition-intelligence and maintenance decision-support capability. It focuses on asset/component degradation and failure-risk evidence, not on owning every mine operations workflow or taking control of equipment.

## Candidate capabilities

The following are discovery-level capabilities, not implementation commitments:

- **Asset and component context:** organize mine/site, asset class, OEM/model, serial or tokenized asset ID, component/subassembly, installation/removal, overhaul, and rebuild history.
- **Condition-data context:** preserve authorized vibration, temperature, pressure, oil analysis, electrical current, operating hours, load, speed, payload, duty cycle, and environmental context.
- **Data-quality visibility:** identify missing, stale, malformed, miscalibrated, duplicated, or out-of-range observations.
- **Anomaly and degradation evidence:** compare signals with asset/component baselines and operating regimes, with explicit limitations.
- **Failure-risk decision support:** present horizon-specific evidence only when the outcome labels, asset population, and calibration support it.
- **Maintenance planning support:** help qualified personnel prioritize inspection and review; do not execute maintenance.
- **Outcome reconciliation:** compare warnings with inspections, work orders, confirmed failure, component replacement, repair, return-to-service, and recurrence.
- **Evidence and audit:** retain source, timestamp, sensor metadata, model/rule version, reviewer, and adjudication.

## Conditional and deferred capabilities

These areas require further evidence and approval:
- Remaining-useful-life estimation.
- Multi-asset or cross-mine model transfer.
- Cost-sensitive maintenance optimization using mine-approved cost assumptions.
- Predictive spare-parts and maintenance-capacity planning.
- Cross-customer benchmarking or pooled model training.
- Edge/offline or continuous monitoring.
- Any safety or environmental use case.

No conditional capability is authorized by this documentation.

## Explicit exclusions

- Generic IoT device management or a general-purpose telemetry platform.
- Mine fleet dispatch, route optimization, payload control, or production scheduling.
- Autonomous equipment stop/start/derate/dispatch, PLC commands, machine control, or bypass of OEM protections.
- Autonomous maintenance execution or work-order approval.
- Safety certification, safety case, emergency response, or safety-critical machine action.
- Replacing OEM diagnostics, approved maintenance manuals, CMMS/EAM, or the mine's asset-management system of record.
- Treating sensor alarms, oil-condition warnings, anomalies, work orders, and confirmed failures as the same event.
- Claiming a calibrated failure probability or RUL without a defensible horizon, population, labels, calibration, and uncertainty.
- Applying bearing, road-truck, aircraft, manufacturing, or synthetic benchmark performance directly to mining equipment.

## Human authority and approval

Qualified mine maintenance/reliability personnel and relevant OEM authorities retain control over:
- Asset/component identity and criticality.
- Sensor selection, installation, calibration, sample rate, and operating limits.
- Failure-mode taxonomy, inspection criteria, and confirmed failure labels.
- Maintenance interval, inspection, repair, component replacement, and return-to-service.
- Any safety-relevant interpretation or operational action.

The product may present evidence and prioritization. It does not authorize maintenance, stop or derate a machine, change a control system, or override an OEM/site procedure.

## Data and trust boundaries

- Mine and OEM authorization is required for telemetry, sensor maps, oil-analysis results, CMMS/EAM, maintenance history, and operating context.
- Asset serials, component failures, maintenance costs, operating regimes, production rates, and equipment location are commercially and operationally sensitive.
- Use tenant/site isolation, least privilege, encryption, audit, retention/deletion, and approved hosting/data-residency boundaries.
- Public datasets do not grant rights to access a private mine or infer its operating state.
- Any safety-relevant use requires separate HSE authority, domain evidence, and explicit validation.

## Product status

The product remains **DEFER**. Repository existence and documentation do not authorize implementation, live telemetry processing, model training, or operational use.
