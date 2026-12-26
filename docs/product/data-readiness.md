# Data readiness and access requirements

## Current readiness

**Portfolio status: DEFER.** The data research supports a **conditional** path for a single-mine, single-asset-class, read-only, human-reviewed evaluation using mine/OEM-authorized oil analysis and/or condition telemetry joined to expert-confirmed maintenance/repair outcomes.

No mine operator, pilot owner, asset owner, customer dataset, provider agreement, seller/OEM credential, or sample access has been supplied or tested. Confidence in public source mapping is higher than confidence in actual target-market availability.

## Primary first-party data path

A credible evaluation requires an authorized, joined set of:
- Mine/site, asset, component, OEM/model, serial or tokenized asset identity.
- Sensor inventory, sensor location/orientation, calibration, units, range, sample rate, firmware, gateway, and clock source.
- Raw or derived vibration, temperature, pressure, oil analysis, electrical current, and relevant operating context.
- Payload/load, speed, RPM, duty cycle, cycle/haul route, road gradient, material/ore type, ambient conditions, dust, altitude, and shift context where lawful and necessary.
- Operating hours, start/stop/idle, planned maintenance, inspections, alarms, derates, and production state.
- CMMS/EAM work orders, failure start/end, component/failure mode, severity, confirmation, technician adjudication, repair, parts, cost, downtime, return-to-service, and recurrence.
- Oil sample ID, draw date/time, oil age, hours since change, top-up, lab method, detection limit, units, and maintenance decision.

The mine and OEM systems of record remain authoritative. A telemetry stream, paper report, public benchmark, or model output is not a substitute for confirmed maintenance and failure records.

## Four access gates

| Gate | Current status | Evidence required |
|---|---|---|
| Discoverability | UNKNOWN | Named mine operator, asset owner, maintenance/reliability owner, and source systems |
| Technical accessibility | UNKNOWN | Authorized read-only export/API and representative sample with stable IDs and timestamps |
| Legal/contractual permission | AGREEMENT REQUIRED | Mine/OEM authorization, data-use terms, privacy/security review, and any required DUA/DPA |
| Operational sustainability | UNKNOWN | Refresh cadence, source owner, support/SLA, quality controls, and failure/recovery responsibility |

## Mining-specific evidence

| Source | Published evidence | Access and rights | What it can and cannot prove |
|---|---|---|---|
| Chadormalu haul-truck oil-analysis study (2020–2023) | Real mine oil samples; paper reports 2,950 samples/27 attributes and later 2,881 modelling records/eight features | Article is CC BY 4.0, but underlying mine records are available from the corresponding author on reasonable request; no sample or dataset-specific commercial grant was obtained | Strong local oil-condition triage lead; count discrepancy is unresolved; not a public continuous sensor/RUL dataset; published cross-validation does not establish future-event lead time or cross-truck/site generalization |
| Soma Open Pit Mine thesis (2021–2022) | 16,027 breakdown/maintenance records across seven machinery categories; separate oil analyses for 64 trucks | Thesis is readable; underlying mine records have no open download or verified commercial reuse grant | Useful maintenance-event schema lead; thesis says direct sensor measurements were not available for its breakdown/production modelling |
| Mining haul-truck/excavator TCN-Attention study (2026) | One open-pit copper mine, 7 haul trucks and 5 excavators over 18 months; 73,840 operating hours, 847 fault events, 48,120 windows; 1 kHz vibration and 10 Hz other channels | Article is CC BY 4.0; processed features/labels/RUL are in supplementary material, while raw vibration is request-only/proprietary | Closest mining-specific processed telemetry reference; one mine/12 machines; reported scores are not transferable acceptance thresholds |
| UConn Field Machine Monitoring Dataset | 50 industrial assets and more than 70 machine-years; seven-band vibration RMS; sampling from one minute to hourly; largely unlabeled | Dataset ZIP is published; separate LICENSE.txt was not inspected and Grace Technologies rights remain unclear | Real field-monitoring analogue for anomaly/drift; not mining and has no comprehensive failure labels |
| Digital Mine/OpenEgiz source inventory | Reports no open haul-truck/excavator telemetry dataset with a suitable license; lists adjacent process, methane, drilling, crusher, and simulation sources | Source-specific terms vary; research-only MWD data and restricted data must not be used commercially without permission | Useful source inventory; adjacent tasks are not haul-truck failure/RUL ground truth |

