# Manuscript citation workflow

Section-scoped LaTeX + BibTeX: per-sentence decisions, triple-pool retrieval, evidence packs, placeholder briefs, audit.

**Related:** [zotero.md](zotero.md) · Contract §4 · [../SKILL.md](../SKILL.md)

For [staged reviews](synthesis.md#staged-drafting), this is the first stage where a representative study may be introduced. Decide from the surrounding argument whether a particular comparison, finding or limitation merits explanation. Prefer a citation alone when it suffices. Respect a frozen body and citation-only scope.

## Workflow overview

```mermaid
flowchart LR
  P1[Phase1_Scope] --> P2[Phase2_Evidence]
  P2 --> P3[Phase3_Integrate]
  P3 --> P4[Phase4_Audit]
  P4 -->|next_range| P1
```

| Phase | Owner | Purpose |
|-------|--------|---------|
| **1 — Scope** | Parent | Policy, worklist, parallelism tier, Zotero status |
| **2 — Evidence** | Prefer subagents | Per-sentence records + triple-pool when triggered |
| **3 — Integrate** | Parent | Merge `.bib`, update `.tex` |
| **4 — Audit** | Parent | Ledger + claim–abstract fit |

## Hard rules

| # | Requirement |
|---|-------------|
| R1 | Every sentence → ledger row + decision **A–E**. |
| R2 | Phase 2 parallelism — see **tiers** below. Prefer subagents when available; **always finish** with a documented tier. |
| R3 | Triple-pool (`.bib` + Zotero + network) when cite brief or external support needed. Zotero down → `.bib` + network; state in report. |
| R4 | **C** without brief may skip triple-pool with one-line rationale. |
| R5 | Claim-first cites. |
| R6 | Cite brief supremacy. |
| R7 | Open placeholders stay until brief satisfied; provisional `\cite{}` may follow marker. |

### R2 parallelism tiers

| Tier | When | Behavior |
|------|------|----------|
| **full** | Default when delegation is available and authorized | Up to 30 sentences, one task per sentence. Above 30, one per paragraph. |
| **batched** | Large scope or cost control | Groups of ~8 sentences per subagent (still one ledger row per sentence) |
| **inline** | No subagent/Task tool; user asks dry-run; or full failed | Parent runs Phase 2 sequentially; report `tier: inline` |

Honor the author's tier and requested unit of work, then contract §0 (`Citation parallelism`). Otherwise use **full** when authorized and available, **inline** for dry runs or when delegation is unavailable. A slot limit changes concurrency, not task size. Record any fallback and its reason.

## Inputs

Manuscript `.tex` · master `.bib` · citation policy · temp e.g. `manuscript/.citation-workflow/<range-id>/`

## Author cite briefs

Markers: `【cite: …】` / `【cite：…】`. Other `【待*】` markers are not cite briefs unless they embed `cite`.

Brief clauses: topic; count+genre; mandatory source; exclusion; conditional; fallback; prose tweak allowed.

| Status | `.tex` |
|--------|--------|
| Closed | Remove marker; final cite or no-cite per brief |
| Open unmet / partial / fallback | Keep marker; provisional cite rules as before |

## Phase 1 — Scope

Policy · Zotero status · exact range · sentence worklist · tag placeholder vs default · choose **tier** · record sentence count.

## Phase 2 — Evidence

For a brief or A/B/TBD, inspect [the matching Zotero collections](zotero.md) first, then reconcile the three pools under R3. Rank by support for the claim and fit to the brief, regardless of discovery source. Deduplicate by work and version. Write only under temp; parent merges.

### Evidence queue

1. **Partition once.** Assign stable paragraph and sentence IDs against the current text. Give each sentence one owner. Split compound claims within its row. Keep a parent-owned queue with task ID, assigned IDs, state, attempt and any gap. Preserve the same IDs on retry.
2. **Dispatch continuously.** Use the available worker slots after accounting for the parent and other active agents. Give each free worker one pending task. On completion collect its result and immediately dispatch the next ready task without waiting for a batch. Reuse workers where appropriate, with a fresh, self-contained brief. Do not assign the same work twice.
3. **Provide local context.** Supply the section purpose, approved argument and terminology, assigned text and IDs, adjacent paragraphs for context only, source constraints, author briefs, citation policy, edit limits and relevant paths or collection keys. Exclude prior verdicts. Workers return evidence only, by message or in their own temporary task directory. Only the parent edits the manuscript, bibliography and shared ledger. Library changes require separate authorization.
4. **Return evidence by sentence.** Include the decision, exact claim, source identifiers and location, what was measured and found, limitations or contrary evidence, access gaps and proposed citation placement. Flag unsupported wording. Suggest a representative study only when the surrounding prose needs a specific comparison, result or limitation. Explain the added value and proposed location. Leave the inclusion decision to the parent.
5. **Accept or recheck.** Compare returned IDs with the assignment. Check claim coverage, actual source support, relevant population, task, outcome, version, access level and brief compliance. Verify pivotal claims against the original. Keep accepted rows. Return only missing or weak checks with precise questions. If a worker fails or a retry leaves gaps, the parent checks those claims inline. Record unresolved gaps explicitly and preserve open markers. Completion of a task alone never establishes support.

## Decisions A–E

**A** keep · **B** replace · **C** no cite · **D** placeholder closed · **E** placeholder open

## Phase 3–4

**Integrate across paragraphs.** Recheck the source text against the assigned version and reassess changed passages before merging. Reconcile overlapping references by work and version, reuse valid keys and retain repeated citations where each claim needs support. Resolve conflicting interpretations against the original comparisons, preserve substantive disagreement and unify terminology. Choose where a representative study most improves the argument, avoiding duplicate accounts. Respect frozen prose, approved structure and meaning-change gates.

**Audit.** Reconcile the final text with the ledger. Account for added, removed or split sentences and ensure one final decision per current sentence. Check for missing or duplicate IDs, unmatched keys, unresolved briefs and build warnings. If more research is needed, reopen Phase 2 for affected claims and repeat integration and audit. Report any remaining gap.

Ledger fields: `id, location, snippet, tag, decision, pools, keys, brief_status, rationale` (+ `tier`). Link supporting locations and recheck status to the relevant rows.

For a synthesis spanning multiple sources, check the opening claim as closely as the supporting details. For grouped citations, check each source against the exact proposition a reader would attribute to it. When studies support different components or only one tests a stronger claim, attach each reference to its own clause. Preserve a group where the studies support the same claim. If a conclusion requires an additional assumption, verify that the text makes the inference identifiable and the citations support its premises. Flag an unsupported leap in the existing ledger, including in citation-only work. Preserve frozen wording and report the issue within scope. See [Case 17](../examples/revision-judgment-zh.md#case-17).

## Completion report

Scope, actual tier and task counts, retries or inline checks, sentence and placeholder ledgers, integration decisions, evidence gaps and verification results.

## Quality checklist

- [ ] Every sentence in ledger with A–E  
- [ ] Tier documented (R2); subagents used when tier is full/batched and available  
- [ ] Triple-pool when triggered (R3)  
- [ ] Briefs closed or open with subtype  
- [ ] Open briefs still in `.tex` (R7)  
- [ ] Claim-specific cites (R5)  
