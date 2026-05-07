# Quarterly Quest — Q2 2026 (April 11 → July 11)

## The Quest

**By July 11, I can redesign my own company's HPC report generation system from scratch — explaining every decision from first principles — and design 3 standard systems cold in under 30 minutes each.**

This is not abstract. You already built HPC. You already found bugs in it. By the end of this quarter, you should be able to design it *correctly* from the ground up, and explain why every choice is better than the alternative.

---

## Phase 1: Build the Foundation (RECALIBRATED — May 3 → May 17)

**What happened:** 3 weeks lost (Apr 11 → May 3). Restarting May 3.
**What's already done:** Wiki articles exist for videos 1–3 and videos 10–11 from previous sessions.
**Goal:** Finish remaining videos. Fill wiki gaps. Then move to Phase 2.

| Week | Videos | Wiki articles to produce |
|------|--------|------------------------|
| Week 1 (May 3–10) | Videos 4–8 (catch up) | whatever concepts emerge per video |
| Week 2 (May 10–17) | Videos 9, 12–14 + remaining | retries, exponential_backoff, distributed_tracing, CDN, bloom_filter |

**End of Phase 1 check (May 17):** Can you explain every concept in the wiki without looking at it? Lint + quiz.

---

## Phase 2: Apply It (RECALIBRATED — May 17 → June 14)

**Goal:** 4 design experiments. This is where knowledge becomes judgment.

| Week | Design | Why this one |
|------|--------|-------------|
| Week 5 | URL shortener (Level 1) | Simple. Forces you to think about DB choice, caching, key generation. |
| Week 6 | Rate limiter (Level 1) | Directly relevant to API work. Uses concepts you already know. |
| Week 7 | Notification system (Level 2) | Combines async + queues + fan-out. Very close to your HPC work. |
| Week 8 | Instagram feed (Level 2) | Caching + fan-out + read-heavy. Different trade-offs than your work. |

**Each week:**
1. 30 min: design attempt (no notes)
2. Get it critiqued
3. Revise
4. Update wiki with "When I used this"

---

## Phase 3: The Capstone (RECALIBRATED — June 14 → July 11)

**Goal:** Redesign HPC from scratch. Then do 2 cold mock designs.

**Week 9–10: HPC Redesign**
You know this system better than anyone. Redesign the entire report generation pipeline from scratch:
- Why microservices vs monolith for this scale (2K students, 4 schools)?
- The report generation worker: queue + persistent worker vs Lambda vs queue + Lambda — which one and WHY?
- When does the current architecture break? At 10x users? 100x?
- What would you change if you had to rebuild it today?

Write this as `experiments/design_attempts/design_hpc_v2.md`. This is your capstone.

**Week 11–12: Cold mock designs**
Pick 2 systems from Level 2/3. 30-min timer. No notes. Record yourself explaining out loud if you can.

---

## Weekly Defaults (time-block these NOW)

| Slot | Action | Duration |
|------|--------|----------|
| [ pick a day ] | Watch video + ingest into wiki | 1 hour |
| [ pick a day ] | Design experiment OR quiz session | 45 min |
| Sunday evening | Weekly review (goals/weekly_review.md) | 15 min |

Total: ~2 hours/week. That's it. Consistency beats volume.

---

## The Rule

Don't skip the design experiments to watch more videos. Videos feel productive but they're passive. The experiments are where you build the muscle that lets you say "this is the right choice because X" instead of "might be, could be."

---

## Progress Tracker

| Week | Date | Video ingested | Design done | Weekly review |
|------|------|---------------|-------------|---------------|
| 0 | Pre-start | Video 10 ✓ | — | — |
| 0 | Pre-start | Video 11 ✓ | — | — |
| 1 | Apr 11–18 | ❌ skipped | ❌ skipped | ❌ skipped |
| 2 | Apr 18–25 | ❌ skipped | ❌ skipped | ❌ skipped |
| 3 | Apr 25–May 2 | ❌ skipped | ❌ skipped | ❌ skipped |
| — | May 3 | RESTART | | |
| P1W1 | May 3–10 | | | |
| P1W2 | May 10–17 | | | |
| P2W1 | May 17–24 | | | |
| P2W2 | May 24–31 | | | |
| P2W3 | May 31–Jun 7 | | | |
| P2W4 | Jun 7–14 | | | |
| P3W1 | Jun 14–21 | | | |
| P3W2 | Jun 21–28 | | | |
| P3W3 | Jun 28–Jul 11 | | | |

---

## End-of-Quarter Review
*(Fill in July 11)*

- Can I redesign HPC and explain every choice?
- Can I design 3 systems cold in 30 minutes?
- Do I still say "might be, could be" or do I say "because X"?
- What's the quest for Q3?
