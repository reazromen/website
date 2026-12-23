---
title: An OTA Update Is a Product Feature, Not Just a Developer Tool
url: /posts/ota-update-is-a-product-feature.html
date: '2026-12-23'
read_time: 2
excerpt: Connected products need a dependable path from a firmware release to a device
  in somebody else's hands.
topic: ota-fleet
tags:
- embedded
- firmware
- systems-thinking
draft: false
featured: false
language: en
eyebrow: Engineering journal
cover_image: /static/uploads/journal-ota-update-is-a-product-feature.svg
cover_alt: 'A firmware release needs a path back: Build + sign, Stage rollout, Observe.
  Proposed release lifecycle — acceptance gates, not verified deployment'
---

A prototype can be connected to a cable whenever its firmware needs changing. That arrangement becomes much less appealing when several devices belong to different people.

For the products I am exploring, firmware delivery needs to be part of the product architecture. I have been investigating self-hosted device management and over-the-air updates because I want a controlled way to maintain hardware after it leaves the workshop.

## The release is more than a binary

A useful update system needs to know which hardware and firmware version it is dealing with. An artifact intended for one board should not be delivered blindly to another. Firmware authenticity, compatibility checks and recovery from interruption are important even for a small fleet.

I have looked at existing fleet-management approaches, including [Edgehog](https://github.com/edgehog-device-manager/edgehog). I want to understand what these tools already provide before adding custom services. Using an established control plane does not eliminate the need to validate the actual bootloader and flash layout of each product.

## Failure should be expected

I would test an interrupted download, low battery during an update, a corrupted artifact and a new firmware image that boots but fails to communicate. Where hardware permits it, a verified fallback image or rollback mechanism is valuable. The rollout should begin with a small group rather than every device at once.

A fleet dashboard may look impressive, but the important measurement is whether a device can return to a usable state after something goes wrong.

These are requirements and test cases, not a claim that all FINGEEN devices already have a production-qualified update system.

A good update mechanism is part of the relationship between a maker and the people who use the things they make.
