---
title: "When OTA Becomes the Problem"
url: /posts/when-ota-becomes-the-problem.html
date: '2026-12-29'
read_time: 2
excerpt: "Recoverability belongs in the first firmware design, not in an improvised response to a failed update."
topic: systems-thinking
tags: []
draft: false
featured: false
language: en
eyebrow: "Embedded engineering"
---

An over-the-air update is supposed to make a connected device easier to maintain. When updates repeatedly fail, the mechanism intended to solve maintenance problems can become a maintenance problem itself.

My engineering decision is to include an appropriate recovery and update path during initial provisioning, wherever the hardware supports it. That does not mean every board should have an identical partition layout or deployment system.

## Treat the release as a chain

A firmware artifact needs an identifiable version and target. The device needs to establish whether the artifact is authorized and compatible. Installation and subsequent boot need to be observable, and an unhealthy application should have a documented recovery path.

I would separate failures at these boundaries rather than repeatedly retry the same operation. An upload succeeding does not establish that a new application booted, and a successful boot does not establish that the device's main function still works.

## Prefer the simplest recoverable system

For a small fleet, a supported upstream update mechanism and an explicit release procedure may be more reliable than elaborate custom orchestration. Hardware with limited flash or other constraints may require a different recovery strategy. Physical access may still be necessary in some failure scenarios.

The tests I want include a compatible update, a rejected incompatible artifact, an interrupted delivery and a controlled recovery. Each should have a known expected outcome. Device identity, configuration and user data need protection throughout the process.

I am describing a design rule and an acceptance plan. I am not claiming that a particular failed update has been diagnosed or that any fleet has passed those tests.

The update system is dependable only when I understand what happens after something goes wrong.
