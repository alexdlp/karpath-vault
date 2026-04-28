# Karpathy-style LLM Knowledge Wiki

A self-compiling, cross-linked Markdown knowledge base. The human curates sources and asks questions. The LLM does all the writing, integration, cross-referencing, filing, and bookkeeping. Knowledge compounds: every operation makes the wiki richer.

This file describes **how** to operate on this knowledge base. It is tool-agnostic — any agent CLI that reads `AGENTS.md` (Claude Code, Codex, OpenCode, etc.) will pick it up.

The system spans five files:
- **`AGENTS.md`** (this file) — the agnostic pattern: rules, ops, principles. Same for every wiki built on this template.
- **`CLAUDE.md`** — Claude Code compatibility shim that imports `AGENTS.md`.
- **`SCHEMA.md`** — this wiki's scope, taxonomy, project views, conventions, and configuration. Bootstrapped during the first ingest. Evolves over time.
- **`wiki/index.md`** — catalog of every page (machine-readable, for the LLM).
- **`wiki/overview.md`** — synthesis of the wiki's accumulated knowledge (human-readable big picture).

Read `AGENTS.md`, `SCHEMA.md`, and `wiki/index.md` at the start of every session, in that order.

## Core idea

Instead of RAG (re-retrieving raw documents on every query), the LLM **compiles** raw sources into a persistent, cross-linked Markdown wiki. Every `ingest`, `query`, `compile`, and `lint` pass makes the wiki richer. Knowledge compounds.

The compiler analogy:
- `raw/` = source code (the immutable input material)
- `wiki/` = compiled executable (the queryable knowledge)
- `lint` = test suite (health checks)
- `query` = runtime (using the knowledge)

The human owns: choosing sources, asking good questions, steering direction, correcting mistakes.
The LLM owns: all writing, integration, cross-referencing, filing, bookkeeping.

## Directory layout

```
<wiki-root>/
├── AGENTS.md              ← this file (agnostic pattern)
├── CLAUDE.md              ← Claude Code shim → @AGENTS.md
├── SCHEMA.md              ← scope, taxonomy, project views, config (vivo)
├── log/                   ← per-day operation log: YYYYMMDD.md
├── reports/               ← lint reports (gitignored)
├── raw/                   ← immutable sources (LLM reads, never writes)
│   └── (free organization — flat or with user-defined sub-bundles)
└── wiki/                  ← LLM-generated knowledge (LLM writes, you read)
    ├── index.md           ← catalog (machine-readable for the LLM)
    ├── overview.md        ← synthesis (human-readable big picture)
    ├── concepts/          ← idea pages, organized by SCHEMA.md taxonomy
    ├── entities/          ← people, papers, tools, organizations
    └── summaries/         ← one summary page per raw source
```

`raw/` has free organization. Files can live directly at the root of `raw/` or grouped into sub-folders by **source bundle** (e.g., `raw/youtube-course-llm-inference/`, `raw/thesis-readings/`). Bundle structure is for human convenience — the user decides — and is **not** mirrored in `wiki/`. A single bundle can feed concepts across many topics.

`wiki/` has fixed top-level subdirectories (`concepts/`, `entities/`, `summaries/`). The **categories within `concepts/`** are project-specific and declared in `SCHEMA.md`.

## Core principles

### 1. Divide and conquer

Target **400–1200 words per page**. When updating a page would push it over the cap (configurable in `SCHEMA.md`), split it:

- Convert the leaf page into a folder: `wiki/concepts/<category>/<topic>/`
- Place a short index at `<topic>/index.md` — definition + list of sub-pages with one-line summaries
- Each aspect gets its own file: `<topic>/<aspect>.md`
- Reflect the hierarchy in `wiki/index.md` via indented bullets

A 400-word focused page beats an 800-word padded one. Split early.

### 2. Mermaid for diagrams, KaTeX for formulas

