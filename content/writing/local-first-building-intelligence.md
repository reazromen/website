---
title: 'Local-First Building Intelligence: An Open Architecture for Affordable Housing'
url: /posts/local-first-building-intelligence.html
date: '2026-12-29'
read_time: 3
excerpt: A proposed layered architecture for interoperable, locally operated building
  systems in Bangladesh.
topic: building-intelligence
tags: []
draft: false
featured: false
language: en
eyebrow: Independent Research · Building Intelligence · Working paper
---

**Status:** Independent research note / proposed architecture. Not peer reviewed; no original field measurements claimed.

## Abstract

Building automation often evolves as a collection of disconnected subsystems: lighting, water pumps, cameras, access control and communications. This review examines whether a local-first architecture can make these systems interoperable without imposing enterprise-scale infrastructure costs on ordinary residential developments. It synthesizes published building operating system research and operational-technology guidance, then proposes a deployment and evaluation framework for Bangladeshi housing. The proposed framework has not yet been evaluated in a residential field trial.

## Research question and method

Can a common data model and distributed local control reduce integration effort and external service dependence while preserving safe operation? I selected primary technical publications that describe implemented building platforms or operational constraints, rather than relying on vendor marketing. This is a targeted narrative synthesis, not a systematic review.

## Evidence from prior work

The original Brick work represented approximately 17,700 data points across six buildings and ran eight applications without changing their application logic [1]. XBOS examined a ten-month office deployment [2]. OpenBOS demonstrated a semantic-model-driven control application in an existing building in New York [3]. Together these studies support the feasibility of portable building applications, but do not establish their affordability in Bangladesh.

## Proposed architecture

The lowest layer contains independently safe controllers and manual controls. Above it, protocol adapters normalize telemetry from compatible BACnet, Modbus, MQTT or other interfaces. An asset graph records buildings, floors, rooms, equipment and their relationships. Local applications consume this graph for visualization, scheduling and fault detection. Resident and management interfaces expose different permissions. Optional remote services consume only explicitly authorized information.

Central visibility should not imply centralized failure. The loss of an analytics server must not disable essential local switching, emergency egress or certified lift and fire controllers. Network zones, device identities and update procedures belong in the initial design [4].

## Evaluation plan

Pilot one representative apartment and one common-area subsystem. Record installation and commissioning hours, device onboarding time, protocol integration failures, manual control availability during WAN loss, event latency, and total installed cost. Compare bespoke integrations with the shared adapter and asset model. Repeat after replacing one device with a compatible alternative. Document the source code, asset schema and reproducible test configuration.

## Limitations and conclusion

Published case studies are predominantly commercial and international; local supply chains, electrical practices, labour costs and maintenance skills differ. The contribution here is a research hypothesis and architecture, not measured savings or a validated product. A successful pilot would establish whether interoperability is economically valuable before expanding to a full building.

## References

1. [Brick: Towards a unified metadata schema for buildings (2016)](https://research.ibm.com/publications/brick-towards-a-unified-metadata-schema-for-buildings).
2. [XBOS: An Extensible Building Operating System (2015)](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2015/EECS-2015-197.html).
3. [Open Building Operating System: An Open-Source Grid Responsive Control Platform for Buildings](https://eta-publications.lbl.gov/publications/open-building-operating-system-open).
4. [NIST SP 800-82 Rev. 3: Guide to Operational Technology Security (2023)](https://doi.org/10.6028/NIST.SP.800-82r3).
