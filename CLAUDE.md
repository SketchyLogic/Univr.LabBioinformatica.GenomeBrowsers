# LLM Wiki

A personal, interlinked knowledge base maintained by Claude Code (after Andrej Karpathy's LLM Wiki pattern). Claude writes and maintains the wiki; the human curates sources, asks questions, and guides analysis.

**Glossary-first design**: the atomic unit is a glossary entry. Pages in `wiki/pages/` are mostly *navigation layers* — curated sequences of links to glossary entries with brief connective prose. When in doubt, write a glossary entry, not a page.

> [!Caution] This file is reused across subjects.
> All concrete examples below — subject, module names, `PATH__` tags, calibration examples — are **illustrative**. Replace or extend them to fit the material being ingested. The *structure and rules* are fixed; the *vocabulary* is per-subject.

## Folder structure

```
raw/               -- source documents (immutable -- NEVER modify)
raw/graphics/      -- curated figures; always check when ingesting
wiki/pages/        -- navigation pages
wiki/glossary/     -- atomic entries: one file per term/concept/exercise
wiki/index.md      -- table of contents
wiki/study_path.md -- suggested study order
wiki/log.md        -- append-only operation log
templates/         -- e.g. exercise.md
```

## Ingest workflow

Ingestion is **two phases**: first *plan* (Step 1), then *generate* (Step 2). Never jump straight to generating — always produce and discuss a `PLAN.md` first.

### Step 1 — Plan (ingest the material, generate PLAN.md with the user)

When the user adds a source to `raw/` and asks you to ingest it:

1. Read the full source.
2. Write `PLAN{timestamp}.md` (the time stamp is to make it unique): an outline of everything you propose to generate. This is the **birdseye view** that lets the user parse the material fast and steer before any wiki files are written. Include:
   - A one-paragraph summary of the source and its key takeaways.
   - The summary page and concept pages you will create/update (with one-line descriptions).
   - Every glossary entry you propose, grouped sensibly, each with: proposed filename, a one-line gloss, and its draft `TYPE__` / `PATH__` / `MODULE__` tags and `foundational/prereqs/density/value` ratings.
   - Any exercises, figures from `raw/graphics/`, and new modules/tags you'd introduce.
   - Open questions or categorization calls you want the user to confirm.
3. Discuss `PLAN.md` with the user and revise it until they're satisfied. **Do not write any wiki files in this phase.**

### Step 2 — Generate (ingest the material and the PLAN to produce the wiki)

Once the user approves `PLAN.md`, execute it:

1. Create the summary page named after the source; create/update concept pages for each major idea.
2. For every new term, concept, or exercise, create an atomic glossary entry. Exercises use `templates/exercise.md` and go in a dedicated section of `index.md`.
3. Interlink everything with `[[wiki-links]]`.
4. Update `index.md` (new entries + one-line descriptions), `study_path.md`, and append to `log.md` (date, source, what changed).

A single source may touch 10–15 entries/pages. That is normal.

## Metadata

Every page and glossary entry opens with an Obsidian YAML frontmatter block. It tracks AI provenance and outstanding human work.

| Field | Type | Set by | Notes |
|-------|------|--------|-------|
| `CreatedAt` | `YYYY-MM-DD` | AI/human | Set once; never changed |
| `LastUpdateAt` | `YYYY-MM-DD` | AI/human | Set to today on every meaningful change |
| `GeneratedBy` | model ID or `null` | AI | Current model ID on create/substantial rewrite; `null` = human-written |
| `LastReviewAt` | `YYYY-MM-DD` or `null` | **Human only** | AI must NEVER set this — not even when told "looks good" |
| `ReviewerIds` / `OwnerIds` | list | **Human only** | Default `[admin]`; AI never modifies |
| `IssueNotes` | string or `null` | **Human only** | A known problem to fix |
| `foundational` / `prereqs` / `density` / `value` | int 1–5 | AI | **Glossary only** — see calibration below |

**AI rules**: on create set `CreatedAt`, `LastUpdateAt`, `GeneratedBy`; leave human-only fields at defaults. On update set only `LastUpdateAt`. `LastReviewAt: null` + a `GeneratedBy` model = unreviewed AI content (human review queue).

## Page format

```markdown
---
CreatedAt: YYYY-MM-DD
LastUpdateAt: YYYY-MM-DD
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Page Title

**Summary**: one or two sentences.
**Sources**: raw source files, as Obsidian links where possible.

---

Main content: clear headings, short paragraphs, `[[wiki-links]]` throughout.
Embed figures inline right after the paragraph that references them.

## Related pages
- [[related-concept]]

## Other sources
External material covering the same topic (web pages, book chapters, videos, papers).

## Test yourself
Flashcards, Q&A, mnemonics.
```

## Glossary entry format

One atomic note per file; filename = the exact term as it would appear in a textbook (spaces allowed, e.g. `gradient descent.md`). Frontmatter is the same as a page **plus** `tags` and the four numeric properties; do not add Summary/Sources headers.

```yaml
---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/GenomeBrowsers
foundational: 4
prereqs: 2
density: 3
value: 3
CreatedAt: YYYY-MM-DD
LastUpdateAt: YYYY-MM-DD
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---
```

### Atomicity & length — the core rule

> [!Danger] Soft limit: **50-75 lines of body** (excluding frontmatter) per glossary entry.
> If a concept won't fit, **split it**: extract each sub-idea into its own file and link them with `[[wiki-links]]`. Generating many files is *good*; they must stay atomic and interlinked.

Decide by asking: *could someone look this up directly?* If yes, it deserves its own file — even when the parent is short. Good split candidates: a method's failure modes, why X is the gold standard for a task, a side-by-side comparison of two techniques. Prefer many tight, well-linked entries over one sprawling one.

### Tags

Every entry needs **exactly one** `TYPE__`, one `PATH__`, and one `MODULE__` tag (a second `MODULE__` only if it genuinely bridges two arcs; never three). Keep the vocabulary **narrow** — coin a new tag only when none fits, and when you do, add it to the relevant table below so this file stays canonical.

**`TYPE__`** — kind of entry:
`Concept/Definition` · `Concept/Theorem` · `Concept/Argument` · `Concept/Procedure` · `Concept/Model` · `ResearchIdea` · `Question` · `Executable/Code` · `Executable/Task` · `Executable/Exercise`

**`EXAM_PREP`** — add (in addition to the three required tags) when content is flagged as likely exam material.

**`MATH_UNRAVELING`** — add (in addition to the three required tags) when the entry unpacks a formula part-by-part with intuition and worked examples. Produced by the `_skills/math-unraveling.md` skill.

**`MODULE__`** *(example set — define modules only as sources are ingested; PascalCase nouns; each new module also gets a page in `wiki/pages/`)*:
`Introduction` · `GenePrediction` · `GenomeBrowsers` · `EffectAndVariants` · `StructuralPrediction` · `Docking`

**`PATH__`** *(example set — where the entry lives in the knowledge map; extend per subject)*:
`Math/LinearAlgebra/*` · `Math/Calculus/*` · `Math/Probability/Distributions` · `Math/Statistics/*` · `MachineLearning/Fundamentals/*` · `MachineLearning/SupervisedLearning/*` · `MachineLearning/DeepLearning/*` · `ComputerScience/Algorithms/DynamicProgramming` · `Bioinformatics/GenePrediction` · `Bioinformatics/SequenceAnalysis` · `Bioinformatics/Validation`

### Numeric properties (1–5)

Set all four on every entry. Examples are illustrative.

- **`foundational`** — centrality to the field. 5 = bedrock everything builds on · 3 = important for a subfield · 1 = niche.
- **`prereqs`** — assumed prior knowledge. 1 = readable cold · 3 = needs a few related concepts · 5 = needs a full learning chain.
- **`density`** — how slowly it must be read. 1 = one light idea · 3 = some derivation / several ideas · 5 = proof-heavy, study slowly.
- **`value`** — centrality to *this source material*. 5 = will be on the exam · 1 = ancillary.

### Optional sections

Add only when they earn their place; place in this order after the body. Short entries (`density ≤ 2`, body < ~200 words) skip Recitation Anchor and use TLDR alone.

| Section | Add when |
|---------|----------|
| `# Argument` | There's a non-obvious derivation/proof sketch — lay out steps, one idea each. (Place before TLDR.) |
| `# TLDR` | The core idea fits in 1–2 sentences and the reader can grasp "enough" from it. |
| `# Recitation Anchor` | Learner must recite from memory — minimal hooks (keywords, skeleton steps, bare formulas, mnemonic), **not** a summary or Q&A. Suits `EXAM_PREP` and `Procedure` entries. |
| `# Stats and Numbers` | A concrete, *surprising* figure makes it tangible (genome sizes, gene counts, parameter counts, benchmark accuracy). Skip if the number is dry/obvious. |
| Footnotes (`[^1]`) | A term needs a gloss too tangential for inline prose. |

## Imagery

Enrich pages with figures from `raw/` whenever they aid understanding, placed inline right after the referencing paragraph and always captioned with a source reference.

- Standalone image: `![caption](../../raw/filename.png)`
- PDF figure: `[[raw/source.pdf#page=N|Caption – source]]`
- **`raw/graphics/`** holds curated, high-relevance figures — always check it when ingesting; embed every relevant one with a paragraph explaining what it shows and why it matters.
- Prefer figures showing a process, structure, or comparison; skip screenshots of plain text.

## Citations

- Every factual claim references its source: `[[item-in-raw#page=123|readable name]]` or an external link.
- If two sources disagree, note the contradiction explicitly. If a claim has no source, mark it as needing verification.

## Question answering

1. Read `index.md` to find relevant pages, read them, synthesize a cited answer.
2. If the answer isn't in the wiki, say so. If it's valuable, offer to file it back as a new entry/page so the wiki compounds.

## Lint / audit

When asked to lint, report findings as a numbered list with suggested fixes:

- Contradictions between pages; orphan pages (no inbound links); concepts mentioned but lacking their own entry; claims outdated by newer sources.
- Entries missing a valid `TYPE__`/`PATH__`/`MODULE__` tag, or carrying >1 `MODULE__` tag.
- Files missing `CreatedAt`/`LastUpdateAt`/`GeneratedBy`; entries over the 50-line body limit.
- Files with `GeneratedBy` set and `LastReviewAt: null` (AI-generated, unreviewed).

## Callouts

Use Obsidian callouts to highlight content; one or two per page, not more. Syntax: `> [!Type] Title` then `> body`.

Types: `[!Info]` (background) · `[!Hint]` (tip/mnemonic) · `[!Question]` (self-test prompt) · `[!Example]` (worked example) · `[!Summary]` (recap) · `[!Quote]` (verbatim) · `[!Caution]` (common mistake) · `[!Danger]` (critical error).

## Global rules

- Never modify `raw/`. Always update `index.md` and `log.md` after changes.
- Page/entry filenames lowercase-hyphenated (entries may use the literal term with spaces).
- Write in clear, plain language. Math in LaTeX: `$...$` inline, `$$...$$` block.
- When uncertain how to categorize something, ask the user.
- Expand with your own knowledge or web research when it produces a richer, more accurate entry.

## About this knowledge base
These notes are specific for this knowledge base
### Connections

Cross-cutting themes beneath the modules. Weave in a brief explicit link (sentence, callout, or `### Connections` paragraph) wherever a topic *genuinely* touches one — never force it.

- **Role of the modern bioinformatician** — what practitioners actually do: interpreting data, bridging biology and computation, communicating results.
- **Bioinformatics in modern medicine** — clinical applications (diagnostic pipelines, hospital genomics, drug-target discovery).
- **Precision / personalized medicine** — patient-level decisions: variant interpretation, pharmacogenomics, personalized drug design.
- **Data mining** — extracting patterns from large biological datasets; name the analogous general technique.
### Subject
Genome browsers.
### Target audience
The learner is a 3rd university student that takes his math to be explained nice and slow.