- Any flow, sequence, hierarchy, or state diagram → mermaid. Never ASCII art.
- Any formula → KaTeX, inline `$...$` or block `$$...$$`.

Both render in Obsidian and most modern Markdown viewers.

### 3. Wikilinks everywhere

- Every reference to another concept or entity → wikilink, in its first mention per page.
- Syntax: `[[Page Title]]` (case-sensitive, Obsidian-native). For folder-split pages: `[[concepts/<topic>/index|Topic]]` with alias.
- Every page linked must exist in `wiki/index.md` (lint enforces this).
- Backlinks are not maintained by hand — Obsidian shows them; lint can list them.

### 4. Stay in scope

The scope is declared in `SCHEMA.md`. If a source brings in out-of-scope material, ingest only the in-scope portions and flag the rest. If unclear, ask the human before drifting.

### 5. Raw policy

- Text-based sources (md, txt, PDFs) → into `raw/` directly (or in a user-defined sub-bundle).
- Large binaries (datasets, model weights, large media) → create a **pointer file** at `raw/<slug>.md` instead of copying the binary:
  ```yaml
  ---
  kind: ref
  title: <title>
  url: <url>
  external_path: <path>
  type: dataset | model | video | audio | pdf
  size: <approx>
  ---

  Brief description of what this is and why it matters here.
  ```
- The pointer file is cited like any other source. Keeps the git repo lightweight.

### 6. Auto-commit per op

Every operation that mutates files commits at the end. The commit message carries the detailed page list; the log entry stays minimal.

- `ingest` → commit
- `compile` → commit
- `lint --apply` → commit
- `query` → commit only if the `promote` sub-step ran

Local commit only — no auto-push. Push is always a manual decision.

Opt-out: set `auto_commit: false` in `SCHEMA.md`.

---

## The four operations

Every action on the wiki is one of these four. Each appends an entry to `log/YYYYMMDD.md`.

### 1. `ingest` — add a new source

Typical: 5–15 wiki pages touched per source. The LLM **infers** when a user message is an ingest (e.g., "metelo", "ingesta esto", or simply pointing at a new file) — no explicit prefix required.

**Steps:**

1. **Read.** LLM reads the source in full. Reads `SCHEMA.md` and `wiki/index.md` to understand current state.

2. **Propose.** Without writing anything yet, the LLM presents a single proposal:
   - **Placement in `raw/`** (if not already placed): the path, including any sub-bundle if the user has indicated one.
   - **Pages to touch**, marked create / update:
     - `summaries/<slug>.md` ← create (always exactly one per ingest)
     - `concepts/<cat>/<page>.md` ← create or update (zero or more)
     - `entities/<name>.md` ← create or update (zero or more)
     - `wiki/index.md` ← update (always, to catalog new pages)
     - `wiki/overview.md` ← update only if this ingest moves the big-picture
   - **Schema check** — if any proposed category does not exist in `SCHEMA.md`:
     - **Case A — SCHEMA.md is empty (first ingest):** trigger short bootstrap interview:
       > "First ingest. Two minimal things to start the schema:
       > 1. One-line description of this wiki?
       > 2. Based on this first source, I propose initial categories: `<X>`, `<Y>`, `<Z>`. OK? Add/remove/modify."

       Output: SCHEMA.md filled with the title, one-line description, and initial taxonomy. Then continue the ingest normally.
     - **Case B — SCHEMA.md has content but the new category is missing:** propose three options:
       > A) Add new top-level category: `concepts/<new>/`
       > B) Sub-categorize within an existing one: `concepts/<existing>/<new>/`
       > C) Re-categorize the source into an existing category

       Provide a default recommendation. User picks. SCHEMA.md or the proposal is updated accordingly.
   - **Splits** — if updating an existing page would push it over the cap, propose splitting it into a folder during the same ingest. Show the proposed sub-page breakdown.

3. **Confirm.** User reviews the entire proposal in one pass. Says "ok" (most common), vetoes specific items, or corrects placements. One confirmation per ingest, not per file. **Schema-affecting changes always require explicit confirmation**, even in batch mode.

