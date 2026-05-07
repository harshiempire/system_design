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

queries/
  sessions/      # conversation learning sessions (Claude, ChatGPT, any AI, or human)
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

## Session File Format

Conversations with any AI (or a human) are more valuable than video notes — they expose *your specific gaps*, not generic knowledge. File them in `queries/sessions/YYYY-MM-DD_[topic].md`.

```markdown
---
date: YYYY-MM-DD
source: claude | chatgpt | gemini | human
topics:
  - concept-name          # plain slug, matches wiki filename
wiki_pages:
  - "[[page-name]]"       # Obsidian link to wiki/concepts/page-name.md
anchor: one line — the concrete thing (screenshot, number, real example) that made it click
---

## Prior model (what I thought before)
## Gaps exposed
- gap description → [[wiki-page#Exact Section Heading]]
## What made it click (the anchor)
## My mental model now (own words — no copy-paste from AI)
## Open threads
```

**Linking rules:**
- Each gap gets an inline `[[page#Section]]` link to the exact heading it touches
- `wiki_pages` in frontmatter = page-level links (for graph view)
- After filing a session, add a `## Sessions` block to each linked wiki page pointing back:
  ```markdown
  ## Sessions
  - [[session-filename]] — Source — one line summary of what it clarified
  ```

The "My mental model now" section must be written by the human in their own words. That's the only thing that confirms understanding vs. illusion of understanding.

## Instructions for Any AI Working in This Repo

### Before answering a system design question
1. Check `wiki/concepts/` for an existing page — anchor your answer to it, point out gaps
2. Check `queries/sessions/` for prior conversations on the topic — don't re-explain things already understood, build on them

### When the user pastes a conversation transcript
Ingest it as a session file:
1. Create `queries/sessions/YYYY-MM-DD_[topic].md` using the session format above
2. Add inline `[[page#Section]]` links to each gap in the session file
3. Add a `## Sessions` backlink block to each touched wiki page
4. Add a row to the `## Sessions` table in `wiki/index.md`
5. Increment the `💬 N` count in the Concepts table in `wiki/index.md` for each touched concept
6. Tell the user which "My mental model now" sections are blank and need their words

### When quizzing
- Check `queries/sessions/` for what's already been understood — don't repeat covered ground
- Use real examples from the user's own system (eksaq.in, HPC platform, ECS/RabbitMQ stack) as anchors wherever possible
- After the quiz, note what was tested and what gaps showed up — either in the session file or quiz journal

### When ingesting a raw video or article
1. Save transcript to `raw/`
2. Create or update relevant `wiki/concepts/` pages
3. Update `wiki/index.md`
4. Flag any contradictions with existing wiki pages

### Tone
- Direct, no flattery
- Use the user's real system as examples wherever possible — abstract explanations without anchors don't stick
- If a concept connects to something in their HPC/eksaq.in codebase, say so explicitly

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
Save transcript/article to `raw/`, then tell the AI:
> "Ingest `raw/videos/video_name.md` — update the wiki. Create or update any relevant concept/pattern pages. Update `wiki/index.md`. Flag any contradictions with existing wiki pages."

### Ingest a conversation
Paste the conversation, then tell the AI:
> "Ingest this conversation — file it as a session in `queries/sessions/`, identify which wiki pages it touches, and tell me what's blank in 'My mental model now'."

### Query the wiki
> "Search the wiki and answer: [your question]. File the answer as a session in `queries/sessions/`."

### Lint the wiki
> "Lint the wiki — find shallow articles, missing connections, contradictions, and generate 5 questions I should be able to answer but probably can't."

### Test your understanding
> "Pick a concept from the wiki. Quiz me — ask me to explain it from scratch, then compare my answer to the wiki and tell me what I got wrong or shallow."

### Do a design experiment
1. Pick a system from `experiments/EXPERIMENTS.md` (start with Level 1)
2. Set a 30-min timer. Write your design in `experiments/design_attempts/design_[system]_v1.md`
3. Tell the AI: "Critique this design. Where will it break? What did I miss?"
4. Revise in `experiments/redesigns/design_[system]_v2.md`

## Understanding vs. Illusion of Understanding

You actually understand something when you can:
1. Explain it without notes
2. Apply it to a problem you haven't seen before
3. Explain the trade-offs and when NOT to use it
4. Connect it to at least two other concepts

Feeling like you understand after watching a video is not the same thing. Use the quiz workflow to find out.
