---
title: When Machines Talk to Each Other
url: /posts/fingeen-phase-3-024-when-machines-talk.html
date: '2027-01-02'
read_time: 2
excerpt: The important question is not merely whether a message arrives, but what
  the receiver does with it.
draft: false
featured: false
language: en
eyebrow: FINGEEN · Science & Engineering · FG-024
topic: engineering-notes
tags:
- fingeen
- founder-journey
- science
- fingeen-editorial-phase-3
---

MQTT organizes messages around topics through a broker. ESP-NOW is a connectionless Wi-Fi communication mechanism from Espressif, and Bluetooth Low Energy provides another short-range communication option. They operate at different layers and serve different design needs; they are not interchangeable names for the same mechanism.

A proposed two-node experiment sends numbered messages and records which numbers reach the receiver. Compare delivery ratio, timing variation and duplicates under repeatable conditions. MQTT delivery guarantees depend on QoS and session behavior; a successful message transfer does not by itself prove an actuator moved.

In BYOS, device identity, permission to issue commands and a way to verify physical state should be separate concerns. A reliable learning system should also show what happens when a node disconnects or a message is delayed. These are proposed exercises, not recorded benchmark results.

## Proposed validation

In a proposed two-node lab, attach a sequence number to each message and record when it arrives. Introduce an intentional disconnection, then reconnect and compare delivered messages with the sender log. Distinguish confirmation of receipt from successful execution of the intended action.

## Further reading and references

- [OASIS MQTT 5.0](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
- [Espressif ESP-NOW](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/network/esp_now.html)
- [Microchip: BLE introduction](https://developerhelp.microchip.com/xwiki/bin/view/applications/ble/introduction/)

[বাংলায় পড়ুন](/posts/fingeen-phase-3-024-when-machines-talk-bn.html) · [All articles in Phase 03](/posts/fingeen-science-and-engineering.html)

[Reaz Romen](/author/reaz-romen.html) · Intelligent Systems Architect
