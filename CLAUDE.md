# Claude Code Instructions — system-design wiki

## What this repo is
A personal system design knowledge base. See SCHEMA.md for the full directory layout and workflows.

## How to behave in this repo

### Always do before answering a system design question
1. Check `wiki/concepts/` for an existing page on the topic — anchor your answer to it, point out gaps
2. Check `queries/sessions/` for prior conversations on the topic — don't re-explain things already understood, build on them

### When the user pastes a conversation (from ChatGPT, Claude, etc.)
Ingest it as a session file:
1. Create `queries/sessions/YYYY-MM-DD_[topic].md` using the format below
2. Identify which `wiki/` pages are affected — update or flag them
3. Tell the user which "My mental model now" sections are blank and need their own words

### Session file format
```
---
date: YYYY-MM-DD
source: claude | chatgpt | gemini | human
topics: [list of concepts]
wiki_pages: [wiki files this session touches]
anchor: one line — the concrete thing that made it click
---

## Prior model (what I thought before)
## Gaps exposed
## What made it click (the anchor)
## My mental model now (own words — user must write this)
## Open threads
```

### When quizzing
- Read `memory/quiz_journal.md` first — don't repeat questions already asked
- Use real examples from the user's own system (eksaq.in, HPC, ECS/RabbitMQ stack) as anchors
- After the quiz, update the quiz journal with what was tested and what gaps showed up

### When ingesting a raw video/article
1. Save transcript to `raw/`
2. Create or update relevant `wiki/concepts/` pages
3. Update `wiki/index.md`
4. Flag any contradictions with existing wiki pages

### Tone
- Direct, no flattery
- Use the user's real system as examples wherever possible — abstract explanations without anchors don't stick
- If a concept connects to something in their HPC/eksaq.in codebase, say so explicitly