## Other public benchmarks and their limits

| Source | Appropriate use | What it cannot prove |
|---|---|---|
| [NASA Prognostics Data Repository](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/) and C-MAPSS/IMS | Prognostics methods, run-to-failure processing, bearing/turbofan evaluation | Mine haul-truck, shovel, excavator, or component-specific failure performance |
| [PHM Society Data Challenges](https://phmsociety.org/competition/) | Method and benchmark comparison under each challenge's terms | Mine-specific asset population, labels, or commercial data rights |
| [NREL FleetREDI](https://www.nrel.gov/transportation/fleettest.html) | Fleet/vehicle operating-context methods | Mining duty cycles and component failure ground truth |
| SCANIA Component X / APS | Cost-sensitive heavy-truck maintenance method reference | Mine haul-truck duty cycle, mine component taxonomy, or OEM-specific failure behavior |
| NASA IMS / CWRU / PRONOSTIA bearing data | Narrow component-level vibration feature and RUL methods | Whole-fleet mining reliability or transfer to hydraulic/electrical systems |
| [OpenMines simulator](https://github.com/370025263/openmines) | Synthetic haulage/dispatch context for engineering tests | Observed maintenance/failure truth or real-world failure probability |

Brazilian flotation-process data, methane time series, drilling MWD records, and laboratory jaw-crusher vibration/current data are adjacent process/safety/drilling/sensor modalities. They must not be relabeled as mining-equipment failures. Research-only and non-commercial dataset terms are hard gates.

## Evidence not obtained

The research did not download raw or restricted datasets, contact authors/providers, obtain a mine sample, test OEM credentials, connect a sensor/PLC, accept paid API terms, or run a field pilot. No raw or restricted data should be committed to this repository. No failure model was trained and no hardware was connected.

## Data rights, privacy, and security gates

Before any real data access:
1. Obtain written mine and, where applicable, OEM authorization for the exact assets, sensors, operating fields, maintenance records, and purpose.
2. Confirm whether the mine or OEM permits collection, storage, analytics, derivative metrics, support-provider processing, commercial use, and cross-border hosting.
3. Identify the data controller and lawful basis; document DUA/DPA, retention, deletion, correction, and revocation obligations.
4. Classify asset serials, component failures, maintenance costs, production rates, equipment location, operator/shift context, and site configuration as sensitive.
5. Enforce tenant/site isolation, least privilege, encryption, audit, approved hosting/data residency, and incident response.
6. Separate worker/operator personal data from machine condition data; include operator context only when necessary and lawful.
7. Preserve third-party dataset licenses separately from the license of any code that downloads or processes them.

## Conditional acceptance path

A narrow read-only evaluation may be considered only after one mine selects one asset class and provides a representative, authorized sample with routine and edge cases, stable asset/component IDs, sensor metadata, timestamps, operating context, and expert-confirmed maintenance/repair outcomes.

The evaluation must include missing, stale, duplicated, malformed, sensor-fault, normal, anomaly, suspected-degradation, and confirmed-failure cases, plus a correction/adjudication path. Hold out assets and time/run-to-failure trajectories; do not randomly split overlapping windows. A qualified mine reliability/maintenance owner must approve labels and metrics before any performance claim.

Synthetic fixtures can test parsing, unit handling, missingness, provenance, and evaluation code. They cannot establish mine-specific performance, commercial rights, customer fit, or safety.
