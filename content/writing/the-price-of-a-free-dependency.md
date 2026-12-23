---
title: The Price of a Free Dependency
url: /posts/the-price-of-a-free-dependency.html
date: '2026-12-23'
read_time: 2
excerpt: Open-source software can remove licensing cost without removing maintenance,
  integration and operational responsibility.
topic: systems-thinking
tags: []
draft: false
featured: false
language: en
eyebrow: Open-source and business
---

One of the reasons I prefer to investigate existing open-source projects is that somebody has often already done a difficult part of the engineering. That accumulated knowledge is valuable. But a repository that costs nothing to download is not necessarily a component that costs nothing to operate.

A project may depend on a particular runtime, a database version or hardware that is no longer easy to obtain. An update may change its interfaces. A product that relies on it might need maintenance long after the original maintainer has moved on to something else.

## A different kind of bill of materials

When evaluating software for a product, I want to record more than its package name and license. I want to know which interfaces we depend on, whether a supported release can be pinned, how security fixes reach us, and what would happen if the project became unmaintained.

The license is part of that decision. Commercial use, redistribution, modifications and attribution obligations vary between licenses. I cannot treat everything hosted on GitHub as interchangeable or assume a public repository grants permission to distribute its code.

## Knowing what I am buying with my time

A hosted service might charge for something I could deploy myself. Self-hosting may be worthwhile if it gives me necessary control, improves privacy or matches my operating constraints. It may be a poor choice if I spend more time maintaining a service than developing the product it was supposed to support.

The same comparison applies to writing a new component. I can control every line of custom code, but I also inherit responsibility for every bug and future compatibility change.

For a small founder-led engineering effort, attention is a scarce resource. I want to invest it where it creates a meaningful difference for the user.

The best dependency is not always the cheapest one. It is the one whose obligations I understand and can reasonably carry.
