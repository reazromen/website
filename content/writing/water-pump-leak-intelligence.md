---
title: Water and Pump Intelligence in Multi-Storey Housing
url: /posts/water-pump-leak-intelligence.html
date: '2026-12-29'
read_time: 3
excerpt: An event-driven monitoring and maintenance framework for leaks, tank levels
  and pump anomalies.
topic: building-intelligence
tags: []
draft: false
featured: false
language: en
eyebrow: Independent Research · Building Intelligence · Working paper
---

**Status:** Independent research note / proposed architecture. Not peer reviewed; no original field measurements claimed.

## Abstract

Leaks, overflowing tanks and malfunctioning pumps can generate costs and service disruption without being visible to residents. This research note proposes a sensor-to-maintenance workflow that combines water metering, level sensing and equipment telemetry. It draws on a documented affordable-housing water-management project and defines an evaluation plan for residential buildings in Bangladesh.

## Research question and method

Can targeted monitoring shorten the interval between a water-system fault and corrective action, without imposing unnecessary device cost? The evidence base for this preliminary review is a public case study from the U.S. Department of Energy and operational-technology security guidance.

## Evidence

At Decatur Place, a 106-unit affordable housing property in Denver, Mercy Housing installed leak sensors and continuous main-meter monitoring. The published case study reports a 32% reduction in water use within one month, followed by an increase that highlighted the need for staff training and timely maintenance [1]. The observation is useful because it links sensing to human response, but it cannot establish a universal reduction or isolate all causal factors.

## Proposed sensing and response

A tank-level sensor measures the state of stored water; a meter measures flow; pump runtime and current measurements provide independent equipment signals. Sensor types must be selected for water quality, environment, pressure, installation constraints and calibration. Avoid inferring exact leakage from a single noisy reading. Persistent overnight flow, excessive pump runtime or a water-level trend inconsistent with operation should trigger a prioritized maintenance event.

An event should include the asset, observation time, measured value, confidence and assigned responder. Escalation follows an agreed schedule if the responder does not acknowledge it. Any automatic isolation or pump control requires suitable certified equipment, independent protections, manual override and professional approval. An alert is not a substitute for plumbing inspection or electrical protection [2].

## Evaluation plan

Record baseline water volume per occupied unit, pump operating hours and repair history. During a pilot, validate sensors against reference measurements and controlled non-hazardous events. Track true and false alerts, detection delay, acknowledgment time, repair time, water use and pumping electricity. Compare similar periods, accounting for occupancy and seasonal conditions. Measure maintenance workload and battery replacement cost.

## Limitations and conclusion

Water-quality and structural risks are not diagnosed by a low-cost flow sensor alone. The proposed system should be evaluated as a maintenance aid, not a guaranteed flood-prevention service. A successful study would demonstrate shorter response times and measurable net benefit under local conditions.

## References

1. [U.S. DOE Better Buildings: Mercy Housing — Water Leak Detection and Real Time Monitoring](https://betterbuildingssolutioncenter.energy.gov/solutions-at-a-glance/mercy-housing-water-leak-detection-and-real-time-monitoring/printpdf).
2. [NIST SP 800-82 Rev. 3: Guide to Operational Technology Security](https://doi.org/10.6028/NIST.SP.800-82r3).
