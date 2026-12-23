---
title: What We Lose When Everything Becomes a Dashboard
url: /posts/what-we-lose-when-everything-becomes-a-dashboard.html
date: '2026-12-23'
read_time: 2
excerpt: A visible metric can help us make decisions, but it can also hide the experience
  that produced it.
topic: human-world
tags: []
draft: false
featured: false
language: en
eyebrow: Human-computer interaction
---

The dashboard is one of my favorite engineering tools and one of the things I distrust most when it is presented without context. A graph makes a large system easier to examine. It also selects what is visible and leaves everything else outside the frame.

A voice service can report that a session is connected while the user cannot hear a response. A civic system can record a complaint as closed while the resident still experiences the problem. A manufacturing process can count finished units without exposing how many required manual rework.

## A metric represents a decision

Before adding a panel, I want to know who will look at it and what decision they can make as a result. A number that is interesting but does not support an action may belong in a research report rather than an operational dashboard.

It is also important to understand how the number was produced. Is a successful call measured by signaling, media activity or completed interaction? Are requests counted once or each time they are reopened? Does a missing value become a zero?

These choices are not merely details of the database query. They shape how people understand the service.

## Leave room for the original experience

A well-designed system can link a metric to relevant evidence, such as a trace, an anonymized case history or a test result. Access needs to be controlled where the underlying evidence contains private information. Sometimes qualitative observations from a few users are needed to explain a pattern that a chart cannot.

I am not arguing against dashboards. My infrastructure and product work depends on being able to observe behavior. I am arguing for knowing the limits of what is observed.

A dashboard is an instrument, not the world itself. It becomes useful when it helps me ask a better question about the world.
