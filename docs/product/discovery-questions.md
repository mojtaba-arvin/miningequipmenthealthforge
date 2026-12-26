# Product discovery questions

These questions identify evidence needed to validate MiningEquipmentHealthForge. They intentionally do not prescribe a sensor, protocol, API, schema, package, service, provider, architecture, model, or implementation.

## Mine, buyer, and asset

1. Which mine operator, site, commodity, and mine type has the clearest recurring unplanned-downtime problem?
2. Who is the economic buyer, daily user, accountable product owner, asset owner, maintenance/reliability owner, and HSE approver?
3. Which asset class is the first candidate: haul trucks, shovels, loaders, drills, excavators, crushers, conveyors, or another machine?
4. Which single component and failure mode create the most measurable and actionable maintenance problem?
5. What current OEM, dealer, CMMS/EAM, fleet, oil-analysis, and reliability systems are already in use?
6. What evidence would show that a standalone product is needed rather than a feature of an existing OEM or maintenance platform?

## Data and sensor evidence

7. Which sensors and modalities exist on the selected asset/component?
8. What are the sensor ID, type, mounting/orientation, calibration, units, range, sample rate, firmware, gateway, and clock source?
9. Are raw vibration waveforms available, or only edge-derived RMS/frequency-band features?
10. Which operating context is available: payload, load, speed, RPM, duty cycle, route, road gradient, material, ambient conditions, dust, altitude, and shift?
11. How are sensor faults, gaps, stale data, clock drift, calibration changes, and equipment downtime represented?
12. Which oil-analysis variables and lab methods are available, and how are sample dates linked to asset/component and maintenance decisions?
13. Can asset/component identity be joined reliably across telemetry, oil samples, inspections, work orders, parts, and repairs?

## Failure labels and maintenance workflow

14. What constitutes a confirmed failure for the selected component?
15. Who adjudicates failure mode, mechanism, severity, detection source, and repair outcome?
16. Are failure start/end, report time, repair time, return-to-service, and recurrence separately recorded?
17. How are planned maintenance, inspections, derates, sensor faults, and false alarms distinguished from failures?
18. Which maintenance actions are permitted from a warning: inspect, sample oil, schedule work, or only review?
19. Who approves an inspection or maintenance work order, and what remains an OEM/site-controlled decision?
20. What are the costs of inspection, false alarm, missed failure, downtime, parts, labor, and production loss, and who approves them?

## Evaluation and model evidence

21. Is there enough history for asset- and time-grouped evaluation?
22. Can entire assets, mines/sites, OEM/model families, and run-to-failure trajectories be held out?
23. What prediction horizon matters for the first maintenance decision?
24. What false-alarm rate per asset-week is operationally acceptable?
25. What warning lead time and event-level recall are useful to maintenance teams?
26. Is RUL a necessary first output, or is a traceable anomaly/inspection-priority signal sufficient?
27. How will censoring, component replacement, overhaul, maintenance reset, and competing risks be represented?
28. What prospective shadow-mode period and baseline are required before measuring downtime or maintenance-cost impact?

## Data rights, safety, and operations

29. Who can authorize telemetry, sensor maps, oil analysis, maintenance history, and CMMS/EAM access?
30. What OEM contracts, mine security, privacy, data residency, retention, and cross-border hosting constraints apply?
31. What must be tenant/site isolated, encrypted, audited, corrected, deleted, or revoked?
32. Which signals or decisions are safety-critical, and what separate HSE/OEM review is required?
33. How will the workflow avoid interpreting missing or stale telemetry as healthy?
34. What local/offline, connectivity, service, and support requirements exist at the mine?

## Commercial and readiness evidence

35. Is the first product buyer the mine operator, OEM/dealer, maintenance contractor, or reliability service provider?
36. Does the mine prefer enterprise SaaS, on-premise, or another distribution model, and what evidence supports that preference?
37. What is the actual competitive position against MineStar Health, Hexagon, SKF, and current CMMS/EAM tools?
38. What pricing, procurement, willingness-to-pay, and support evidence exists?
39. What evidence would justify changing the current DEFER status or authorizing a bounded pilot?