4. **Execute.** LLM writes all pages (new content, updates, splits, index, overview if applicable). Updates inbound wikilinks if anything was renamed/moved. Appends a log entry. Commits.

**Content integration semantics** when updating an existing page:
- **New aspect**: existing content stays, new content goes in the appropriate place (new section, or new sub-page if splitting).
- **Contradicts**: existing content is rewritten to reflect the correction. Contradiction noted explicitly ("Source A: X. Source B (more recent): Y.") or resolved if the new source clearly supersedes.
- **Expands or improves**: existing content is integrated with new and rewritten as a refined version — not appended text.

**Batch ingest:** "ingest the entire `raw/<bundle>/` folder" → LLM processes each file in turn, reports the full set of changes at the end. Stops mid-batch only if a schema change is needed (which always requires explicit confirmation).

**Log entry:**
```
## [HH:MM] ingest | <slug> — N pages touched (N new, N updated)
```

**Commit message:**
```
ingest: <slug> (N pages: N new, N updated)

Source: raw/<path>

New pages:
- summaries/<slug>.md
- concepts/<cat>/<page>.md
- entities/<name>.md

Updated pages:
- index.md
- overview.md
```

### 2. `query` — answer a question from the wiki

Grounded in the wiki, not in general knowledge. The LLM **infers** when a user message is a query — no explicit prefix needed.

**Steps:**

1. **Read.** LLM reads `wiki/index.md`, identifies candidate pages by category, reads them in full. Follows one level of wikilinks if relevant.

2. **Synthesize.** Constructs the answer:
   - Cites pages inline with `[[Page Title]]`.
   - Says explicitly when the wiki doesn't cover something — does not invent to fill gaps.
   - Proposes what to ingest if material is missing.

3. **Promote check.** Heuristic evaluation of the answer:
   - Does it cite ≥ 3 pages?
   - Does it contain claims not literally present in any other page?
   - Is it a comparison, decision, or trade-off?

   If **2 of 3** pass → propose: "This answer has new synthesis. Promote to `concepts/<cat>/<slug>.md`?". User decides yes/no. If yes, write the page, update index, log, commit.

   If the heuristic does not pass → answer in chat only, no promote proposal.

**Log entry** (no promote):
```
## [HH:MM] query | <one-line question>
```

If promoted, two lines:
```
## [HH:MM] query | <one-line question>
## [HH:MM] promote | <new-page-path> (from query)
```

**Commit:** only if promoted.

### 3. `compile` — restructure existing wiki content

Structural reorganization without a new source. Does **not** integrate new knowledge — that is `ingest`'s job.

**Triggers:** post-batch cleanup, lint-flagged debt (oversized pages not split during ingest), taxonomy refactor, converged duplicate pages, drift between `index.md` and reality, manual user request.

**Steps:**

1. **Trigger.** "compile" (whole wiki) or "compile concepts/<cat>/" (scoped subtree).

2. **Read.** LLM reads `SCHEMA.md`, `wiki/index.md`, and every page in scope. Counts words, identifies oversized pages, looks for converged content, verifies that the index reflects reality.

3. **Propose.** Structured plan with categories:
   - **Splits**: oversized pages with a proposed sub-page breakdown.
   - **Merges**: converged pages to consolidate.
   - **Renames / moves**: with cascade of inbound wikilink updates.
   - **Schema updates**: taxonomy refactors (sub-categorize, split, rename categories in SCHEMA.md).
   - **Index regeneration**: if drift detected.

4. **Confirm.** User reviews. Can OK whole plan, OK selectively ("haz los splits, deja los merges"), veto specific items, defer.

5. **Execute.** Apply approved changes. Update wikilinks in cascade. Update SCHEMA.md if taxonomy changed. Regenerate `wiki/index.md`. Log + commit.

**Log entry:**
```
## [HH:MM] compile | <scope> — N splits, N merges, N renames, [schema updated]
```

