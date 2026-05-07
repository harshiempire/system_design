# System Design Wiki — Schema

## Purpose
A personal knowledge base for system design, maintained by an LLM. The goal is not just to record what you've consumed — it's to surface gaps, test real understanding, and build a compounding map of how concepts connect.

## Directory Layout

```
goals/
  vision.md             # life compass — WHY you're doing this, what "done" looks like
  quarterly_quest.md    # 90-day goals + weekly action defaults
  weekly_review.md      # template for weekly reflection (15 min/week)
  reviews/              # one file per week: goals/reviews/week_YYYY-MM-DD.md

raw/
  videos/        # video transcripts you paste in
  articles/      # web articles (use Obsidian Web Clipper or paste manually)
  other/         # other sources (books, talks, etc.)

wiki/
  index.md       # auto-maintained master index (LLM owns this)
  concepts/      # one file per technical concept (caching, replication, etc.)
  patterns/      # design patterns (write-through, saga pattern, etc.)
  systems/       # real-world systems analyzed (how Kafka works, how Postgres indexes, etc.)

experiments/
  EXPERIMENTS.md        # how to use this directory + difficulty levels
  design_attempts/      # your first attempt at designing a system
  redesigns/            # revised version after critique

queries/         # Q&A sessions filed back — questions you asked, answers, and what they revealed about your gaps
```

## Conventions for Wiki Files

Every file in wiki/ should have:
- **One-line summary** at the top
- **Why it matters** — practical context, not textbook definition
- **How it works** — the mental model
- **Trade-offs** — nothing is free, always list the cost
- **Common mistakes** — what people get wrong
- **Connections** — links to related wiki files
- **Open questions** — things still unclear or worth digging into

## Workflows

### Set your goal (do this first, once)
1. Fill in `goals/vision.md` — answer the 4 questions honestly
2. Fill in `goals/quarterly_quest.md` — define what you'll achieve this quarter
3. Time-block the weekly actions in your calendar right now

### Weekly rhythm (every week, non-negotiable)
1. Watch 1 video → ingest into wiki
2. Do 1 design attempt in `experiments/`
3. Sunday: 15-min review using `goals/weekly_review.md` template

### Ingest a new source
1. Save transcript/article to `raw/`
2. Tell Claude: "Ingest `raw/videos/video_name.md` — update the wiki. Create or update any relevant concept/pattern pages. Update `wiki/index.md`. Flag any contradictions with existing wiki pages."

### Query the wiki
Tell Claude: "Search the wiki and answer: [your question]"
Then: "File the answer as a query in `queries/`"

### Lint the wiki
Tell Claude: "Lint the wiki — find shallow articles, missing connections, contradictions, and generate 5 questions I should be able to answer but probably can't."

### Test your understanding
Tell Claude: "Pick a concept from the wiki I've marked as understood. Quiz me on it — ask me to explain it from scratch, then compare my answer to the wiki and tell me what I got wrong or shallow."

### Do a design experiment
1. Pick a system from `experiments/EXPERIMENTS.md` (start with Level 1)
2. Set a 30-min timer. Write your design in `experiments/design_attempts/design_[system]_v1.md`
3. Tell Claude: "Critique this design. Where will it break? What did I miss?"
4. Revise in `experiments/redesigns/design_[system]_v2.md`
5. Add "When I used this" to any wiki articles you applied

## Understanding vs. Illusion of Understanding

You actually understand something when you can:
1. Explain it without notes
2. Apply it to a problem you haven't seen before
3. Explain the trade-offs and when NOT to use it
4. Connect it to at least two other concepts

Feeling like you understand after watching a video is not the same thing. Use the quiz workflow above to find out.
