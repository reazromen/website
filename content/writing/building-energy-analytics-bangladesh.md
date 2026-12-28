---
title: 'Energy Intelligence for Residential Buildings: From Metering to Fault Detection'
url: /posts/building-energy-analytics-bangladesh.html
date: '2026-12-29'
read_time: 3
excerpt: A measurement-first framework for reducing avoidable electricity use and
  evaluating payback.
topic: building-intelligence
tags: []
draft: false
featured: false
language: en
eyebrow: Independent Research · Building Intelligence · Working paper
---

**Status:** Independent research note / proposed architecture. Not peer reviewed; no original field measurements claimed.

## Abstract

Energy monitoring creates value only when measurements lead to useful decisions and verified corrective actions. This research note compares evidence from building energy analytics with the practical constraints of residential buildings in Bangladesh. It proposes a low-cost, progressively instrumented system for identifying unnecessary loads, operating faults and opportunities for energy savings. No local field savings are claimed.

## Research question and method

Which measurements are sufficient to distinguish waste from legitimate demand, and how should the resulting economic value be tested? This narrative review uses published energy analytics campaign results and an implemented open building control platform.

## Evidence and interpretation

The 2016–2020 Smart Energy Analytics Campaign involved 104 organisations and roughly 6,500 buildings. It reported median annual energy savings of 3% for energy information systems and 9% for fault detection and diagnostics, with a reported simple payback of about two years [1]. These results concern participating commercial buildings, not a randomized trial of Bangladeshi apartments. OpenBOS illustrates how existing equipment can be coordinated through a common software layer [2].

## Proposed residential approach

Begin with a verified whole-building or common-area meter and a small number of high-value submeters. Collect timestamped power and cumulative energy, distinguishing missing readings from genuine zero use. Add pump runtime, lighting schedules, occupancy and temperature only where they help explain consumption. Use straightforward rules first: unexpected overnight loads, equipment running outside approved schedules, or unusual duty cycles. Escalate persistent deviations for inspection rather than assuming every deviation is waste.

Savings should be assessed against a documented baseline. A before/after comparison must account for occupancy, weather, billing periods, tariff changes and equipment changes. Where feasible, compare similar untreated areas or alternate controlled periods. Do not interrupt essential loads or override electrical protections.

## Evaluation plan

Measure kilowatt-hours per occupied day, peak demand where relevant, fault precision, false alerts, corrective-action time and realised savings. Calculate net annual benefit after added electricity, maintenance, connectivity and replacement costs. Simple payback equals incremental installed cost divided by positive annual net savings; if savings are zero or negative, payback is not meaningful. Publish uncertainty intervals and the measurement protocol rather than transferring foreign percentages to local sales projections.

## Conclusion

The strongest initial investment is likely to be measured visibility and correctable faults, not comprehensive automation. The hypothesis should be tested with real meter data before making financial promises.

## References

1. [Proving the Business Case for Building Analytics: Smart Energy Analytics Campaign (2020)](https://eta.lbl.gov/publications/proving-business-case-building).
2. [Open Building Operating System: An Open-Source Grid Responsive Control Platform for Buildings](https://eta-publications.lbl.gov/publications/open-building-operating-system-open).
