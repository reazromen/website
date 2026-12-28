---
title: 'A Private Edge Cloud for Residential Buildings: Cost, Ownership and Resilience'
url: /posts/private-edge-cloud-for-buildings.html
date: '2026-12-29'
read_time: 3
excerpt: A resource-aware proposal for local automation, communications, storage and
  optional remote access.
topic: building-intelligence
tags: []
draft: false
featured: false
language: en
eyebrow: Independent Research · Building Intelligence · Working paper
---

**Status:** Independent research note / proposed architecture. Not peer reviewed; no original field measurements claimed.

## Abstract

Residential buildings increasingly depend on separate proprietary devices, subscriptions and external servers. Local computing may consolidate selected services and reduce unnecessary data transfer, but centralization also creates new power, maintenance and availability risks. This paper proposes a small, resource-aware edge computing architecture and defines how to evaluate its lifecycle cost and resilience.

## Research question and method

When is a private building server more practical than separate appliances or cloud services? This narrative design review draws on published building operating system research and NIST operational-technology guidance. It also considers available open-source virtualization and backup tools as implementation candidates rather than measured performance evidence.

## Design rationale

XBOS demonstrates the integration of previously isolated building systems through a common building profile [1]. The relevant lesson is separation of application logic from device-specific interfaces, not that every building needs a full data centre. NIST emphasizes availability, safety and reliability in operational technology [2].

A small deployment can use a dedicated low-power host for an IoT broker, controller, event database and local dashboard. Add local telephony, video processing or file services only when measured workloads justify them. A larger installation may isolate services through containers or virtual machines, with separate storage and encrypted backups. Proxmox VE and Proxmox Backup Server are possible platforms, not prerequisites [3,4].

## Resource and cost model

Estimate continuous energy use from measured average power: monthly kWh = watts × 24 × days / 1,000. A 20 W host running for 30 days consumes 14.4 kWh before accounting for other devices and losses. Calculate total cost of ownership from equipment, power, storage replacement, backup media, maintenance labour and any remaining subscriptions. Compare with the actual existing configuration; avoid assuming local hardware is always cheaper.

Store only the data required for service delivery. Keep resident identities, recordings and credentials within authorized boundaries. Local automation must remain independently usable when the edge server fails.

## Evaluation plan

Measure resource utilisation and power at idle and representative peak loads. Test local control during WAN loss, component failure, database restore and UPS transition. Record backup age, recovery time and service degradation. Compare cost per supported apartment and operational workload with a distributed-appliance or hosted baseline.

## Conclusion

A private edge cloud is a design option, not a requirement. Its economic and resilience advantages depend on workload sizing, disciplined data retention and tested recovery. The proposed architecture is awaiting local deployment evidence.

## References

1. [XBOS: An Extensible Building Operating System](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2015/EECS-2015-197.html).
2. [NIST SP 800-82 Rev. 3](https://doi.org/10.6028/NIST.SP.800-82r3).
3. [Proxmox VE features](https://proxmox.com/en/products/proxmox-virtual-environment/features).
4. [Proxmox Backup Server overview](https://proxmox.com/en/products/proxmox-backup-server/overview).
