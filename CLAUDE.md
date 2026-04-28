# [DOMAIN_NAME] Wiki — CLAUDE.md

> **TEMPLATE NOTE**: This is a customisable schema. Replace `[PLACEHOLDER]` markers with your domain-specific content before using. See `README.md` for the full template guide.

## What This Is

A persistent, compounding knowledge wiki for [DOMAIN_NAME] — following the [Karpathy LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). The LLM builds and maintains the wiki. The human (`[OWNER_NAME]`) curates sources, reviews content, and asks the right questions. Source documents in `raw/` are immutable — never modify them.

## Owner / Domain Context

[OWNER_CONTEXT — e.g. patient details, investor profile, researcher background, customer support team scope. Include enough for the LLM to do its job. Don't include secrets / credentials — those belong in environment variables, not in CLAUDE.md.]

## Three-Layer Architecture

```
raw/          Immutable source documents. NEVER modify.
              [DOMAIN-SPECIFIC EXAMPLES — e.g. papers, letters, transcripts, statements]

wiki/         LLM-generated markdown pages. The LLM owns these entirely.
              [DOMAIN-SPECIFIC CONTENT — e.g. principles, mechanisms, entities, frameworks]

CLAUDE.md     This file — schema governing structure, conventions, and workflows.
index.md      Content-oriented catalog of all wiki pages, organized by category.
log.md        Append-only chronological record of all wiki operations.
```

## Wiki Categories

Replace this table with your domain's categories. Use a `prefix_` convention so filenames are sortable and category is obvious from the filename alone.

| Category | Prefix | Scope |
|---|---|---|
| **[CATEGORY_1]** | `[prefix_1]_` | [What kind of pages live here] |
| **[CATEGORY_2]** | `[prefix_2]_` | [What kind of pages live here] |
| ... | ... | ... |

## Page Format

Every wiki page follows this template:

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
2-3 sentence overview. The first thing a reader (or LLM) sees.

## Key Facts
Numbered list. Each fact is one testable / actionable information unit.
Cite sources with [filename] or [author_year].

## Open Questions
What we don't know yet. Drives future research and ingestion.

## Cross-References
[[page_id]] [[other_page_id]]
```

[OPTIONAL: domains that benefit from action-oriented signals — e.g. investing, decision-support, diagnostic — often add `## When this fires` and `## When this fails` sections to specific page categories. Document them here if you adopt this pattern.]

## Core Workflows

### Ingest (new source → wiki updates)

When a new file lands in `raw/`:

1. Read the source completely
2. Identify which wiki pages need updating or creating
3. Update existing pages with new facts (append, don't overwrite — mark superseded claims with strikethrough)
4. Create new pages for entities / concepts not yet covered
5. Update `index.md` with any new pages
6. Append to `log.md`: `## [YYYY-MM-DD] ingest | source_filename | pages affected`

Single source typically touches 5-15 wiki pages.

### Query (question → synthesized answer)

1. Search relevant wiki pages
2. Synthesize answer with citations to wiki pages
3. If the answer reveals a gap, create or update a wiki page
4. Append to `log.md`: `## [YYYY-MM-DD] query | question summary | pages consulted`

### Lint (periodic health check)

1. Check for contradictions between pages
2. Flag stale claims (evidence superseded by newer sources)
3. Find orphaned pages (no cross-references in or out)
4. Identify gaps (categories with too few pages relative to expectation)
5. Append to `log.md`: `## [YYYY-MM-DD] lint | findings summary`

## Conventions

- **Filenames**: `category_snake_case.md`
- **Citations from raw documents**: `[source_filename]`
- **Citations from books / articles**: `[author_year]`
- **Citations from journals**: `[DOI:xxx]` or `[PMID:nnnnn]` or `[SSRN:xxxxxxx]` — adapt to your domain
- **Cross-references between wiki pages**: `[[page_id]]`
- **Superseded claims**: `~~old claim~~ → new claim [source]`
- **Confidence levels**: Tag uncertain claims with `(unconfirmed)`, `(historical only)`, `(theoretical)`, `(preclinical only)`, etc. — adapt to your domain

## Integration Points

[Document any external systems that read or feed this wiki — e.g. paper-surveillance bots, decision-support tools, downstream analysis pipelines. List the integration shape (read-only / read-write / batched / streaming).]

## Safety Rules

1. **NEVER delete raw/ files** — they are immutable source documents
2. **NEVER delete wiki pages** — mark deprecated with frontmatter `status: deprecated` if outdated
3. **Two-place backup discipline**:
   - Primary location (e.g. iCloud Drive, Dropbox) — for cross-device access
   - Private GitHub repo — for version history
   - `git push` after every ingest or major authoring session
4. **Before any batch operation**, run `git status` and commit pending changes first
5. **Sensitive data discipline**: if this wiki contains personal, medical, financial, or proprietary data, the GitHub repo MUST be private. Never push sensitive content to a public repo.
6. [DOMAIN-SPECIFIC SAFETY — e.g. for medical wikis: clinical decisions require human verification; for financial wikis: no auto-execution; for research wikis: don't fabricate citations]
