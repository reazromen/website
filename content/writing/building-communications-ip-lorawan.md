---
title: 'Hybrid Communications for Intelligent Buildings: IP, Real-Time Media and LoRaWAN'
url: /posts/building-communications-ip-lorawan.html
date: '2026-12-29'
read_time: 3
excerpt: A design for separating voice, video and low-rate telemetry while maintaining
  local communications.
topic: building-intelligence
tags: []
draft: false
featured: false
language: en
eyebrow: Independent Research · Building Intelligence · Working paper
---

**Status:** Independent research note / proposed architecture. Not peer reviewed; no original field measurements claimed.

## Abstract

An intelligent building needs several communication classes: reliable wired backbone links, real-time resident communications, and low-rate sensor telemetry. Treating these as one wireless network increases congestion and can introduce unnecessary dependence on external connectivity. This review synthesizes indoor LoRaWAN research and real-time communications specifications into a proposed hybrid residential network architecture.

## Research question and method

How should traffic be divided among communication technologies to achieve maintainability, privacy and reliable local operation? This targeted review uses an indoor sensor-network field study, a real-time protocol specification and open-source implementation documentation.

## Evidence

A 2022 study deployed 390 sensors and four LoRaWAN gateways over eight floors and collected extensive telemetry over two years [1]. The study demonstrates the practical value of site-specific radio planning; its particular gateway placement and propagation characteristics should not be copied as universal engineering rules. RFC 8825 describes the WebRTC protocol suite for browser-based real-time communication [2]. ChirpStack provides an open-source LoRaWAN network server [3], and Asterisk provides a programmable telephony platform [4].

## Proposed network

Use a wired Ethernet or fibre backbone between floors, with suitable PoE switches for compatible cameras, intercoms and access points. Separate resident traffic, building devices, management and cameras using network segmentation. Use local SIP telephony for permitted apartment-to-gate and floor-to-floor calls, and compatible browser or application media interfaces when necessary. External calls and remote access require separately authorized connectivity.

Use LoRaWAN for sparse telemetry from suitable locations such as rooftop sensors or equipment rooms, subject to local spectrum rules and an on-site radio survey. It is not a replacement for video, normal IP connectivity or a safety-critical control link. Select the appropriate radio technology by message frequency, energy budget, latency requirement and installation conditions.

## Evaluation plan

Measure packet delivery, RSSI and SNR at intended sensor sites; record latency and delivery under normal and congested conditions. For voice and video, measure call setup success, packet loss, jitter, round-trip delay and usable audio quality. Repeat during WAN disconnection while retaining local power and network access. Verify that residents cannot access another apartment’s calls or devices without authorization. Test recovery after power restoration.

## Limitations and conclusion

Reinforced concrete, placement, radio settings and device capabilities determine coverage. Local communications do not imply public telephone availability without a provider. A hybrid architecture separates traffic classes and provides a defensible test plan for a specific building.

## References

1. [Grübel et al. (2022), Dense Indoor Sensor Networks: Towards passively sensing human presence with LoRaWAN](https://doi.org/10.1016/j.pmcj.2022.101640).
2. [RFC 8825: Overview — Real-Time Protocols for Browser-Based Applications](https://www.rfc-editor.org/rfc/rfc8825.html).
3. [ChirpStack documentation](https://www.chirpstack.io/docs/index.html).
4. [Asterisk documentation and getting started](https://www.asterisk.org/get-started/).
