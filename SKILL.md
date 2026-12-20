---
name: manuscript-writing-kit
description: >-
  Draft, review, reorganize or polish academic manuscripts, theses and
  literature reviews, including Chinese 学位论文、文献综述、全文统稿、摘要、讨论与结论、章节论证、证据综合与学术润色.
  Use for manuscript style anchors, author comments, writing contracts,
  Zotero collection-based drafting, manuscript reference management,
  LaTeX/BibTeX workflows and citation verification. Skip ordinary
  correspondence, general research questions and unrelated code.
metadata:
  version: "1.12.0"
---

# Manuscript Writing Kit

**v1.12.0** — LaTeX + BibTeX manuscripts. **One entry; load modules by intent.**

Use implicit selection where supported or invoke explicitly. Read the module paths for the current intent before editing.

Guides: [README.md](README.md) · [README_zh.md](README_zh.md)

## Start with the requested outcome

Choose the deliverable, check the [authority order](#conflict-order-steady-state), then select the [modules](#routing-protocol).

| Requested outcome | Scope |
|---|---|
| Review, diagnosis, comparison or proposal | Give feedback or illustrative revisions in the response. Leave files unchanged. |
| Draft or revise text | Identify the target and apply the [editing modes](#modes-single-vocabulary). Follow any project approval requirements. |
| Create, audit or reorganize a writing contract | Use [contract maintenance](modules/contract/module.md#contract-maintenance). Change only authorized artifacts. |
| Check evidence, references, formatting or setup | Run the relevant pass below. Distinguish verification from permission to edit prose, library records or project settings. |

- For ordinary questions outside manuscript work, skip the workflow.
- Use the material provided. For project work, check the contract and abstract status when available. Prefer explicitly approved sections for the target chapter or genre, then settled nearby prose, then the introduction. Read the relevant anchor text before matching its style.
- An approved chapter can guide work while the abstract is provisional. Use the author’s confirmed research scope, terminology and outline. Keep unconfirmed claims provisional. See [chapter-first drafting](modules/bootstrap.md#chapter-first-drafting).
- Keep setup proportional. A pasted excerpt needs no project scaffold. State the relevant modules and scope briefly. Do not turn internal checks into a report unless requested.
- For literature-based drafting or evidence work, load [Zotero and manuscript references](modules/zotero.md) before selecting papers. Check the author’s matching collections first, even without an explicit citation request. Library writes require separate scope.

When a project contract includes a task index, check its current scope first and follow the relevant entries. Locate rules by purpose in custom layouts. Section numbers below refer to the kit template. Treat dated history as context for current decisions.

## Modes (single vocabulary)

| Mode | Also called | Confirm gate |
|------|-------------|--------------|
| **A** | language-only | No additional kit gate. Respect project and author limits. |
| **B** | structure-safe | **Required** — list edits, wait for OK, then apply |
| **C** | rewrite-with-guardrails | Required for meaning-affecting changes |

Infer scope from the request. Default to A only for unspecified polish. Drafting a new section under an approved outline does not reopen approval of that outline. Apply B/C gates to proposed changes to an existing structure or meaning.

An approval covers the stated scope. Apply a confirmed direction across that scope when examples illustrate it. Honor an explicit limit to selected passages. Ask before extending scope or changing scientific meaning.

## Routing protocol

Use the closest row and combine rows when the task spans them. For project writing, apply [contract principles](modules/contract/module.md). Read the active modules before the relevant pass. For a review, use their criteria without executing write steps. Use skill-relative paths for modules and project-relative paths for manuscript artifacts.

### Intent → modules

#### Writing and review

| Intent | Load |
|--------|------|
| Whole-manuscript review, multi-study integration, abstract, discussion, conclusion or supplementary material | [Whole manuscript](modules/whole-manuscript.md) and [argument](modules/argument.md). For revisions use [collaboration](modules/collaboration.md) and [polish](modules/polish.md). Follow the agreed verification scope, including source-only work. |
| Local wording or register (A) | [polish](modules/polish.md). Preserve the approved structure. |
| Assess an argument, plan or draft a section, restructure (B/C) | [argument](modules/argument.md), [collaboration](modules/collaboration.md), [polish](modules/polish.md) |
| Apply related author comments or reassess a broken argument | [Interpret revisions together](modules/collaboration.md#interpret-revisions-as-a-whole) and [reset the logic](modules/collaboration.md#logic-chain-reset) when needed. Use the writing row for the affected text. |
| Literature review, conceptual framing, synthesize or strengthen evidence | [argument](modules/argument.md), [synthesis](modules/synthesis.md), [polish](modules/polish.md). For structural edits also load [collaboration](modules/collaboration.md). |
| Section collaboration how-to | [modules/collaboration.md](modules/collaboration.md), [prompts/request-templates.md](prompts/request-templates.md) |

- **Scientific question.** When a measure or model outcome could obscure the question, [clarify its role](modules/argument.md#identify-the-scientific-question) before organizing evidence.
- **New or substantially revised literature review.** [Study the field](modules/synthesis.md#understand-the-field) before settling the outline. Build the [review sequence](modules/synthesis.md#review-sequence) around established findings and disputed interpretations. For a new review or full rewrite, default to [staged drafting](modules/synthesis.md#staged-drafting) unless the author specifies another workflow. Consult original sources throughout. In an uncited review, synthesize the field without examples or individual study accounts. Consider representative studies only during citation integration.
- **Wording alone.** Use the [paragraph check](modules/polish.md#paragraph-check) within Mode A. Keep settled claims and boundaries. A paragraph in a literature review may need only wording work.

#### Evidence and references

| Intent | Load |
|--------|------|
| Zotero collections, literature selection, bibliography maintenance | [modules/zotero.md](modules/zotero.md) |
| Citation integration or audit / `【cite:…】` | [modules/citation.md](modules/citation.md), [modules/zotero.md](modules/zotero.md), contract §4. Use the [evidence queue](modules/citation.md#evidence-queue) for parallel verification. |
| Resource comparison table | [modules/table-verify.md](modules/table-verify.md), contract terminology |

#### Project lifecycle and delivery

| Intent | Load |
|--------|------|
| New paper → freeze abstract | [modules/bootstrap.md](modules/bootstrap.md), [modules/environment.md](modules/environment.md), [modules/contract/module.md](modules/contract/module.md), [modules/contract/contract-template.md](modules/contract/contract-template.md) |
| Fill / revise writing contract | [modules/contract/module.md](modules/contract/module.md), [template](modules/contract/contract-template.md), optional [examples/example-contract.md](examples/example-contract.md) |
| New machine / compile / connector setup | [modules/environment.md](modules/environment.md) |
| IEEE compsoc journal format | [modules/venue/ieee-compsoc-journal.md](modules/venue/ieee-compsoc-journal.md) |
| Cover / submission letter | Optional companion `nature-writing` (if absent: plain LaTeX letter) |
| Extra Nature-leaning English | Optional companion `nature-polishing` (if absent: kit polish only) |

## Conflict order (steady-state)

After the abstract is **human-frozen**:

1. Abstract in main `.tex`
2. Project writing contract
3. Most relevant approved style anchor for the target scope
4. Target draft

**Before freeze:** agent may help scaffold and draft; must **not** fill contract §1–§4 story/contributions as final (see [bootstrap.md](modules/bootstrap.md)).

## Project artifacts (per paper)

| Artifact | Typical location |
|----------|------------------|
| Main `.tex` | User scope or contract §0 |
| Writing contract instance | `manuscript/WRITING_CONTRACT.md` |
| Master `.bib` | Beside `.tex` or `\bibliography{}` / `\addbibresource{}` |
| Frozen abstract | `\begin{abstract}...\end{abstract}` |

Use the modules as criteria for judgment. Let the scientific purpose, reader's needs and evidence determine the form. Examples illustrate choices under particular conditions. Keep manuscript-specific structures and author decisions in the project contract.

## Module index

| Path | Role |
|------|------|
| [modules/environment.md](modules/environment.md) | Cursor, LaTeX, Zotero |
| [modules/bootstrap.md](modules/bootstrap.md) | Chronology + freeze hard gate |
| [modules/collaboration.md](modules/collaboration.md) | Multi-pass + prompt grammar |
| [modules/contract/module.md](modules/contract/module.md) | Claim/naming SSOT framework |
| [modules/whole-manuscript.md](modules/whole-manuscript.md) | Thesis structure, contributions, abstract, synthesis and presentation |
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
