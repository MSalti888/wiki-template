# Wiki Template

A reusable starting point for building **Karpathy-pattern LLM wikis** — a structured, append-only knowledge base that an LLM can build, maintain, and reason from.

## What this is

This template gives you a domain-agnostic wiki skeleton you can clone and customise for any knowledge-management collection: investing, medical research, scientific literature, customer-support knowledge bases, personal study journals, anything.

Based on [Andrej Karpathy's LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), enriched with the structural conventions developed across two operational wikis:

1. **Mission Pegasus** — a 200+ page wiki for SDH-deficient GIST medical research
2. **Investor Wiki** — a wiki of investment principles drawn across multiple respected investors

The enrichments add concrete schema (YAML frontmatter, section template, citation format, confidence levels, superseded-claim convention) on top of Karpathy's bare three-layer architecture.

## How to use

1. **Clone this repo**:
   ```
   gh repo clone <your-fork> my-new-wiki
   cd my-new-wiki
   ```

2. **Customise `CLAUDE.md`** — replace the `[PLACEHOLDER]` markers with your domain-specific content:
   - `[DOMAIN_NAME]` — what you're building a wiki about
   - `[OWNER_CONTEXT]` — relevant background about whoever this wiki serves
   - `[CATEGORIES_TABLE]` — the wiki categories specific to your domain (with prefixes)
   - `[INTEGRATION_POINTS]` — what other systems read or feed this wiki
   - `[SAFETY_NOTES]` — domain-specific safety rules (e.g., medical, financial, legal)

3. **Drop your first source documents into `raw/`** — papers, letters, books, transcripts, statements

4. **Open the wiki folder with Claude Code** and start ingesting:
   ```
   cd my-new-wiki && claude
   ```
   Claude reads the CLAUDE.md, understands the methodology, and helps you build the wiki from the raw sources.

5. **Optional but recommended**: also store your wiki in iCloud Drive (or another cloud-sync service) for cross-device access. Keep this private GitHub repo for version history.

## Three-layer architecture

```
raw/          Immutable source documents. NEVER modify.
wiki/         LLM-generated markdown pages. The LLM owns these entirely.
CLAUDE.md     Schema governing structure, conventions, and workflows.
index.md      Content-oriented catalog of all wiki pages, organized by category.
log.md        Append-only chronological record of all wiki operations.
```

## Page template

Every wiki page follows this YAML-frontmatter + sections template:

```markdown
---
id: category_snake_case_name
title: Human Readable Title
category: <one of your declared categories>
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [list of raw/ filenames or short citations]
related: [list of other wiki page ids]
---

## Summary
2-3 sentence overview.

## Key Facts
Numbered list. Each fact is one testable / actionable information unit.
Cite sources with [filename] or [author_year].

## Open Questions
What we don't know yet. Drives future ingestion.

## Cross-References
[[page_id]] [[other_page_id]]
```

Domains that benefit from action-oriented signals (e.g. investing, decision-support) often add two more sections:

```markdown
## When this fires (signal section)
Specific conditions under which this principle / framework applies.

## When this fails (anti-signal section)
Conditions where applying this principle leads to wrong conclusions.
```

## Core workflows

### Ingest
New file lands in `raw/` → LLM reads it, creates / updates relevant wiki pages, updates `index.md`, appends to `log.md`. Single source typically touches 5–15 wiki pages.

### Query
User asks a question → LLM searches the wiki, synthesizes an answer with citations, files valuable responses back as new wiki pages, appends to `log.md`.

### Lint
Periodic health check → contradictions, stale claims, orphan pages, gaps. Findings appended to `log.md`.

## Conventions

- **Filenames**: `category_snake_case.md`
- **Citations from raw documents**: `[source_filename]`
- **Citations from books / articles**: `[author_year]`
- **Citations from journals**: `[DOI:xxx]` or `[PMID:nnnnn]` or `[SSRN:xxxxxxx]`
- **Cross-references between wiki pages**: `[[page_id]]`
- **Superseded claims**: `~~old claim~~ → new claim [source]`
- **Confidence levels**: `(unconfirmed)`, `(historical only)`, `(theoretical)`, `(regime-dependent)`, `(preclinical only)` — adapt to your domain

## Safety rules (general)

1. **NEVER delete raw/ files** — they are immutable source documents
2. **NEVER delete wiki pages** — mark deprecated with frontmatter `status: deprecated` if outdated
3. **Two-place backup** — primary location (e.g. iCloud) + private git remote for version history
4. **Before any batch operation** — `git status` and commit pending changes first
5. **Sensitive data** — if your wiki contains personal, medical, financial, or proprietary data, the GitHub repo MUST be private

## Attribution

- Andrej Karpathy — original LLM Wiki methodology (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- Mission Pegasus — operational implementation that proved out the schema enrichments at scale (200+ pages)