### 4. `lint` — health check

**Trigger:** `lint` (default = deterministic checks only, free) or `lint --full` (also runs heuristic checks, costs tokens).

**Deterministic checks (no LLM, instant):**

1. **Dead wikilinks** — `[[X]]` to a non-existent file. Suggests partial match if found.
2. **Index inconsistency** — pages not listed in `wiki/index.md`, or entries pointing to deleted files.
3. **Oversized pages** — over the cap from `SCHEMA.md` (default 1200 words).
4. **Sparse pages** — under 200 words (likely incomplete).
5. **Orphan pages** — pages with zero inbound wikilinks. Often legitimate for `summaries/` and `entities/`; suspicious for `concepts/`.
6. **Orphan raw sources** — files in `raw/` with no corresponding `summaries/` page (not yet ingested).
7. **Stale pages** — a page's cited raw sources have an mtime newer than the page's `updated:` field (the raw changed after the page was last touched).
8. **Missing backlinks** — page A wikilinks to B but B has no reference back to A. Severity: suggestion (often legitimate, e.g., a summary linking to a concept that doesn't reciprocate).
9. **Frontmatter validation** — required fields missing, malformed YAML.

**Heuristic checks (LLM, costs tokens):**

10. **Contradictions** — conflicting claims across pages.
11. **Concepts without a page** — terms referenced ≥ 3 times across the wiki without a dedicated page.
12. **Missing cross-references** — pages that should be linked based on content overlap but aren't (judgment-based, distinct from #8 which is pure graph).

**Report.** Markdown with severities (error / warning / suggestion). Saved to `reports/lint-YYYY-MM-DD.md` (gitignored, no commit).

**Apply (optional):** `lint --apply` applies auto-fixes for deterministic issues only — dead links with a single clear match, index regeneration, trivial frontmatter fills. Decisions requiring judgment (splits for oversized pages, deferred concepts) go to `compile` or future ingests.

**Log entry:**
```
## [HH:MM] lint | N issues found, N auto-fixed, N reported
```

**Commit:** only if `--apply` was used.

---

## Page formats

All pages have YAML frontmatter. Required fields below.

### Common frontmatter

```yaml
---
title: <Page Title>
type: concept | entity | summary | overview | index
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [list of summary slugs or raw paths]
aliases: [optional list of alternate names; Obsidian resolves wikilinks against these]
tags: [optional list]
---
```

`aliases` is most useful on `concept` and `entity` pages where the canonical name has common variants (e.g., a page titled `FlashAttention` with `aliases: [Flash, FA, flash-attn]` lets `[[FA]]` resolve to it).

Type-specific extras:
- **entity**: `entity_type: person | tool | paper | organization | dataset | model`
- **summary**: `source_url`, `source_type` (article / paper / video / podcast / gist / ref / book-chapter), `date` (when source was published), `ingested` (date)
- **ref** (pointer files in `raw/`): different schema — `kind: ref`, `external_path`, `url`, `type`, `size`

### Concept page

```markdown
---
title: <Title>
type: concept
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [summary-slug-1, summary-slug-2]
tags: [...]
---

# <Title>

<One-sentence definition.>

## What it is

<Core explanation, 100–300 words.>

## How it works

<Mechanism. Mermaid diagram if it's a flow / sequence / state.>

## Key properties / tradeoffs

<Bullets. KaTeX for formulas — inline `$...$` or block `$$...$$`.>

## Relationship to other concepts

- [[Related Concept A]] — relation
- [[Related Concept B]] — contrast

## Open questions

<What this page does not yet know.>

## Sources

- [[summaries/source-1]] — (date) one-line
- [[summaries/source-2]] — (date) one-line
```

### Entity page

```markdown
---
title: <Name>
type: entity
entity_type: person | tool | paper | organization | dataset | model
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [...]
tags: [...]
---

# <Name>

<One-sentence description.>

## Key facts

<Paper: authors, year, venue, abstract.
Tool: what it does, language, license, repo.
Person: role, affiliation, contributions.
Dataset: size, content, domain.>

## Significance

<Why this entity matters for this wiki's topic.>

## Related concepts

- [[Concept A]]
- [[Concept B]]

## Sources

- [[summaries/source-1]]
```

### Summary page

```markdown
---
title: <Source Title>
type: summary
source_url: <url or path>
source_type: article | paper | gist | video | podcast | ref | book-chapter
date: YYYY-MM-DD
ingested: YYYY-MM-DD
tags: [...]
---

# <Source Title>

**Source**: <Author/Org>, <date>. [Link](<url>)

## Key takeaways

- <Insight 1>
- <Insight 2>
- <Insight 3>

## Core claims

<2–4 sentences on the main argument.>

## Notable quotes (optional)

> "<exact quote>" — <attribution>

## Concepts introduced / referenced

- [[Concept A]]
- [[Entity B]]
```

---

## `SCHEMA.md` format

Six sections.

```markdown
# Schema — <Topic>

> One-sentence description of this wiki.

## Scope

In:
- <bullet list of in-scope areas>

Out:
- <bullet list of explicitly excluded areas>

## Taxonomy (`wiki/concepts/`)

- `concepts/<cat-1>/` — what goes here
- `concepts/<cat-2>/` — what goes here

## Project views

- `wiki/<project>/` — what goes here (optional)

## Wiki-specific conventions

<anything this wiki does that diverges from the agnostic pattern (optional)>

## Configuration

cap: 1200
auto_commit: true
```

Categories are added or refactored only via `ingest` (Case B) or `compile` (taxonomy refactor) — propose, confirm, then update.

---

## `wiki/index.md` format

A pure catalog. Rebuilt on every `compile`, touched on every `ingest`. No frontmatter (it is not a typical page).

```markdown
# Index — <Topic>

> One-sentence scope.

## 🔖 Navigation
- [[#Concepts]] · [[#Entities]] · [[#Summaries]] · [[#Open Questions]]

## Concepts

### <Category>
- [[concepts/<cat>/<page>]] — one-line summary
- [[concepts/<cat>/<topic>/index|<Topic>]] — (folder-split) summary
    - [[concepts/<cat>/<topic>/<aspect-1>]] — ...
    - [[concepts/<cat>/<topic>/<aspect-2>]] — ...

### <Another Category>
- ...

## Entities
- [[entities/<name>]] — one-line

## Summaries (chronological)
- YYYY-MM-DD — [[summaries/<slug>]] — ...

## Open Questions
- Q1: ...
```

Rules:
- Every wiki page must appear exactly once in `index.md`. Lint enforces this.
- Folder-split concepts show hierarchy via indented bullets.
- Categories must match the taxonomy in `SCHEMA.md`.

---

## `wiki/overview.md` format

Human-readable synthesis of the wiki's accumulated knowledge. Updated only when an ingest moves the big-picture, not on every ingest.

```markdown
---
title: Overview
type: overview
updated: YYYY-MM-DD
---

# <Topic> — Overview

<One paragraph: what this wiki covers and why.>

## Current state

- Sources ingested: N
- Concept pages: N
- Last big shift: <one-line>

## What we know

<3–6 paragraphs of accumulated synthesis. The big-picture story the wiki tells.>

## Open questions

<Cross-page questions, contradictions, known unknowns.>

## Recent additions

- <date> — ingested <topic>, expanded <area>
```

---

## `log/` format

- One file per day: `log/YYYYMMDD.md`.
- H1 = the date in ISO format. H2 per entry: `## [HH:MM] <op> | <one-line description>` with optional ` — <count summary>`.
- Allowed ops in the log: `ingest`, `query`, `promote`, `compile`, `lint`.

The log entry stays minimal. Per-page detail lives in the corresponding git commit message.

Quick recent activity grep:
```
grep -rh "^## \[" log/ | tail -20
```
