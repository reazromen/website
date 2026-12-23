---
title: Reuse First Is Not a Shortcut
url: /posts/reuse-first-is-not-a-shortcut.html
date: '2026-12-23'
read_time: 2
excerpt: Why my maker workflow begins with existing research and open-source implementations,
  and where original engineering still matters.
topic: engineering-notes
tags:
- systems-thinking
draft: false
featured: false
language: en
eyebrow: Engineering journal
---

Before starting a new product, I increasingly ask whether somebody has already solved a substantial part of the problem. This is especially important now that I am exploring robotics, connected devices and conversational systems through FINGEEN.

There is no special virtue in spending a week rewriting a component that a community has spent years improving. But there is also no guarantee that a popular repository is suitable for a product.

## Research before integration

I want to examine the design documentation, hardware requirements, licenses, known issues, maintenance history and evidence of actual builds. A high star count may be a useful discovery signal; it is not a reliability test.

For a robot arm, a repository with complete CAD files, a bill of materials, firmware and assembly instructions is much more useful than a collection of impressive photographs. For voice systems, I want to understand what the framework handles and where application-specific behavior is still my responsibility.

## The part that belongs to me

Integration is not merely gluing things together. It involves adapting interfaces, designing recovery behavior, verifying compatibility and deciding what to remove. The work needs to be documented honestly, including credit for the original implementation and any license obligations.

My preferred order is reuse, fork, integrate, modify and only then build from scratch when there is a real reason. Sometimes that reason is a missing capability; sometimes it is a poor fit with a hardware constraint. Sometimes a simpler existing approach should replace the project I originally imagined.

This is not a promise that reuse will always save time. Dependencies can be abandoned and integration can become its own burden.

The point is to begin with knowledge rather than ego. I want originality to come from the problem I solve and the evidence I produce, not from pretending that every component began in my workshop.
