# Karpathy-style LLM Wiki

> A self-compiling, cross-linked Markdown knowledge base. You curate sources and ask questions. The LLM does the bookkeeping. Knowledge compounds.

This template implements the pattern Andrej Karpathy sketched in his [LLM Wiki gist](https://gist.github.com/karpathy/1dd0294ef9567971c1e4348a90d69285), refined into an agent-agnostic operating spec. Drop your sources into `raw/`. The LLM compiles them into structured `concepts/`, `entities/`, and `summaries/` pages, all interlinked via wikilinks. Ask questions; get answers grounded in your accumulated knowledge.

---

## Why this exists

Most AI tools work like RAG: upload documents, ask a question, the model retrieves chunks and re-derives the answer every time. Knowledge does not accumulate. The next question starts from scratch.

This pattern flips that relationship. The LLM reads each source **once**, then **compiles** it into a persistent, cross-linked Markdown wiki — adding to existing concept pages, creating new entity pages, flagging contradictions, integrating new findings into the synthesis already there. Every new source enriches the wiki. Every question is grounded in the corpus you have already built.

The mental model is a compiler:

| Layer | Role |
|---|---|
| `raw/` | Source code — immutable, you curate |
| LLM | Compiler — reads sources, writes wiki |
| `wiki/` | Compiled artifact — queryable, cross-linked |
| `lint` | Test suite — health checks |
| `query` | Runtime — using the knowledge |

You own: choosing good sources, asking good questions, steering direction.
The LLM owns: writing, integration, cross-referencing, filing, bookkeeping.

---

## Quick start

1. **Clone this template** as your new wiki and `cd` into it.
2. **Open it with any agent CLI** that reads `AGENTS.md` — Claude Code, Codex, OpenCode, and so on.
3. **Drop your first source** into `raw/` (a Markdown file, a PDF, a transcript, anything text-based).
4. **Tell the agent**: `ingest raw/<your-file>`.

The agent walks you through a brief one-time bootstrap — describe the wiki in a sentence, propose a few initial categories. Then it ingests the source: writes a summary, creates the relevant concept and entity pages, updates the index and overview, and auto-commits the result. One source typically touches 5–15 pages.

5. **Ask questions**. The agent answers from the wiki, citing pages with `[[wikilinks]]`. If the answer crystallizes new synthesis, the agent will offer to save it back as a concept page — your queries compound into the wiki too.

That is the entire workflow.

---

## What is in the box

```
.
├── AGENTS.md          # Agent operating spec — read by every CLI
├── CLAUDE.md          # Claude Code shim → AGENTS.md
├── SCHEMA.md          # This wiki's scope, taxonomy, configuration (evolves)
├── log/               # Per-day operation log: log/YYYYMMDD.md
├── raw/               # Your source documents — you own this layer
├── reports/           # Lint reports (gitignored)
└── wiki/              # Compiled knowledge — the LLM owns this layer
    ├── index.md       # Catalog: every page listed once (machine-readable)
    ├── overview.md    # Synthesis: the big-picture story (human-readable)
    ├── concepts/      # Idea pages, organized by SCHEMA.md taxonomy
    ├── entities/      # People, papers, tools, organizations
    └── summaries/     # One summary page per source in raw/
```

`raw/` has free organization. Drop files at the root, or group them into sub-bundles by source (`raw/youtube-course-llm-inference/`, `raw/thesis-readings/`). Bundles are for your convenience; the wiki does not care how you organize the input layer.

`wiki/concepts/` is structured by **categories** declared in `SCHEMA.md`. The categories are project-specific (e.g., `concepts/hardware/`, `concepts/kernels/` for an HPC wiki) and grow with the wiki rather than being designed upfront.

---

## The four operations

Every interaction with the wiki is one of these:

### `ingest` — add a source

You point the agent at a file in `raw/`. The agent reads it and **proposes** a set of pages to create or update — summaries, concept pages, entity pages, index, overview. You confirm in a single pass; it executes and commits.

Two safeguards keep the system disciplined:

- When updating an existing page would push it over the 1200-word cap, the agent proposes **splitting that page into a folder of focused sub-pages as part of the same ingest**. No silent debt accumulation.
- When the proposal would create a category that does not exist in `SCHEMA.md`, the agent **pauses and asks** whether to add it. The taxonomy never drifts silently.

When the same concept is touched by a new source, the agent integrates rather than appends — rewriting sections to reflect contradictions, expansions, or refinements. The wiki gets richer, not longer.

### `query` — ask the wiki

You ask a question. The agent reads `index.md`, identifies relevant pages, and synthesizes an answer with `[[wikilink]]` citations. The agent is **grounded** — if the wiki does not cover something, it says so and proposes what to ingest, rather than inventing.

When the answer contains durable synthesis (a cross-page comparison, a trade-off explanation, a non-obvious connection), the agent offers to **promote** it into a wiki page. Your explorations compound into the corpus instead of disappearing into chat history.

### `compile` — restructure

When a page has grown unwieldy, when two pages have converged on the same topic, or when a category is overflowing, run `compile`. The agent reads the target subtree, proposes splits, merges, renames, and taxonomy refactors, and applies them with cascading wikilink updates. Pure structural reorganization — no new sources, no new content.

### `lint` — health check

`lint` runs nine deterministic checks for free (broken wikilinks, oversized pages, sparse pages, orphan pages, orphan raw sources, stale pages, missing backlinks, malformed frontmatter, index drift) and produces a Markdown report.

`lint --apply` auto-fixes the trivial ones (dead links with a clear match, regenerating the index, filling in missing frontmatter fields).

`lint --full` additionally runs three LLM-judgment checks (contradictions across pages, frequently-mentioned concepts without a dedicated page, missing cross-references that would be obvious to a human reader).

---

## Customizing for your domain

`SCHEMA.md` is the file that makes this wiki *yours*. It declares:

- **What this wiki is about**, in one sentence.
- **Scope**: what's in, what's deliberately out.
- **Taxonomy**: the categories of `concepts/`.
- **Project views** (optional): folders like `wiki/courses/<course>/` or `wiki/thesis/` for project-specific structure that links into concepts and entities.
- **Configuration**: page length cap, auto-commit toggle.

You do not fill `SCHEMA.md` upfront. The first ingest walks you through the minimal bootstrap — title plus two to four initial categories. Everything else grows organically: when a new source needs a category that does not exist, the agent asks before adding it. The schema co-evolves with your understanding of the domain.

---

## Recommended stack

- **Any agent CLI** that reads `AGENTS.md`. Claude Code is the most common; Codex, OpenCode, and others also work. All four operations behave the same regardless of agent.
- **[Obsidian](https://obsidian.md)** as the viewer. The wiki is a folder of Markdown with `[[wikilinks]]`, mermaid diagrams, and KaTeX formulas — Obsidian renders all of this natively. Graph view is the best way to see how your knowledge connects.
- **Git**. The wiki is plain Markdown; every operation auto-commits with a structured commit message that carries the per-file detail. Reverting a bad ingest is `git revert <commit>`.

---

## Design principles

A few opinionated choices worth surfacing, because they shape the experience:

- **The human curates; the LLM bookkeeps.** You do not write wiki pages by hand. The LLM does. Your job is choosing sources and asking questions.
- **Propose, then execute.** Every mutating operation shows a structured plan and waits for confirmation. No silent writes.
- **Schema discipline.** New categories in `concepts/` are never created unilaterally. The taxonomy in `SCHEMA.md` is a contract.
- **Length cap with structural relief.** Pages are capped at 1200 words. When updates would breach the cap, the page splits into a folder. A 400-word focused page beats an 800-word padded one.
- **Wikilinks everywhere, mermaid for diagrams, KaTeX for formulas.** No ASCII art, no inline image-based math.
- **Append-only log, atomic git commits.** Every operation leaves a trail. The log is human-skimmable; the commit message carries the per-page detail.

---

## Credits

The core pattern is from [Andrej Karpathy](https://gist.github.com/karpathy/1dd0294ef9567971c1e4348a90d69285):

> "The LLM writes and maintains the wiki; the human reads and asks questions. The wiki is a persistent, compounding artifact."

This template synthesizes ideas from several community implementations of that pattern:

- [llm-wiki-skill](https://github.com/lyhang/llm-wiki-skill) (Lewis Liu) — the four-op spec, the propose-confirm-execute mechanic, the divide-and-conquer length cap.
- [karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki) (Astro-Han) — cascade updates during ingest, the deterministic-vs-heuristic lint distinction.
- [llm-wiki-karpathy](https://github.com/balukosuri/llm-wiki-karpathy) (Balu Kosuri) — `overview.md` as a living synthesis page.
- [claude-memory-compiler](https://github.com/coleam00/claude-memory-compiler) — the compiler metaphor, the lint check catalog, aliases in frontmatter.

The connection to Vannevar Bush's [Memex](https://en.wikipedia.org/wiki/Memex) is acknowledged: a personal, curated knowledge store with associative trails between documents. The part Bush could not solve was who would do the maintenance. Now we have an answer.

---

## License

MIT.
