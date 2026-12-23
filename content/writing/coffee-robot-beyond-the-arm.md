---
title: The Hardest Part of a Robot Coffee Shop Isn't the Robot
url: /posts/coffee-robot-beyond-the-arm.html
date: '2026-12-23'
read_time: 2
excerpt: A robotic coffee prototype is a lesson in repeatability, food safety and
  engineering the entire service, not just the arm.
topic: engineering-notes
tags:
- embedded
- systems-thinking
draft: false
featured: false
language: en
eyebrow: Engineering journal
cover_image: /static/uploads/journal-coffee-robot-beyond-the-arm.svg
cover_alt: 'Coffee service is a system: Order, Dispense, Serve. Conceptual service
  flow — not an as-built specification'
---

I started thinking about a robotic coffee service in Khulna because a small, repetitive physical task seemed like a good place to explore robotics outside a laboratory. A robotic arm is the obvious visual attraction. But when I began breaking the job into steps, the interesting engineering moved away from the arm.

A customer needs to choose a drink, pay, receive a clean cup and get the same result again tomorrow. The machine has to recover when the cup is missing, a drink is interrupted or an actuator fails. None of those problems is solved merely by adding another degree of freedom.

## Choosing the right complexity

I considered both four- and six-axis designs. Six axes offer more expressive movement and flexibility, but they also introduce more calibration, mechanical play, wiring and failure modes. For the prototype I explored a six-axis design and looked at complete open-source arm projects rather than drawing every joint from scratch. That is a design direction, not evidence that the arm has achieved its intended payload or precision.

A fixed dispensing mechanism might actually be the better commercial answer. If the arm adds no useful service capability, it has to justify itself as part of the customer experience rather than as a technical necessity.

## What I would measure before a pilot

I would start with cup-placement repeatability, cycle time, liquid consistency, cleaning time, recovery after an interrupted cycle and the cost of replacing worn parts. Electrical isolation, food-contact materials and safe behavior near a customer require separate attention. A manual stop and an independent safe state matter more than a clever conversational interface.

There is a reason I am not calling this a finished coffee machine. The robotic coffee project is still a prototype effort, and these measurements remain acceptance criteria rather than results. The first useful milestone is one safe and reproducible serving cycle, not a spectacular video.

The robot is one part of a much larger system. That is precisely what makes the problem interesting.
