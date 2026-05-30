---
name: scrivener
description: Audit project documentation against the codebase, flagging stale content, gaps, conflicts, and quality issues. Codebase-agnostic — works for any language or project structure. Use after code changes that affect documented behaviour, or run standalone at any time.
---

# Scrivener

Audit project documentation against the codebase. Agent supplies truth from
recent code work or an exploration phase. Produces a structured report of
findings. Does not edit docs.

## Workflow

### Phase 0 — Explore (if standalone)

Launch explore subagent to return:
- High-level packages/modules and their responsibilities
- Exported public API (commands, flags, types, functions, interfaces)
- Current state of documented features
- Recent changes that may have outrun docs

Keep result as codebase truth. Post-implementation: skip — agent knows what
it changed.

### Phase 1 — Discover docs

List `docs/` at repo root + root `*.md` files. Each subdirectory = document
category. Each file directly under `docs/` = user-facing doc. Root `*.md`
files (README, CONTRIBUTING) = user-facing docs.

### Phase 2 — Audit

Read each doc file. Evaluate against codebase truth across all 7 categories.
Collect findings.

### Phase 3 — Report

Write inline structured report:

```markdown
## Scrivener Report

### STALE
- README.md: lists a CLI flag that was removed

### GAP
- README.md: new command not listed in usage section

### CONFLICT
- docs/setup.md and docs/install.md: describe different versions

### AMBIGUOUS
- docs/guide.md: "token" used for both auth and API keys

### STRUCTURAL
- docs/advanced.md: install instructions duplicated from docs/quickstart.md
- docs/quickstart.md: opens with advanced install from source before the one-liner

### POLISH
- docs/guide.md: line 42 — "recieve" → "receive"

### UNWIELDY
- docs/reference.md: 500+ lines covering API, config, and troubleshooting
```

Omit empty categories.

---

## Category definitions

### STALE

Doc describes behaviour no longer matching the codebase.

**Canonical form:** "Doc says X, code does Y."

**Examples:** Removed flag still referenced; renamed package uses old name.

**How to detect:** Compare every meaningful claim (flags, defaults, names,
keys) against codebase truth. Different truth = STALE.

**Not STALE:** Unclear content — that is POLISH or AMBIGUOUS.

---

### GAP

Feature, concept, or behaviour exists in codebase but has no doc coverage.

**Canonical form:** "Code has X but no doc mentions it."

**Examples:** New CLI flag undocumented; new package not in architecture doc.

**How to detect:** Walk codebase truth elements (flags, packages, states,
types, config keys) and check each appears in ≥1 relevant doc.

**Not GAP:** Internal impl details with no user-facing or architectural
significance.

---

### CONFLICT

Two docs contradict each other, or a doc contradicts an ADR.

**Canonical form:** "Doc A says X, doc B says not-X."

**Examples:** README says `--port` defaults 8080, docs/config says 9090.

**How to detect:** Cross-reference statements about the same thing across
docs. Disagreement on factual statement = CONFLICT.

**Not CONFLICT:** Different from agent's preference — standard is internal
consistency, not subjective quality.

---

### AMBIGUOUS

Term used inconsistently across docs, or language read multiple ways.

**Canonical form:** "Term X means Y in one doc, Z in another."

**Examples:** "service" = microservice in one doc, OS daemon in another.

**How to detect:** Track domain terms across docs. Same term in contexts
implying different meanings = AMBIGUOUS. Use glossary if one exists.

**Not AMBIGUOUS:** Incorrect content (STALE). Vague but harmless language.

---

### STRUCTURAL

Content in wrong file or at wrong depth for its audience — two subtypes:

**Cross-doc:** "X belongs in Y, not Z." / "X duplicated in Y and Z."
**Progressive disclosure:** Common path buried under edge-case details.
All info at one depth, serving no audience well.

**Examples:** Install steps in README and CONTRIBUTING; quickstart opens with
advanced install before the one-liner; config reference mixes 5 common keys
with 30 rarely-changed ones.

**How to detect:** Scan for cross-doc duplication and content mismatched to
doc purpose. For progressive disclosure: identify primary audience + common
task, check that common path appears first within ≤3 paragraphs. Check
whether advanced content is separated (subsections, collapsible sections,
sibling pages) rather than inline.

**Not STRUCTURAL:** Short single-purpose docs with no layering need. UNWIELDY
= too large to find anything; STRUCTURAL = wrong position regardless of
length.

---

### POLISH

Surface-level quality issues.

**Canonical form:** "File:line — specific issue."

**Examples:** Misspelled word; broken anchor link; missing language on
codeblock; trailing whitespace.

**How to detect:** Run `markdownlint` and `aspell`/`hunspell` if available.
Otherwise review manually.

**Not POLISH:** Content errors — those are STALE, GAP, or CONFLICT.

---

### UNWIELDY

Doc too large, too dense, or too mixed in purpose to be useful.

**Canonical form:** "X.md covers Y distinct concerns over N lines."

**Examples:** 500+ line glossary mixing definitions with impl notes; README
containing all docs (install, usage, API, contributing) instead of linking
to sub-docs.

**How to detect:** Examine any doc over ~500 lines. Examine any doc covering
>1 audience (user + contributor + architect) without per-audience
decomposition.

**Not UNWIELDY:** Long but well-structured doc where each section serves one
audience.

---

## General rules

1. **One finding per line.** Each line = file path + specific discrepancy.
2. **Order by severity within category.** STALE about public API > STALE
   about internal detail.
3. **Do not edit any file.** Output is the report — nothing more.
4. **Omit empty categories.**
5. **If all categories empty:** "No discrepancies found."
6. **Verify first, report second.** Do not start report until all docs read
   and evaluated.
