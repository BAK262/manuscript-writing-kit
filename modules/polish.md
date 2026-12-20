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

Use the project contract and approved abstract when available. A placeholder abstract supplies no claims.

## Operating modes

Use **Mode A** for unspecified polish only. Read-only assessment and drafting new text are distinct from editing existing text.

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
3. Approved style anchor for this scope, then nearby settled prose or Introduction
4. Target draft  

## Prose targets

Scholarly venue-neutral diction; evidence-forward cadence; formal register; concision; lean verbs; controlled repetition; connectors only when needed; fix spelling/LaTeX/punctuation and list them; resolve dual readings or propose two candidates.

## Read the style anchor

Compare a representative opening, an evidence paragraph and a closing transition for a chapter draft. For a local revision, choose the closest relevant passage. Match how the author introduces terms, compresses detail, qualifies evidence and leads the reader forward. Preserve the author's strongest wording. Avoid copying sentence frames mechanically. If no anchor exists, use the target genre and state any important assumption.

## Select the right depth

For [section reasoning](argument.md) and [evidence synthesis](synthesis.md), follow the relevant module. In Mode A flag larger issues instead of restructuring. Keep each sentence informative. Use familiar academic terms to compress explanation, avoid invented chronology and merge redundant transitions. Preserve null results and distinguish observations from author inferences.

Read a matching [worked example](../examples/revision-judgment-zh.md) when useful. Transfer the judgment, not the example's subject matter.

## Titles and openings

When a heading is in scope, read it with the opening. If shortening it obscures the object or relationship, recast the syntax. Where theoretical significance needs explanation, name the relationship in the heading and develop its significance in the text. A familiar term or an established finding may already orient readers. Preserve approved headings within the editing mode.

## Paragraph check

When a link feels implicit, first articulate it privately in plain words. Name what stays constant and what changes across the two claims. If doing so exposes a missing premise, supply it from the evidence or flag the gap within the current edit mode. In Chinese, repeated “还” can hide a shift in object, comparison or level of explanation. Make the change clear where readers need it. Keep a simple connector when it expresses the relationship accurately.

1. Before cutting apparent repetition, state the inference each occurrence supports. A finding may establish feasibility in one paragraph and explain suitability for a specific question in the next. Retain the link and trim repeated setup. If both passages do the same work, keep the clearer one within scope. See [Case 11](../examples/revision-judgment-zh.md#case-11).
2. In Chinese scholarly prose, compress conversational paraphrases and strings of embedded questions using established, precise terms. Keep necessary definitions and scope. Avoid substituting a dense list of nouns for an explicit relationship.
3. Before deleting or replacing a sentence, compare the original and revised paragraphs with their neighbors. Does the revision answer the same question, preserve the contrast and leave the evidence attached to the same claim? If the reader loses a reason for the next paragraph, retain the sentence or restore its function. Cut a generic signpost when it adds nothing. For phrases such as “拓展了认识” or “揭示了规律”, check that the passage states what became known and on what evidence. If the draft lacks that substance, flag it within Mode A.
4. Read the openings and endings together. A useful transition can also be the topic sentence. Remove duplicated setup, especially a question immediately repeated as the next opening. Preserve the author's effective phrasing when it already does this work.

See [Chinese wording and paragraph function](../examples/revision-judgment-zh.md#case-7).

For a qualification, identify the claim it limits and the mistaken inference it prevents. Preserve conditions, contrary findings and uncertainty that affect interpretation. Cut a rebuttal to an objection the text gives readers no reason to raise.

Even a unique sentence can add little. Try removing an explanation. Can the intended reader still recover the finding, its meaning, the premise for the next step and any consequential limitation? Compress self-evident steps. Spell out the premise where a change of measure, population or explanatory level affects the inference. Keep operational details here only if they affect interpretation or the passage is itself about methods. See [Case 15](../examples/revision-judgment-zh.md#case-15).

## Diagnose where the reader loses the thread

Read once in order, without relying on later clarification. Mark the first sentence whose purpose, speaker, comparator or logical status is unclear. A familiar observation, a prior finding or a question can open the paragraph when the reader understands why it matters here. Restore a missing premise before adding a connective. Use a connective when the relation is already established. A succession of questions cannot supply missing evidence.

For example, “两组的判断都更准确，这一差异在延迟测验中也存在” leaves two comparisons unresolved. If the evidence compares each group with its own baseline, write “即时测验中，两组的判断准确率均高于各自的前测水平。延迟测验中，两组仍保持这一优势。” A claim that one group improved more needs a comparison of gains. Preserve the same distinction when compressing prose or translating a summary.

Use a stable term for the construct and a short operational gloss at a genuine change of perspective. If repeated paraphrases seem necessary, test the term in a question, a method, a finding and an implication before proposing a rename. Split sentences where the reporter, comparison or level of explanation changes. Keep one inferential move together even when it spans several sentences.

## Citation touch during polish

- Mode A: no move/add/remove `\cite{}` unless factual mismatch.
- Full cite audit → [citation.md](citation.md).

## Claim alignment

Match confirmed claims and facts in the project contract (including §1/§3 when finalized). Discover analysis or result names **from the project contract and manuscript**—do not assume a fixed workflow basename. Treat documented baselines as reuse entry points unless the contract headlines a full benchmark study.

## Execution checklist

1. Check available context, contract and abstract status.
2. Identify requested scope and read the relevant style anchor.
3. If Mode B or C: **output proposed edits and stop until user confirms** (unless user already approved a listed plan in-thread).  
4. Audit target vs contract.  
5. Apply prose within mode + scope lock.  
6. Report structural or compliance-driven edits.
