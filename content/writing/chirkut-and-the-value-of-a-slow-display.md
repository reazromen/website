---
title: Chirkut and the Value of a Slow Display
url: /posts/chirkut-and-the-value-of-a-slow-display.html
date: '2026-12-23'
read_time: 2
excerpt: An e-paper communicator makes me reconsider whether every connected object
  needs to be fast, bright or constantly updated.
topic: embedded-firmware
tags:
- embedded
- firmware
draft: false
featured: false
language: en
eyebrow: Engineering journal
cover_image: /static/uploads/journal-chirkut-and-the-value-of-a-slow-display.svg
cover_alt: 'A message can outlive its connection: Compose, Transfer, Display. Conceptual
  message path — refresh and power behavior require testing'
---

Most connected devices are designed to demand a response. Their displays light up, animate and ask the user to look again. I have been exploring a different kind of object through Chirkut, a small e-paper communicator.

The name suggests a note: something that can be left for somebody rather than constantly refreshed. I have 2.9-inch e-paper modules available for the experiment and have been considering an ESP32-S3 controller as the initial platform.

## What the display changes

E-paper is attractive because many panels retain their displayed image without continuous power to the display. That does not mean the whole device consumes no energy. The controller, radio, regulator and refresh process still matter, and the specific panel determines refresh behavior and ghosting.

A slow refresh also changes how I think about the interface. Instead of optimizing for animation, I can ask what message deserves to remain visible after the connection disappears.

## Keeping the first version small

I would rather start with a reliable message transfer, a clear display layout and a simple enclosure than add sensors and a complicated interaction model. Battery integration can follow a measured power budget instead of being treated as an afterthought.

There are still unanswered questions about message privacy, pairing, readability, refresh time and how often a person actually wants to use such a device. I want to test those questions with real use rather than infer demand from the novelty of e-paper.

Chirkut is a prototype direction, not a released communicator. Its value will depend on whether the slower medium creates a better experience for a specific use case.

Sometimes a display becomes interesting precisely because it cannot do everything.
