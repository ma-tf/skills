---
name: scrivener
description: Audit docs against codebase. Flag stale content, gaps, conflicts, quality issues. Codebase-agnostic. Use after changes affecting public API, architecture, behaviour, terminology. Run standalone.
---

# Scrivener

Audit project docs against codebase. Agent supplies truth from recent code
work or exploration. Produces structured report. Does not edit docs.

## Workflow

### Phase 0 — Explore (standalone)

Launch explore subagent. Return:
- High-level packages/modules & responsibilities
- Exported public API (commands, flags, types, functions, interfaces)
- Current state of documented features
- Recent changes outrunning docs

Keep result as codebase truth. Post-implementation: skip — agent knows changes.

### Phase 1 — Discover docs

List `docs/` + root `*.md`. Subdirectory = doc category. File under `docs/`
= user-facing doc. Root `*.md` (README, CONTRIBUTING) = user-facing docs.

### Phase 2 — Audit

Read each doc. Evaluate against codebase truth across all 7 categories.
Collect findings.

### Phase 3 — Report

Write inline structured report:

```markdown
## Scrivener Report

### STALE
- README.md: lists removed CLI flag

### GAP
- README.md: new command not in usage section

### CONFLICT
- docs/setup.md and docs/install.md: describe different versions

### AMBIGUOUS
- docs/guide.md: "token" used for auth and API keys

### STRUCTURAL
- docs/advanced.md: install instructions duplicated from docs/quickstart.md
- docs/quickstart.md: opens with advanced install before one-liner

### POLISH
- docs/guide.md: line 42 — "recieve" → "receive"

### UNWIELDY
- docs/reference.md: 500+ lines covering API, config, troubleshooting
```

Omit empty categories.

---

## Category definitions

### STALE

Doc describes behaviour no longer matching codebase.

**Canonical:** "Doc says X, code does Y."

**Examples:** Removed flag still referenced; renamed package uses old name.

**Detect:** Compare every factual claim (flags, defaults, names, keys) against
codebase truth. Different = STALE.

**Not:** Unclear content — that is POLISH or AMBIGUOUS.

---

### GAP

Feature, concept, behaviour exists in codebase but no doc covers it.

**Canonical:** "Code has X but no doc mentions it."

**Examples:** New CLI flag undocumented; new package not in architecture doc.

**Detect:** Walk codebase truth elements (flags, packages, states, types,
config keys). Each appears in ≥1 relevant doc?

**Not:** Internal impl details with no user-facing or architectural
significance.

---

### CONFLICT

Two docs contradict each other, or doc contradicts ADR.

**Canonical:** "Doc A says X, doc B says not-X."

**Examples:** README says `--port` defaults 8080, docs/config says 9090.

**Detect:** Cross-reference statements about same thing across docs.
Disagreement on fact = CONFLICT.

**Not:** Different from agent's preference — standard is internal consistency.

---

### AMBIGUOUS

Term used inconsistently across docs, or language read multiple ways.

**Canonical:** "Term X means Y in one doc, Z in another."

**Examples:** "service" = microservice in one doc, OS daemon in another.

**Detect:** Track domain terms across docs. Same term in contexts implying
different meanings = AMBIGUOUS. Use glossary if exists.

**Not:** Incorrect content (STALE). Vague but harmless language.

---

### STRUCTURAL

Content in wrong file or at wrong depth for audience — two subtypes:

**Cross-doc:** "X belongs in Y, not Z." / "X duplicated in Y and Z."
**Progressive disclosure:** Common path buried under edge-case details. All
info at one depth, serving no audience well.

**Examples:** Install steps in README and CONTRIBUTING; quickstart opens with
advanced install before one-liner; config reference mixes 5 common keys with
30 rarely-changed ones.

**Detect:** Scan for cross-doc duplication and content mismatched to doc
purpose. For progressive disclosure: identify primary audience + common task.
Common path appears first within ≤3 paragraphs? Advanced content separated
(subsections, collapsible, sibling pages) rather than inline?

**Not:** Short single-purpose docs with no layering need. UNWIELDY = too
large; STRUCTURAL = wrong position regardless of length.

---

### POLISH

Surface-level quality issues.

**Canonical:** "File:line — specific issue."

**Examples:** Misspelled word; broken anchor link; missing language on
codeblock; trailing whitespace.

**Detect:** Run `markdownlint` and `aspell`/`hunspell` if available. Otherwise
review manually.

**Not:** Content errors — those are STALE, GAP, or CONFLICT.

---

### UNWIELDY

Doc too large, dense, or mixed purpose.

**Canonical:** "X.md covers Y distinct concerns over N lines."

**Examples:** 500+ line glossary mixing defs with impl notes; README
containing all docs (install, usage, API, contributing) instead of linking
sub-docs.

**Detect:** Examine doc over ~500 lines. Examine doc covering >1 audience
(user + contributor + architect) without per-audience decomposition.

**Not:** Long but well-structured doc where each section serves one audience.

---

## General rules

1. **One finding per line.** Each line = file path + specific discrepancy.
2. **Order by severity within category.** STALE about public API > STALE
   about internal detail.
3. **Do not edit files.** Output is report — nothing more.
4. **Omit empty categories.**
5. **All empty:** "No discrepancies found."
6. **Verify first, report second.** Do not start report until all docs read
   and evaluated.
