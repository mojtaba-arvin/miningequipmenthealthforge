# Research and reusable references

## Research status

The existing research inspected mining-specific prototypes, heavy-truck predictive-maintenance pipelines, prognostics frameworks, signal-processing projects, and public dataset sources. The summary below preserves their observed fit, license, maturity, and limitations. It is a research map, not an architecture selection, procurement recommendation, or approval to adopt code.

Before reuse, recheck the exact repository revision/release, license file, dependency licenses, security advisories, maintenance, build/test state, and commercial distribution obligations. Dataset licenses remain separate from software licenses.

## Open-source and codebase candidates

| Project | License recorded in research | Relevant capability | Maturity and limitation |
|---|---|---|---|
| [Heavy-truck predictive-maintenance pipeline](https://github.com/Rxyxs/heavy-truck-predictive-maintenance) | MIT | End-to-end maintenance decision pipeline using SCANIA Component X, APS, NASA C-MAPSS, and MetroPT-3; cost-sensitive decisions, time-to-event/survival, RUL, calibration, API, Docker, tests, and CI | Strong licensed method reference, but truck data are road fleets, not mine haul trucks. The inspected benchmark model missed about four in ten failing trucks under its own cost matrix; do not infer mine safety or performance |
| [Mining equipment monitoring and failure-prediction prototype](https://github.com/krmnlhmza/AI-Powered-Mining-Equipment-Monitoring-and-Failure-Prediction-System) | No root LICENSE or SPDX declaration found | Modbus TCP, OPC-UA, MQTT adapters, simulated digital twin, anomaly detection, LSTM RUL, and monitoring workflow | Closest mine-specific prototype, but generated simulation drives its headline claims, no conventional tests directory was found, and public visibility grants no code-reuse permission |
| [NASA ProgPy](https://github.com/nasa/progpy) | NASA-1.3; OSI-approved but with specific redistribution/modification and notice obligations | Physics-based component prognostics, state estimation, prediction, uncertainty propagation, and example pump models | Method/framework reference; not a mine telemetry adapter or ready-made haul-truck model; license compatibility requires review |
| [Bearing RUL pipeline](https://github.com/hibatallahchmicha/bearing-rul-pipeline) | No project LICENSE or SPDX declaration found | 20 kHz bearing vibration, FFT/envelope features, health index, RUL, cost-sensitive alarms, leave-one-bearing-out evaluation, and claimed 84 tests | Signal-processing and evaluation reference only; bearing assumptions do not transfer to every mining component; no code reuse without permission |
| [Mining telemetry pipeline](https://github.com/panwarnalini-hub/mining-telemetry-pipeline) | MIT | Synthetic fleet data, Bronze/Silver/Gold ingestion, data-quality quarantine, fleet KPIs, health scores, and alerts | Synthetic 10-unit/30-day example, Databricks/Delta coupling, and no tests directory found; not field evidence |
| [Mining predictive-maintenance demo](https://github.com/FlavioColtellacci/Mining-Predictive-Maintenance) | MIT | Synthetic truck-fleet schema, failure/maintenance tables, and dashboard vocabulary | Notebook generates the data; reported README and notebook scale differ; no tests directory found; schema/dashboard reference only |
| [OpenMines](https://github.com/370025263/openmines) | MIT | Open-pit truck-dispatch simulator and configurable synthetic haulage context | Simulation reference only; any synthetic maintenance/failure mechanism must be explicitly authored and is not observed failure truth |

No inspected candidate is a turnkey, validated mining-equipment predictive-maintenance product. A missing or conflicting license is a hard stop for code reuse. No code, model, framework, or platform is selected by this document.

## Public datasets and evidence sources

- **Chadormalu haul-truck oil analysis:** the 2026 paper reports real mine oil samples and maintenance-derived health categories. The article is CC BY 4.0, but underlying data are request-only. The paper reports 2,950 samples in one section and 2,881 modelling records in another; the discrepancy needs a data dictionary and count reconciliation. Its five-fold evaluation does not establish asset/time-grouped future-event prediction or RUL.
- **Soma Open Pit Mine thesis:** describes 16,027 breakdown/maintenance records across seven machinery categories and separate oil analyses for 64 trucks. It is a schema/access lead, not an open commercial dataset; the thesis states direct sensor measurements were unavailable for its breakdown/production modelling.
- **Mining haul-truck/excavator TCN-Attention study:** reports 12 machines at one mine over 18 months, 73,840 operating hours, 847 faults, and processed sensor features/labels/RUL in supplementary material. Raw vibration is request-only/proprietary. The supplement is one-mine evidence, not external validation.
- **UConn Field Machine Monitoring:** more than 70 machine-years across 50 industrial assets, mostly unlabeled seven-band vibration RMS. The separate dataset LICENSE.txt and third-party rights were not verified; it is not mining equipment.
- **OpenEgiz Digital Mine inventory:** reports no open haul-truck/excavator telemetry dataset with a suitable license. Flotation, methane, drilling MWD, crusher laboratory signals, and dispatch simulators are adjacent tasks, not component-failure ground truth.
- **NASA, PHM Society, SCANIA, MetroPT-3, and bearing datasets:** method references for prognostics, signal processing, and cost-sensitive evaluation. Their aircraft, road-fleet, metro, manufacturing, or component-bench populations are not mine fleet ground truth.

No raw/restricted dataset, mine sample, provider agreement, or field result was obtained. No dataset should be committed to this repository without a separate approved data policy and rights review.

## Reusable capability areas to investigate

The research points to recurring capability needs around:
- Industrial telemetry ingestion and time-series normalization.
- Asset/component identity and maintenance-event lineage.
- Condition monitoring, signal features, anomaly/fault patterns, and component-specific prognostics.
- Model evaluation, asset/time-based benchmark splits, calibration, drift checks, and regression gates.
- CMMS/EAM, inspection, oil-analysis, repair, and parts-history reconciliation.

These are capability categories, not named dependencies or architecture decisions. Whether an existing component, mine/OEM platform, or standalone capability is appropriate remains unresolved.

## Evidence and model-quality cautions

- A public road-truck dataset is not a mine haul-truck dataset; a bearing rig is not a whole machine; a turbofan is not a mining component.
- Synthetic data can test pipelines and edge cases, not failure probability, RUL, or operational savings.
- Do not use random overlapping-window splits; group by asset and time/run-to-failure trajectory.
- Hold out mines/sites, OEM/model families, and component families before making transfer claims.
- Distinguish sensor fault, process anomaly, degradation, oil-condition warning, work order, confirmed failure, repair, and return-to-service.
- Missing/stale telemetry must be visible and must not imply healthy operation.
- Report false alarms per asset-week, event recall, warning lead time, missed-failure severity, calibration, RUL uncertainty, and operator acceptance.
- Do not claim safety improvement, downtime reduction, maintenance-cost savings, or model accuracy without prospective mine-level evidence.

## Revalidation

Before relying on any candidate, recheck current repository/release, license and package metadata, exact source/artifact correspondence, dataset terms, author/provider access, mine/OEM permissions, and current legal requirements. Research findings are not proof of data access or production suitability.
