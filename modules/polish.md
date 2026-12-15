# Manuscript polish

Process + scholarly prose targets. **Content rules** = project writing contract + frozen abstract.

**Kit:** [../SKILL.md](../SKILL.md) · [contract/module.md](contract/module.md) · [collaboration.md](collaboration.md)

## Division of labor

| Concern | Owner |
|---------|--------|
| Story, terms, facts, cite policy | Project `WRITING_CONTRACT` + contract module |
| Narrative authority | Frozen abstract in main `.tex` |
| Modes, scope lock, style anchor, prose | **This module** |
| Cites / tables | [citation.md](citation.md) / [table-verify.md](table-verify.md) |

Every run: read frozen abstract + project contract. Conflict → abstract, then contract.

## Operating modes

Unspecified → **Mode A**.

| Mode | Allowed | Confirm gate |
|------|---------|--------------|
| **A — language-only** | Wording, grammar, rhythm, connectors, term consistency, register, local redundancy | Not required |
| **B — structure-safe** | Mode A + local paragraph merge/split; sentence reorder for coherence | **Required:** list proposed edits → wait for user OK → then apply |
| **C — rewrite-with-guardrails** | Larger rewrite for clarity/compliance | Meaning changes need user request; report major rewrites; confirm before applying |

Mode A keeps claim polarity/strength, section order, paragraph roles, and claim–citation binding (rebind only on factual mismatch).

## Scope lock

- Keep section/subsection order and paragraph roles unless Mode B/C **after** confirmation.
- Leave `【待补充】` / `【待扩写】` unless user asks to fill.
- Prose vs contract → **contract wins**; flag trade-offs.

## Source hierarchy

1. Frozen abstract  
2. Project writing contract  
3. Style anchor (default: Introduction + settled preceding sections)  
4. Target draft  

## Prose targets

Scholarly venue-neutral diction; evidence-forward cadence; formal register; concision; lean verbs; controlled repetition; connectors only when needed; fix spelling/LaTeX/punctuation and list them; resolve dual readings or propose two candidates.

## Argument and evidence

Use these judgments within the selected mode. In Mode A, flag structural problems for review without changing the argument. Apply only the checks relevant to the passage.

1. **Section purpose.** Identify what the reader already knows, what they should understand by the end, and what work belongs to the next section. A study may establish feasibility here and support a detailed comparison later.
2. **Proportion.** Compare the opening, repeated transitions and conclusion with the paper’s actual questions. A vivid example or a well-developed dispute can accidentally become the apparent research objective. Give it the space and position its role warrants.
3. **Reader orientation.** Introduce a central object before examining it from several angles. Establish its value as evidence accumulates. Close a section on a supported inference or an unresolved issue that the next section can develop.
4. **Evidence synthesis.** Organize studies by what each adds, extends, qualifies or challenges. State the resulting judgment where readers need it. Check both that the evidence supports the inference and that the inference advances this section.
5. **Inference limits.** Distinguish task conditions, observed outcomes, proposed mechanisms and the author’s synthesis. Preserve uncertainty, exceptions and relevant null results. A new application can test scope or combine traditions without implying that earlier work failed.
6. **Level of detail.** Diagnose a thin passage first. Add support for an unsupported claim, a critical design detail for an ambiguous comparison, or synthesis for a list of findings. Use grouped citations for shared conclusions and unpack pivotal evidence enough to judge it.
7. **Scholarly register.** Use established concepts when they sharpen meaning. Make transitions through a change in evidence, scope or explanation. Merge repeated claims, avoid invented chronology and prefer precise statements to strings of rhetorical questions. Preserve genuine research questions.

For a difficult judgment about scope, synthesis, evidence strength, transitions or linked comments, read the matching case in [Chinese revision examples](../examples/revision-judgment-zh.md). Transfer the reasoning across languages and genres. Follow the manuscript’s voice and evidence.

## Citation touch during polish

- Mode A: no move/add/remove `\cite{}` unless factual mismatch.
- Full cite audit → [citation.md](citation.md).

## Claim alignment

Empirical and baseline prose must match contract §1/§3. Discover analysis or result names **from the project contract and manuscript**—do not assume a fixed workflow basename. Treat documented baselines as reuse entry points unless the contract headlines a full benchmark study.

## Execution checklist

1. Resolve paths; read abstract + contract.  
2. Confirm mode (default A) + style anchor.  
3. If Mode B or C: **output proposed edits and stop until user confirms** (unless user already approved a listed plan in-thread).  
4. Audit target vs contract.  
5. Apply prose within mode + scope lock.  
6. Report structural or compliance-driven edits.
