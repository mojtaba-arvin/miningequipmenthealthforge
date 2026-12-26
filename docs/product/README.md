# MiningEquipmentHealthForge product documentation

This directory records the mining-equipment health concept, its product and safety boundaries, condition-monitoring semantics, data readiness, research references, adjacent products, provisional naming status, and open discovery questions.

## Documents

- [Product overview](overview.md) — mine-equipment problem, intended users, concept, candidate first workflow, and unvalidated business hypotheses.
- [Product scope and boundaries](scope.md) — candidate capabilities, explicit exclusions, and qualified human decision authority.
- [Condition-monitoring and evidence requirements](condition-monitoring-and-evidence.md) — asset/sensor identity, operating regime, maintenance/failure semantics, RUL, uncertainty, and leakage-safe evaluation.
- [Data readiness and access requirements](data-readiness.md) — first-party data dependencies, public benchmark limitations, access rights, and mine/OEM authorization.
- [Research and reusable references](research-landscape.md) — datasets, prognostics/condition-monitoring projects, and license/maturity caveats.
- [Competitive landscape](competitive-landscape.md) — directional comparison with Cat MineStar Health, Hexagon Mine Equipment Maintenance, and SKF.
- [Naming status](naming.md) — provisional working identity and outstanding checks.
- [Discovery questions](discovery-questions.md) — evidence required before the buyer, asset class, data, and operating model can be validated.

## Current status

MiningEquipmentHealthForge remains **DEFER**. The data research supports a conditional path for a single-mine, single-asset-class, read-only, human-reviewed evaluation only after mine/OEM authorization and lawful access to representative data and expert-confirmed maintenance/repair outcomes. No mine, pilot, data agreement, or production acceptance threshold is confirmed.

No failure-prediction accuracy, RUL accuracy, warning lead time, downtime reduction, maintenance-cost saving, customer commitment, or commercial traction is claimed. Repository existence and documentation do not authorize implementation or operational use.

## Documentation principles

- Treat mine telemetry, asset serials, component condition, oil analysis, maintenance records, failure events, production context, and equipment location as sensitive operational data.
- Preserve asset/component identity, sensor calibration, units, sample rate, timestamp, operating regime, source, and provenance.
- Distinguish sensor fault, process anomaly, degradation, oil-condition warning, work order, and confirmed failure.
- Keep asset-specific failure labels and RUL definitions explicit; do not infer them from generic public benchmarks.
- Make missing, stale, malformed, or unauthorized telemetry visible; it must not imply healthy operation.
- Validate by asset and time/run-to-failure trajectory; avoid random overlapping-window leakage.
- Show uncertainty, false-alarm burden, missed-failure severity, and warning horizon.
- Keep maintenance, safety, and equipment-control decisions with qualified mine personnel and OEM-approved procedures.
- Treat public benchmarks as bounded references, not target-mine ground truth.
- Do not introduce architecture, API, schema, provider, deployment, or implementation decisions through product documentation.
