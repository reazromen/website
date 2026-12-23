---
title: One Intelligence Stack, Many Bodies
url: /posts/one-intelligence-stack-many-bodies.html
date: '2026-12-23'
read_time: 2
excerpt: Why I want shared conversational infrastructure across embedded devices without
  making every device dependent on a remote brain.
topic: embedded-audio-voice
tags:
- embedded
- firmware
- systems-thinking
draft: false
featured: false
language: en
eyebrow: Engineering journal
cover_image: /static/uploads/journal-one-intelligence-stack-many-bodies.svg
cover_alt: 'One intelligence stack, many bodies: Device A, Device B, Device C. Proposed
  architecture — logical separation, not a live topology'
---

When several small robots need speech, a personality and access to the same reasoning services, it is tempting to build a separate application for every board. I would rather start with the question of what is actually different between the devices.

A display, microphone, speaker, battery and motor controller may change. The conversation engine does not necessarily need to. At FINGEEN I am exploring a shared intelligence layer so that these products can evolve without repeatedly rebuilding the same backend.

## The boundary I want to keep

The device should own its drivers, connectivity state, local interaction and safety-critical behavior. A shared service can handle speech recognition, model routing, speech synthesis, turn-taking and character context. An authenticated device session is preferable to exposing an unrestricted model endpoint to every piece of hardware.

[Pipecat](https://github.com/pipecat-ai/pipecat) is one of the existing projects I have been investigating for the conversational pipeline. The value is not in claiming that I invented real-time conversational AI. It is in adapting established components to the needs of small, physical products.

## The cost of centralization

A common backend can also become a common point of failure. A slow network or unavailable provider should not leave a device permanently stuck in a listening animation. I want explicit timeout behavior, reconnect logic, versioned capabilities and a minimal offline state that remains useful even when intelligence is unavailable.

I would evaluate the design by measuring session recovery, end-to-end response latency, resource use and the number of board-specific changes required to add a new device. Those measurements are still needed.

My aim is not to make every product equally complicated. It is to make adding the next product less complicated.
