---
title: 'Pebble: A Small Device That Should Not Demand My Attention'
url: /posts/pebble-bike-device-without-another-screen.html
date: '2026-12-23'
read_time: 2
excerpt: Exploring a companion for riders that favors glanceable information and restrained
  interaction.
topic: embedded-firmware
tags:
- embedded
- firmware
draft: false
featured: false
language: en
eyebrow: Engineering journal
---

A motorcycle is not a desk. The rider has a road to watch, vibration to deal with and weather that can change without warning. Adding another screen or notification system is easy to imagine; making it useful without creating a distraction is harder.

Pebble is one of the small connected-device concepts I have been exploring in the FINGEEN ecosystem. Its design direction includes a compact rounded triangular enclosure and a circular expressive eye. I am considering a Bluetooth connection to a companion application rather than making it another independent smartphone.

## An interface with limits

The important design question is what the device should refuse to do while somebody is riding. A notification may be technically possible but inappropriate. Animations, colors and sounds should be evaluated for glanceability and distraction rather than simply for visual appeal.

Mounting is another part of the interaction. A device that moves, obstructs the rider's view or becomes difficult to operate in rain is not improved by a clever interface. Mechanical retention and environmental testing need their own acceptance criteria.

## The practical direction

I want to investigate low-power operation, reliable reconnection and what functionality remains available when the phone is absent. The companion application could support useful community features, but emergency notification should never be presented as guaranteed rescue or a substitute for emergency services.

Pebble is still a development concept with an enclosure direction, not a certified safety product. Water resistance, mounting security, battery life and user behavior are not yet validated.

The ambition is modest in one sense: a small object that adds something useful without demanding attention. Achieving that restraint is a more interesting design problem than adding another feature list.
