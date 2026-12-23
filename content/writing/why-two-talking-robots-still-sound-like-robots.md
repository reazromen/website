---
title: Why Two Talking Robots Still Sound Like Robots
url: /posts/why-two-talking-robots-still-sound-like-robots.html
date: '2026-12-23'
read_time: 2
excerpt: A pair of conversational characters raises questions about timing, interruption,
  memory and the difference between dialogue and alternating monologues.
topic: embedded-audio-voice
tags:
- embedded
- systems-thinking
draft: false
featured: false
language: en
eyebrow: Engineering journal
cover_image: /static/uploads/journal-why-two-talking-robots-still-sound-like-robots.svg
cover_alt: 'Conversation is more than two voices: Listen, Take a turn, Yield. Behavioral
  model — proposed evaluation targets'
---

Two little robots debating one another could be an entertaining way to explore difficult ideas. I have been working on that possibility as part of FINGEEN's social-robot experiments. The concept is simple: give the characters different perspectives and let them respond to one another.

The difficult part is making the result feel like a conversation.

A pair of language models can produce alternating paragraphs without either understanding when to stop. Real conversations contain interruptions, brief acknowledgments, hesitation, silence and changes in subject. A system that simply waits for the other speaker's text to finish will miss much of that structure.

## A character is not a prompt

A character needs continuity. It should recognize what was already said, avoid endlessly restating its own position and have a reason to disagree. I want to explore how turn-taking, limited conversational memory and contrasting viewpoints can be combined without pretending that the machines have feelings or consciousness.

For educational content, disagreement is useful only when it helps explain something. An argument that produces confident nonsense is not entertainment I want to mistake for knowledge.

## How I would test the interaction

Useful metrics include overlapping speech, repeated ideas, time spent in silence, interruptions that are actually handled and the ability to end a discussion naturally. I would also review factual claims against primary sources before using a recorded exchange as educational content.

There are open-source tools for parts of this problem, from audio pipelines to voice activity detection and turn detection. Reusing them is a better starting point than training a new model simply to make two robots talk.

These are development goals, not a claim that I have solved natural conversation. The more I think about it, the more the project looks like an experiment in communication itself, with two small machines as the interface.
