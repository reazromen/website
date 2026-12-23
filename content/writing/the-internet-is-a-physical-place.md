---
title: The Internet Is a Physical Place
url: /posts/the-internet-is-a-physical-place.html
date: '2026-12-23'
read_time: 2
excerpt: The apparently weightless digital world depends on cables, heat, power, material
  and maintenance.
topic: networking
tags: []
draft: false
featured: false
language: en
eyebrow: Science and infrastructure
---

When I work with infrastructure, the internet can look like a collection of addresses and interfaces. A request enters a service, a container performs some work, and a response returns. Most of that process is represented on my screen as text.

But nothing about the process is free from physical reality. A network signal travels through a medium. A computer consumes electricity. Components generate heat. Storage devices have limited capacity and eventually wear. Even a service described as being in the cloud is somewhere, on hardware that somebody has to maintain.

## What abstraction does well

Cloud computing allows us to work without knowing which individual machine serves each request. That is useful. It does not remove the physical constraints; it changes who manages them and what the application is allowed to assume about them.

A network may have redundant links, yet still depend on common infrastructure. A server may have spare CPU cycles, yet be unable to write another file because its storage is full. The abstraction helps until an underlying constraint becomes the dominant part of the problem.

## Bringing the same thinking into a device

The physical nature of computing becomes particularly visible when I work with small embedded boards. A display brightness setting changes power consumption. A radio transmission has an energy cost. An enclosure can influence heat dissipation and reception. In a small object, the consequences of software decisions are often easier to see.

This is one reason I enjoy moving between infrastructure and hardware. Each domain reminds me of something the other encourages me to forget.

I do not want to abandon abstraction. Engineering would be almost impossible without it. I want to keep a sense of the physical system underneath, especially when designing for reliability.

The internet may feel like a place made of information. It is also a place made of matter.
