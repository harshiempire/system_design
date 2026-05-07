# Life Compass — System Design Learning

> Revisit every 3–6 months to check if it still holds.
> Last updated: 2026-04-11

---

## Why am I learning system design?

I'm a developer with ~1 year experience at EKSAQ, building a production education platform (microservices on EC2, RabbitMQ, ECS Fargate, Redis, S3). I've already encountered real architecture decisions — async report generation, queue-based workers, cost optimization — but I can't independently reason through *why* one design is better than another.

**The defining moment:** I proposed SQS + Lambda for report generation because Claude told me to. My senior asked "why do you need SQS if you have Lambda?" and I couldn't answer. I didn't understand the system well enough to see that the queue was unnecessary. I want to never be in that position again.

I don't want to memorize patterns. I want to understand the physics of systems well enough to reason through any new problem from first principles — the way my senior does naturally.

---

## What does "done" look like?

Three concrete tests:

1. **The senior test:** When someone proposes an architecture at work, I can immediately see whether it's right, overkill, or missing something — and explain *why* with trade-offs, not just "I think" or "maybe."

2. **The interview test:** When an interviewer asks "if this is like that, then why is it like that?" — I can answer confidently because I understand the reasoning chain, not because I memorized the answer.

3. **The design test:** Give me any standard system (notification service, feed, chat) and I can produce a reasonable first design in 30 minutes, explain every choice, and identify where it will break under load.

**The confidence marker:** I stop saying "might be, could be" and start saying "this is the right choice because X, and the trade-off is Y."

---

## What is my current level?

**What I can do:**
- Build production features end-to-end (React/React Native frontend, Node backend, AWS infra)
- Read and debug existing architectures (found the Chromium-per-student bug in ECS worker)
- Identify cost inefficiencies ($350/month unnecessary spend)
- Understand concepts when someone explains them

**What I can't do yet:**
- Choose between architectures independently without leaning on Claude/seniors
- Explain *why* a design decision is correct from first principles
- See problems before they happen (I find them after, in code review or debugging)
- Speak confidently about trade-offs in interviews

**Background:** CS degree from KMIT (2025). Sole engineer on HPC (Holistic Progress Card) — report card generation system serving 2,000 students across 4 schools. Stack: EC2 microservices, API Gateway, Redis, RabbitMQ, ECS Fargate (Puppeteer PDF), S3, React/React Native on Amplify.

---

## Is there a deadline or forcing function?

The Intuit A4A interview got canceled, but more interviews are coming. A friend who did get interviewed showed me the depth they expect — "if this is like that, then why is it like that" type questions. I need to be ready for the next opportunity. No hard date, but urgency is real.

---

## 3-Year Sketch

I want to be the engineer who reasons about systems, not just implements them. I want to speak with conviction — even when wrong, I want to be confidently wrong for a clear reason, not vaguely right because I read it somewhere. I want to work at a company where the engineering complexity matches the ambition (Intuit-level and above).

---

## Current Status
- Last updated: 2026-04-11
- Quarterly quest: READY TO SET
