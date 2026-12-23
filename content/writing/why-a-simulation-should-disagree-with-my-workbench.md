---
title: Why a Simulation Should Disagree With My Workbench
url: /posts/why-a-simulation-should-disagree-with-my-workbench.html
date: '2026-12-23'
read_time: 2
excerpt: A simulation is useful precisely when its assumptions can be tested against
  a physical prototype.
topic: engineering-notes
tags: []
draft: false
featured: false
language: en
eyebrow: Robotics and experimental science
---

I find simulation especially attractive when a mechanical prototype is expensive or inconvenient to rebuild. A virtual robot can explore a motion without a physical arm moving near a fragile object. It can also give a misleading impression of certainty.

When exploring a robotic coffee system, I want the simulation to help answer specific questions about the workspace, joint motion and the sequence of a serving operation. I do not want a convincing animation to become evidence that the machine can perform the operation in reality.

## The missing parameters

A simulated joint may reach a target exactly. A physical assembly has tolerances, compliance, friction and backlash. A motor's ability to sustain a load depends on the mechanism, electrical supply, control profile and operating conditions. A model that ignores these effects may still be useful for geometric planning, but its predictions have a limited meaning.

I would begin by comparing simple motions at low speed in a controlled test environment. If the measured end position differs from the simulated target, that difference is information. The model may need better geometry, a more realistic representation of the mechanism or a calibration procedure.

## The useful disagreement

The goal is not to make every simulation physically exhaustive. That can consume more effort than the decision warrants. I want to know which assumptions matter for the next engineering step and how wrong the model is allowed to be before the decision changes.

For a coffee-serving prototype, handling an actual cup introduces additional questions about grasping, clearance and spills. Those questions require physical tests and safe operating boundaries.

A simulation is a hypothesis with a moving picture. Its value increases when I can explain why it disagrees with the workbench. A beautiful animation that cannot be challenged is a much less useful engineering tool.
