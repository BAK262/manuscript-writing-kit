---
name: manuscript-writing-kit
description: >-
  Draft, review, reorganize or polish academic manuscripts, theses and
  literature reviews, including Chinese 学位论文、文献综述、章节论证、证据综合与学术润色.
  Use for manuscript style anchors, author comments, writing contracts,
  Zotero collection-based drafting, manuscript reference management,
  LaTeX/BibTeX workflows and citation verification. Skip ordinary
  correspondence, general research questions and unrelated code.
metadata:
  version: "1.10.0"
---

# Manuscript Writing Kit

**v1.10.0** — LaTeX + BibTeX manuscripts. **One entry; load modules by intent.**

Use implicit selection where supported or invoke explicitly. Read the module paths for the current intent before editing.

Guides: [README.md](README.md) · [README_zh.md](README_zh.md)

## Start with the requested outcome

- Distinguish read-only feedback, drafting new material, and edits to existing text. Review requests leave files unchanged. For ordinary questions outside manuscript work, skip the workflow.
- Use the material provided. For project work, check the contract and abstract status when available. Prefer explicitly approved sections for the target chapter or genre, then settled nearby prose, then the introduction. Read the relevant anchor text before matching its style.
- An approved chapter can guide work while the abstract is provisional. Use the author’s confirmed research scope, terminology and outline. Keep unconfirmed claims provisional. See [chapter-first drafting](modules/bootstrap.md#chapter-first-drafting).
- Keep setup proportional. A pasted excerpt needs no project scaffold. State the relevant modules and scope briefly. Do not turn internal checks into a report unless requested.
- For literature-based drafting or evidence work, load [Zotero and manuscript references](modules/zotero.md) before selecting papers. Check the author’s matching collections first, even without an explicit citation request. Library writes require separate scope.

## Project artifacts (per paper)

| Artifact | Typical location |
|----------|------------------|
| Main `.tex` | User scope or contract §0 |
| Writing contract instance | `manuscript/WRITING_CONTRACT.md` |
| Master `.bib` | Beside `.tex` or `\bibliography{}` / `\addbibresource{}` |
| Frozen abstract | `\begin{abstract}...\end{abstract}` |

Use the modules as criteria for judgment. Let the scientific purpose, reader's needs and evidence determine the form. Examples illustrate choices under particular conditions. Keep manuscript-specific structures and author decisions in the project contract.

## Routing protocol

Use the closest row and combine rows when the task spans them. For project writing, apply [contract principles](modules/contract/module.md). Read the active modules before the relevant pass. Use skill-relative paths for modules and project-relative paths for manuscript artifacts.

### Intent → modules

| Intent | Load |
|--------|------|
| New machine / compile / connector setup | [modules/environment.md](modules/environment.md) |
| Zotero collections, literature selection, bibliography maintenance | [modules/zotero.md](modules/zotero.md) |
| New paper → freeze abstract | [modules/bootstrap.md](modules/bootstrap.md), [modules/environment.md](modules/environment.md), [modules/contract/module.md](modules/contract/module.md), [modules/contract/contract-template.md](modules/contract/contract-template.md) |
| Fill / revise writing contract | [modules/contract/module.md](modules/contract/module.md), template; optional [examples/example-contract.md](examples/example-contract.md) |
| Section collaboration how-to | [modules/collaboration.md](modules/collaboration.md), [prompts/request-templates.md](prompts/request-templates.md) |
| Assess an argument, plan or draft a section, restructure (B/C) | [argument](modules/argument.md), [collaboration](modules/collaboration.md), [polish](modules/polish.md) |
| Literature review, conceptual framing, synthesize or strengthen evidence | [argument](modules/argument.md), [synthesis](modules/synthesis.md), [polish](modules/polish.md). For structural edits also load [collaboration](modules/collaboration.md). |
| Local wording or register (A) | [polish](modules/polish.md). Preserve the approved structure. |
| Citation integration or audit / `【cite:…】` | [modules/citation.md](modules/citation.md), [modules/zotero.md](modules/zotero.md), contract §4. Use the [evidence queue](modules/citation.md#evidence-queue) for parallel verification. |
| Resource comparison table | [modules/table-verify.md](modules/table-verify.md), contract terminology |
| IEEE compsoc journal format | [modules/venue/ieee-compsoc-journal.md](modules/venue/ieee-compsoc-journal.md) |
| Cover / submission letter | Optional companion `nature-writing` (if absent: plain LaTeX letter) |
| Extra Nature-leaning English | Optional companion `nature-polishing` (if absent: kit polish only) |

When a model outcome or measure could obscure the scientific question, [clarify its role](modules/argument.md#identify-the-scientific-question) before organizing the evidence. For new literature reviews and substantive rewrites, [study the field](modules/synthesis.md#understand-the-field) before settling the outline. Organize the [review sequence](modules/synthesis.md#review-sequence) around what research has established and where interpretations differ. For a full rewrite or new review, default to [staged drafting](modules/synthesis.md#staged-drafting) unless the author specifies another workflow. In an uncited review, synthesize the field without examples or individual study accounts. Consult original sources throughout. Consider representative studies only during citation integration. For wording alone, use the [paragraph check](modules/polish.md#paragraph-check) within Mode A. Keep the author's settled claims and boundaries.

## Conflict order (steady-state)

After the abstract is **human-frozen**:

1. Abstract in main `.tex`
2. Project writing contract
3. Most relevant approved style anchor for the target scope
4. Target draft

**Before freeze:** agent may help scaffold and draft; must **not** fill contract §1–§4 story/contributions as final (see [bootstrap.md](modules/bootstrap.md)).

## Modes (single vocabulary)

| Mode | Also called | Confirm gate |
|------|-------------|--------------|
| **A** | language-only | Not required |
| **B** | structure-safe | **Required** — list edits, wait for OK, then apply |
| **C** | rewrite-with-guardrails | Required for meaning-affecting changes |

Infer scope from the request. Default to A only for unspecified polish. Drafting a new section under an approved outline does not reopen approval of that outline. Apply B/C gates to proposed changes to an existing structure or meaning.

## Module index

| Path | Role |
|------|------|
| [modules/environment.md](modules/environment.md) | Cursor, LaTeX, Zotero |
| [modules/bootstrap.md](modules/bootstrap.md) | Chronology + freeze hard gate |
| [modules/collaboration.md](modules/collaboration.md) | Multi-pass + prompt grammar |
| [modules/contract/module.md](modules/contract/module.md) | Claim/naming SSOT framework |
| [modules/argument.md](modules/argument.md) | Section purpose, argument diagnosis, linked feedback |
| [modules/synthesis.md](modules/synthesis.md) | Literature synthesis, evidence boundaries and depth |
| [modules/polish.md](modules/polish.md) | Prose targets, modes A/B/C |
| [modules/citation.md](modules/citation.md) | Cite workflow + parallelism tiers |
| [modules/zotero.md](modules/zotero.md) | Collection discovery, evidence checks, bibliographies and scoped library changes |
| [modules/table-verify.md](modules/table-verify.md) | Table row verify |
| [modules/venue/](modules/venue/) | Venue notes |
| [examples/](examples/) | Worked examples including [Chinese revision comparisons](examples/revision-judgment-zh.md) |
| [prompts/request-templates.md](prompts/request-templates.md) | Request skeletons |
| [CHANGELOG.md](CHANGELOG.md) | Version history |
