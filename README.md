# Manuscript Writing Kit

[![English](https://img.shields.io/badge/lang-English-0b57d0)](README.md)
[![简体中文](https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-c41e3a)](README_zh.md)

Academic writing with LaTeX and BibTeX, from manuscript setup and section drafting to Zotero literature selection, citation checks and literature tables.

[Cases 13–17](examples/revision-judgment-zh.md#case-13) illustrate how the scientific question guides the organization of evidence and the limits of inference.

**Version:** 1.12.0 · [CHANGELOG](CHANGELOG.md) · [License](LICENSE) · Agent entry: [SKILL.md](SKILL.md)

[Choose the deliverable](SKILL.md#start-with-the-requested-outcome) · [Find the relevant modules](SKILL.md#routing-protocol) · [Maintain a contract](modules/contract/module.md#contract-maintenance)

During [citation verification](modules/citation.md#evidence-queue), dispatch independent tasks as slots open. The parent checks gaps, reconciles evidence across paragraphs and integrates approved changes.

For a new review or full rewrite, [draft in stages](modules/synthesis.md#staged-drafting). Consult classic and recent primary sources before and during writing. The uncited draft presents the complete field-level synthesis without examples or individual study accounts. After approval, verify each claim, insert citations and introduce a representative study only where it clarifies the argument. An explicit request for a cited draft takes precedence.

For chapter revisions, use the [review sequence](modules/synthesis.md#review-sequence) to check the argument, update evidence and group citations by finding. The [paragraph check](modules/polish.md#paragraph-check) preserves substantive transitions during wording edits.

## Install

Keep one physical clone in the shared skills directory discovered by your host. If it already exists, check local changes before updating. Use the same clone across compatible hosts.

```bash
git clone https://github.com/BAK262/manuscript-writing-kit.git ~/.agents/skills/manuscript-writing-kit
```

For Windows PowerShell use "$HOME/.agents/skills/manuscript-writing-kit" as the destination. Keep SKILL.md at the root. The kit permits automatic selection for matching writing requests on supported hosts. Explicit invocation is still available.

## Workstation

| Layer | Suggestion |
|-------|------------|
| Edit & build | IDE + extensions: **Visual Studio Code** or a variant such as **Cursor**; LaTeX build/preview extension; local TeX (`pdflatex` / `bibtex` or your project engine) |
| Chat editing | Any agent that can read and edit the project; load this pack in the session (e.g. `/manuscript-writing-kit`, or your host’s equivalent) |

Paths in the modules are project-root relative unless contract §0 says otherwise.

## Getting started

State the scope and desired outcome in your own words. Include the manuscript location for project work. [Request templates](prompts/request-templates.md) are optional. For chapter-first drafting, record approved sections and target scope in contract §0. An approved chapter need not wait for the abstract.

| Situation | Template |
|-----------|----------|
| New paper | New paper bootstrap |
| Draft in progress; abstract still provisional | Draft or revise within approved scope. Finalize §§1–4 after abstract approval |
| Abstract frozen; restructure a section | **Mode B** (list edits → confirm → apply) |
| Abstract frozen; wording only | **Mode A** |
| Citations | Citation pass |
| Local argument feels off | Logic-chain reset, then a second message for Mode A |

For literature-based drafts, check the author's [Zotero collections](modules/zotero.md) by subsection before selecting studies. Verify pivotal claims in original sources and reuse established BibTeX keys. Library changes require authorization. For a full build, check the project engine. Excerpt review works without either tool.

### Modes

| Mode | Meaning | Default |
|------|---------|---------|
| **A** | Wording only; keep each paragraph’s point | Default for unspecified polish |
| **B** | May reorder or merge; list edits and wait for confirmation | |
| **C** | Larger rewrite; ask explicitly before changing scientific meaning | |

### Main path

```text
Environment → Scaffold + contract §0 → First draft
  → Freeze abstract → Contract §1–§4
  → Per section: Mode B (confirm) → Mode A → Cites / tables
  → Pre-submission audit
```

Details: [modules/bootstrap.md](modules/bootstrap.md), [modules/collaboration.md](modules/collaboration.md).

### Glossary

| Term | Meaning |
|------|---------|
| Freeze abstract | You finalize the abstract; body and floats follow it |
| Writing contract | What this paper may claim and how it names things (`WRITING_CONTRACT.md`) |
| Style anchor | Author-approved text for this chapter or genre, then nearby prose or Introduction |
| Mode A / B / C | See above |
| Cite brief | Inline `【cite: …】` with your search constraints |
| Narrative authority | The frozen abstract leads |

### Example request

```text
Mode B on @main.tex Related Work.
Style anchor: abstract + Introduction.
List structural edits first; apply after confirmation.
```

## Optional companions

| Need | You may also load | Or stay in this pack |
|------|-------------------|----------------------|
| Cover / submission letter | e.g. `nature-writing` | Write the letter in LaTeX |
| Nature-leaning English | e.g. `nature-polishing` | [modules/polish.md](modules/polish.md) |

## Layout

| Path | Role |
|------|------|
| `SKILL.md` | Agent router (intent → modules) |
| `modules/` | Environment, bootstrap, collaboration, contract, polish, citation, Zotero, table verify, venue |
| Writing guidance | [Whole manuscript](modules/whole-manuscript.md) · [Argument](modules/argument.md) · [Evidence synthesis](modules/synthesis.md) · [Polish](modules/polish.md) |
| `examples/` | Worked examples, including [Chinese before-and-after revisions](examples/revision-judgment-zh.md) |
| `prompts/request-templates.md` | Request skeletons |

## Files in your paper project

| Artifact | Typical location |
|----------|------------------|
| Main `.tex` | `manuscript/` (or contract §0) |
| Writing contract | `manuscript/WRITING_CONTRACT.md` |
| Frozen abstract | `\begin{abstract}...\end{abstract}` |

Blank template: [modules/contract/contract-template.md](modules/contract/contract-template.md).  
Filled illustration: [examples/example-contract.md](examples/example-contract.md) (synthetic names and ethics ID).
