# Experiments

> This is where knowledge becomes intuition.
> The wiki stores what you know. This directory stores what you've tried.

## Why this exists

Reading and quizzing builds knowledge. Designing under constraints builds judgment.
System design is not a knowledge test — it's a decision-making test.
You can't get good at it by reading. You have to make decisions, get them wrong, and understand why.

## Directory Structure

```
experiments/
  design_attempts/    ← your first attempt at designing a system
  redesigns/          ← revised version after critique
```

## Workflow for Each Design

1. Pick a system to design (see difficulty levels below)
2. Set a 30-min timer
3. Write your design in `design_attempts/design_[system]_v1.md`
4. Tell Claude: "Critique this design. Where will it break? What did I miss?"
5. Write the revised design in `redesigns/design_[system]_v2.md`
6. Add a "When I used this" entry to the relevant wiki article

## Design Attempt Template

```
# Design: [System Name] — v1

## The Ask
[What are you designing? What are the key requirements?]

## My Architecture
[Describe your design. Be specific — which components, which tools, why.]

## Where I Used These Concepts
- Caching: [how/where]
- Async: [how/where]
- [other concepts from wiki]

## What I'm Unsure About
[Be honest. Where are the gaps in your thinking?]
```

## Difficulty Levels

### Level 1 — Start here
- URL shortener (bit.ly)
- Pastebin
- Rate limiter
- Key-value store

### Level 2 — After 3-4 concepts are solid
- Instagram feed
- Twitter timeline
- Notification system
- Web crawler

### Level 3 — After 6+ concepts + Level 2 done
- Uber/Lyft matching
- WhatsApp / distributed chat
- YouTube video pipeline
- Distributed cache (design Redis)

## Rule
Do NOT move to Level 2 until you've done at least 2 Level 1 designs.
The point is not to finish the list. The point is to identify and close gaps.
