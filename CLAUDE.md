# Scholarise — project spec

Scholarise turns ML research papers into the full paper, readable section by section at the
reader's level. This file is the agreed spec. Follow it in every session. If a task conflicts
with it, stop and ask rather than diverge silently. Update this file when a decision changes.

## Product

- Reader reads the FULL paper, section by section, at one of five levels, easiest to hardest:
  `5YR` (curious 5-year-old) → `HS` (15-year-old) → `UNI` (university student new to ML)
  → `SWE` (software engineer) → `ORIGINAL` (the paper's exact text).
- A level slider sets every section. Each section has its own Easier / Harder control that
  overrides the slider for that section only (steps along the order above). Moving the slider
  clears the per-section overrides. Last slider level is remembered in localStorage.
- Technical terms are highlighted (first occurrence per section only). Tapping one opens a
  right-hand side panel (bottom sheet on phones): definition, level buttons for the
  definition's difficulty, "Learn first" links to prerequisite terms, and a back link.
- The paper's own figures, tables and equations appear in the right sections.
- Add a paper by pasting an arXiv link (main path) or uploading a PDF.
- Launch library: 10 landmark ML papers, fully pre-generated and human-reviewed, starting
  with "Attention Is All You Need" (arXiv 1706.03762).
- NOT now (do not build, do not add hooks for): accounts, saved papers, reading progress,
  poster/slide photos, video explainers, social features, paid plans.

## Quality bar

- Less is more: almost no text outside the paper itself. No marketing copy, taglines,
  onboarding blurbs or empty-state prose in the app.
- Brand tokens (define once as CSS variables / Tailwind theme; never hard-code elsewhere):
  violet `#8B5CF6`, deep violet `#6D28D9`, lavender `#C4B5FD`, midnight `#100A1F`,
  off-white `#F8F6FF`, muted `#6B7280`. Manrope for headings, Inter for text (self-hosted
  via `next/font`).
- One narrow reading column (~68ch). Mobile first. Fast: reader page is statically
  rendered; target LCP < 1.5s on a mid-range phone over 4G, JS for the reader < 80 KB gz.
- Accessible: keyboard operable controls, visible focus, WCAG AA contrast, panel is a
  proper dialog/complementary region.

## Stack

| Part | Choice |
|---|---|
| Web | Next.js (App Router, TypeScript, React Server Components), Tailwind CSS |
| Hosting (web) | Vercel |
| Database | Postgres on Supabase |
| File storage | Supabase Storage (figures, raw sources, published paper bundles) behind CDN |
| Pipeline | Python 3.12 package (`pipeline/`), `anthropic` SDK, `uv` for deps |
| Pipeline runtime | Local CLI / GitHub Actions for the launch library; a Docker worker on Fly.io for user-submitted papers (milestone 3) |
| Math | KaTeX, rendered at build time to static HTML (no client math JS) |
| Tests | pytest (pipeline), Vitest + Testing Library (web), Playwright (e2e, phone + desktop viewports) |
| CI | GitHub Actions: lint, typecheck, unit tests, e2e against a fixture bundle |

Repo layout:
```
web/            Next.js app (reader, library, add-paper, internal review pages)
pipeline/       Python: ingest, parse, generate, validate, publish
pipeline/tests/fixtures/  saved arXiv sources + recorded LLM responses (no live calls in tests)
db/migrations/  SQL migrations (Supabase CLI)
packages/bundle-schema/   JSON Schema + TS types for the paper bundle (shared contract)
```

## Data model (Postgres)

- `papers`: id, slug, arxiv_id, arxiv_version, title, authors (jsonb), abstract, license,
  source_kind (`arxiv_html` | `ar5iv` | `latex` | `pdf`), source_url, status
  (`queued` | `ingesting` | `generating` | `validating` | `review` | `published` | `failed`),
  reviewed (bool), published_bundle_path, pipeline_version, timestamps.
- `paper_sources`: paper_id, kind, storage_path, sha256, fetched_at. Raw inputs are kept.
- `sections`: id, paper_id, parent_id, ordinal, number (e.g. "3.2.1"), title, anchor,
  kind (`prose` | `passthrough` — references/acknowledgements are passthrough: shown as
  source at every level, never generated), source_blocks (jsonb, see Blocks).
- `section_versions`: id, section_id, level (`5yr` | `hs` | `uni` | `swe`), blocks (jsonb),
  model, prompt_version, input_hash, checks (jsonb results), status (`draft` | `flagged` |
  `approved`), is_current. Unique (section_id, level) where is_current.
- `figures`: id, paper_id, label, caption_blocks, storage_path, width, height, alt.
- `equations`: id, paper_id, label, latex, html (pre-rendered KaTeX).
- `terms` (global glossary, shared across papers): id, slug, name, aliases (text[]).
- `term_definitions`: term_id, level (`5yr` | `hs` | `uni` | `swe` | `original`), body,
  model, prompt_version, status. Unique (term_id, level).
- `term_prerequisites`: term_id, prereq_term_id, ordinal. Must stay acyclic.
- `paper_terms`: paper_id, term_id (which glossary terms this paper uses).
- `jobs`: Postgres queue (id, paper_id, kind, status, attempts, error, run_after; claimed
  with `FOR UPDATE SKIP LOCKED`).
- `llm_calls`: paper_id, purpose, model, input/output/cache tokens, cost_usd, request_id.
  Every API call is logged here.

Blocks (the shared content format, in `packages/bundle-schema`): an ordered list of
`paragraph` (inline nodes: `text`, `em`, `strong`, `code`, `math` (latex), `term`
(term slug + surface text), `cite`, `ref`), `equation` (equation id), `figure` (figure id),
`table` (sanitized HTML from source), `list`, `algorithm`. Generated versions use the same
blocks and may only reference figure/equation/term ids that exist.

Published paper bundle: one immutable JSON file per paper version
(`bundles/{slug}/{bundle_version}.json`) containing metadata, sections with all levels,
figures, equations, and every glossary term the paper references (plus prerequisite
closure) at all 5 levels. The reader is served from bundles only, never from live DB
queries; readers never trigger generation.

## Ingestion

1. Resolve arXiv id + version; fetch metadata and license from the arXiv API.
2. Source preference (stop at the first that parses cleanly):
   arXiv native HTML (`arxiv.org/html/{id}`) → ar5iv HTML → our own LaTeXML run on the
   e-print LaTeX tarball → PDF extraction. All are kept in `paper_sources`.
3. Parse LaTeXML HTML into sections and blocks following the paper's real structure.
   Display equations keep their LaTeX; figures come from the source (convert PDF/EPS
   figures to SVG or WebP); tables stay as sanitized HTML.
4. PDF uploads: extract text/structure (PyMuPDF), crop figures, and use Claude to
   transcribe equations to LaTeX from page images. PDF-derived ORIGINAL is best effort and
   marked as such in the DB (`source_kind = pdf`).
5. ORIGINAL is always the parsed source text. It is never generated or edited by a model.

## Generation

- Claude API via the official `anthropic` Python SDK. Default model `claude-opus-5-5`
  with adaptive thinking; effort set explicitly per call type. Model id lives in one
  config constant. Launch-library runs use the Message Batches API (50% cheaper) with
  prompt caching (full paper + rules as the cached prefix).
- Generate once per paper and store. Idempotent: `input_hash` = hash(source blocks,
  prompt version, model, level); unchanged inputs are never regenerated.
- Steps:
  1. Term extraction: one call over the full paper → candidate terms with aliases, merged
     into the global glossary (reuse existing terms by slug/alias).
  2. Glossary: one call per new term → definitions at all 5 levels + prerequisites chosen
     only from the glossary list supplied in the prompt. New prerequisites become new terms;
     repeat until closed. The `original` level is a precise expert definition; where the
     paper itself defines the term, quote it.
  3. Sections: one call per (section, level) for the 4 generated levels. Input: the
     section's source blocks, the full paper for context, the paper's term list. Output:
     structured JSON blocks (structured outputs) with term/figure/equation markers.
  4. Highlighting in ORIGINAL is deterministic alias matching, not generated.
- Prompts live in `pipeline/prompts/`, versioned; bump `prompt_version` on any change.

## Factuality rules (enforced, not just prompted)

- Every version is generated from the section's source text. Claims about the paper must
  be supported by the source. Background explanation and analogies are allowed; new
  numbers, results, names, datasets or dates are not.
- Automatic checks on every generated version (a failure means regenerate with the failure
  fed back, max 2 retries, then `flagged` for human review):
  - Numbers: every number in the output (digits, decimals, %, scientific notation, number
    words with units/scales like "eight GPUs", "million") must appear in the section source
    or the paper source, either exactly or as an explicit rounding of a source number.
  - References: every figure/equation/term id exists; UNI and SWE include every display
    equation of the section; no figure is referenced that the section does not own.
  - Entities: capitalised names/datasets/model names must appear in the source or glossary.
  - Faithfulness judge: a separate Claude call lists the output's claims and labels each
    supported / unsupported against the source; any unsupported claim fails.
  - Length bounds per level, and schema validity.
- Glossary completeness gate: every term marked anywhere (any level, ORIGINAL included)
  has approved definitions at all 5 levels; every prerequisite exists in the glossary with
  all 5 levels; prerequisite graph is acyclic. Enforced in the publish step and by a test
  that runs over every bundle in CI. A paper cannot be published if this fails.
- Launch-library papers are human-reviewed in an internal side-by-side review page
  (source vs. level, with check results) before publish.

## Engineering rules

- Small commits, each leaving the app working (tests green, web builds). Never commit a
  broken main/feature branch.
- Tests for: ingestion/parsing (fixture sources), every validator, glossary gate,
  generation orchestration (recorded LLM responses, no network in tests), reader main
  interactions (slider, Easier/Harder, term panel, level buttons in panel, Learn first and
  back, figures/equations rendered) in Playwright on a phone viewport.
- Secrets only in env vars / platform secret stores, never in the repo. `.env.example`
  documents names.
- Every Claude API call goes through one client wrapper that logs to `llm_calls`.

## Milestones

1. **Attention Is All You Need, end to end.** Pre-generated, reviewed, every feature
   working, deployed at a public URL. Steps: scaffold + CI + deploy empty reader →
   ingest/parse 1706.03762 → ORIGINAL reader with figures/equations → glossary pipeline +
   term panel → section generation + validators + slider/Easier/Harder → review page +
   human review → publish bundle, mobile/perf polish, e2e, production deploy.
2. **Launch library.** Remaining 9 papers (license-checked), library page, pipeline
   hardening for appendices/tables/algorithms, cost report per paper.
3. **Add by arXiv link.** Queue + Fly.io worker, progress view, dedupe (existing papers
   served from storage), spend caps and rate limits.
4. **PDF upload.**
5. Later: accounts, saved papers, reading progress, then the rest of the "not now" list.

## Open decisions (update when decided)

- Generation model: Opus 5.5 (default) vs. Sonnet 5.5 (about half the cost).
- Default slider level for first-time readers (proposed: UNI).
- Licensing: confirm each launch paper's license permits reproducing full text and figures;
  replace or get permission for any that do not.
- User-submitted (unreviewed) papers: shown with a small "unreviewed" marker or not.
- Abuse/spend control for public arXiv submissions before accounts exist.
- Domain name.
