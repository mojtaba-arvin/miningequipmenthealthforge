# Condition-monitoring and evidence requirements

## Purpose

This document records domain-level condition-monitoring semantics and evaluation requirements. It is not a data schema, sensor specification, API, model design, architecture, or approved maintenance procedure.

## Asset and component identity

Every observation and outcome must be attributable to:
- Mine/site/plant and operating area.
- Asset class, OEM, model, serial or tokenized asset ID.
- Component/subassembly, component position, and parent asset.
- Installation/removal dates, overhaul/rebuild history, and relevant configuration.
- Sensor ID, sensor type, mounting location/orientation, and calibration.
- Source system, gateway, acquisition identity, and tenant/site authorization.

Asset identity must remain stable across telemetry, inspection, oil sample, maintenance work order, component replacement, failure confirmation, and return-to-service. A component replacement or overhaul may reset a degradation trajectory; it must not be silently joined to the previous component life.

## Sensor and operating-context semantics

Preserve each modality separately with its units and sampling semantics:
- Vibration waveform or derived features.
- Temperature.
- Pressure.
- Oil analysis and laboratory measurements.
- Electrical current or power.
- Operating hours, start/stop/idle, RPM, speed, payload/load, duty cycle, and cycle context.
- Ambient temperature, dust, altitude, route/road gradient, material/ore type, and other operating context where lawful and relevant.

For each sensor, preserve:
- Sensor type and mounting/orientation.
- Calibration and calibration date.
- Units, range, sample rate, firmware, acquisition gateway, and clock source.
- Missing/stale/out-of-range/quality state.
- Raw versus derived values and any feature-extraction version.

Do not mix modalities or infer units, sample rate, sensor position, or calibration from column names or typical industry practice. A missing feed is not a healthy reading.

## Oil-analysis semantics

An oil sample must preserve:
- Sample ID and draw date/time.
- Asset and component identity.
- Oil type, age, hours since oil change, top-up history, and operating hours.
- Laboratory method, detection limit, units, and sample handling.
- Wear metals, contaminants, viscosity, oxidation, and other reported properties.
- Source report, lab, reviewer, and maintenance decision.

Sample date is not automatically the failure date. An oil-condition category is not a confirmed component failure. Preserve source labels and their definitions rather than silently converting them into failure events.

## Maintenance and failure-event semantics

Keep these states distinct:
- Sensor fault or data-quality fault.
- Process/operating anomaly.
- Condition warning or oil-analysis warning.
- Suspected degradation.
- Inspection finding.
- Maintenance recommendation.
- Work order opened/approved/started/completed.
- Component removed/replaced.
- Failure confirmed/not confirmed.
- Repair completed and asset returned to service.
- Repeat failure or recurrence.
- Downtime start/end and operational impact.

For a failure/repair event, preserve work-order ID, event time, report time, failure start/end, component, failure mode/mechanism, severity, confirmation status, detection source, technician/domain adjudication, repair action, parts, cost, return-to-service, and recurrence.

A work order is not automatically a confirmed failure. A sensor alarm is not automatically a maintenance action. A maintenance action is not automatically evidence that the prediction was correct.

## Remaining useful life and prediction semantics

Any future RUL output must define:
- Asset/component population and operating regime.
- Prediction origin/time and available information at that time.
- Failure endpoint and target horizon.
- Censoring, competing risks, maintenance-induced reset, and component replacement.
- Whether the target is time to functional failure, time to maintenance, time to threshold, or another explicitly named event.
- Uncertainty interval and conditions under which the estimate is invalid.

Do not emit an RUL number when the failure endpoint, censoring, component life, or required history is unknown. A score is not a calibrated probability unless calibration is demonstrated for the relevant asset class, component, horizon, and population.

## Provenance and freshness

Preserve source system, source record ID, acquisition/event timestamps, ingestion time, source version, units, transformation/feature version, quality state, authorization scope, and checksum where applicable.

Show data freshness and missing coverage. Stale telemetry, clock drift, sensor replacement, calibration changes, firmware changes, and operating-regime shifts can invalidate a baseline or warning.

## Evaluation and leakage controls

Evaluation must be grouped by entire asset and time/run-to-failure trajectory where possible. For transfer claims, hold out mine/site, OEM/model, and component families. Do not randomly split overlapping windows from the same asset or maintenance episode across train and test.

Report metrics appropriate to the task:
- **Anomaly detection:** false alarms per asset-week, event-level recall, detection lead time, alarm duration, and operator acceptance.
- **Failure prediction:** event-based precision/recall, PR-AUC, calibration, horizon-specific recall, false-negative severity, and warning lead time.
- **RUL:** MAE/RMSE with censoring-aware analysis, error by asset/component/operating regime, and uncertainty coverage.
- **Operational outcomes:** unplanned downtime, availability, maintenance cost, repeat failures, spare-parts consumption, production loss, and safety consequences measured prospectively against a defensible baseline.

Do not treat headline accuracy from random-window splits as evidence of future-event prediction. Do not compare model metrics across datasets with different labels, populations, horizons, or operating conditions without qualification.

## Cost-sensitive prioritization

Inspection and maintenance prioritization must use mine-approved assumptions for inspection cost, false alarm, missed failure, downtime, parts, labor, production loss, and maintenance capacity. No generic cost matrix or assumed financial threshold is selected here.

## Safety and operational boundary

A model or warning may support review; it must not autonomously stop, start, derate, dispatch, or control equipment. It must not bypass OEM/PLC protections or extend operation beyond approved engineering limits. Qualified mine maintenance, reliability, OEM, and HSE authorities retain decision control.
