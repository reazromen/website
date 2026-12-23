---
title: From the Packet to the Product
url: /posts/from-the-packet-to-the-product.html
date: '2026-12-23'
read_time: 2
excerpt: How telecommunications and infrastructure work informs the way I approach
  connected hardware and physical products.
topic: systems-thinking
tags:
- embedded
- voip
- systems-thinking
draft: false
featured: false
language: en
eyebrow: Engineering journal
---

My work has moved across Linux, networking, real-time communications, embedded systems and now physical products. From the outside these might look like separate interests. To me they are closely related ways of dealing with boundaries.

A SIP endpoint depends on signaling, media transport and the behavior of the network between them. An embedded device depends on power, firmware, sensors, connectivity and an application somewhere else. In both cases a working component is not the same thing as a working system.

## What telecom taught me about hardware

A phone call is a good reminder that different failures can look identical to the person using a product. A call can be established while the audio is broken. Similarly, a robot can be connected to Wi-Fi while its conversation pipeline is unavailable.

That is why I want connected products to expose separate states for connectivity, service availability and local interaction. The design should not hide every failure behind one spinning icon.

## From a lab to someone else's desk

Infrastructure encourages habits that translate well into making: logging, versioning, reproducible changes and a path back when a release fails. But a physical device introduces constraints I cannot solve with another container. Batteries age, plastics flex, connectors wear and microphones pick up the room around them.

Through FINGEEN I am trying to bring these two kinds of engineering together. I do not want a gadget whose software is impressive but whose enclosure, recovery behavior or everyday usability has been ignored.

The interesting shift is that the person using the system is no longer necessarily an engineer. A useful product must make the complexity manageable without asking the customer to learn all of it.

That is the direction I am taking: from understanding the packet to understanding the entire product.
