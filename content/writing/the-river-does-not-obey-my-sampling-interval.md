---
title: The River Does Not Obey My Sampling Interval
url: /posts/the-river-does-not-obey-my-sampling-interval.html
date: '2026-12-23'
read_time: 2
excerpt: What coastal monitoring teaches us about the difference between measuring
  a place and understanding it.
topic: environmental-systems
tags: []
draft: false
featured: false
language: en
eyebrow: Environmental science
---

Working on ideas around environmental monitoring in coastal Bangladesh has made me think about the limits of an inexpensive sensor. The electronics might report a number with several decimal places, but a number that looks precise is not necessarily a good description of a river.

Consider salinity. A measurement taken at one point and one depth represents the water encountered by the instrument at that moment. Tides, rainfall, freshwater inflow and the movement of water can change the conditions around it. A network of low-cost sensors could be useful, but only if the design acknowledges that variation.

## Before choosing the radio, choose the question

My first question would be whether we want to detect changes, estimate conditions over a wider area or provide information useful to a particular decision. Each objective implies a different placement strategy, sampling interval and calibration requirement.

LoRaWAN is one candidate for sending small measurements from distributed stations. It does not make those measurements accurate. A successful uplink tells me that a packet arrived; it tells me nothing about whether the probe was calibrated, whether fouling has changed its response or whether its location is representative.

I would record the time, sensor identity, calibration history and relevant deployment context alongside the measurement. I would also compare a subset of readings against a suitable reference instrument before interpreting a trend.

## What the dashboard cannot know

A blank period on a graph could represent lost connectivity, exhausted power or an instrument that stopped measuring. A monitoring system should distinguish those states rather than quietly join the points with a smooth line.

I have not established a validated coastal monitoring network through this essay. These are design requirements for the research direction. The point is to begin with a meaningful environmental question and let it determine the technology.

The river has no obligation to behave like my software.
