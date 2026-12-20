# Human–agent collaboration

Quality lives in **how** each section is worked.

## Multi-pass per section

For a new literature review or full rewrite, follow [staged drafting](synthesis.md#staged-drafting). Read the evidence before proposing the structure. Pass 3 below concerns citation placement and verification. In a staged review, the author reviews the complete uncited prose before that pass unless they request a different workflow.

One section (or smaller range) at a time:

| Pass | Lead | Mode | Goal |
|------|------|------|------|
| 0 Skeleton | Human | — | Paragraph roles |
| 1 Organize | Human + agent | **B** | Order/logic/redundancy; **list edits → user confirms → apply** |
| 2 Polish | Agent + human | **A** | Wording; keep paragraph main points |
| 3 Evidence | Citation / table-verify | separate | Cites or table cells |
| 4 Logic reset | **Human** | — | Restate logic chain; re-enter 1–2 |

**Default:** send organize (B) and polish (A) as **separate messages**.

**Combined pass:** When the author explicitly requests both passes and approves the structure, apply B then A in the same scope. Natural language is sufficient. Confirm proposed structural changes beyond that scope before applying them.

## Apply an approved direction

When an author wants examples before changes, show enough continuous original and proposed text to judge the transition. Choose cases that exercise different decisions, including one where the apparent rule would harm the argument. State the proposed reach. Approval of a direction covers matching cases within that reach. Approval of exact wording preserves that wording. A local exception stays local.

Before writing, identify the latest accepted text and incorporate subsequent corrections. Compare the saved passage with that version, especially after shortening, translating or switching branches. Never silently substitute an earlier draft or a newly compressed variant. If an approved text conflicts with a limit, surface the trade-off. Check nearby dependencies and return to the highest-priority open issue within scope.

## Interpret revisions as a whole

When asked to learn from an author's revision, compare the latest author text with the actual preceding draft. Identify what survived as well as what moved, changed or disappeared. For each transferable choice, explain when it helps and what inference it makes easier. Reconsider earlier advice when the author kept a passage you proposed cutting. Distinguish observed edits from inferred motives. When learning from a local decision, extract the problem it solved, the conditions that made it useful and the criterion for choosing differently elsewhere. Keep chapter-specific sequences, paragraph counts and preferred sentence positions in the project context. An omission alone does not establish a general prohibition, a change of research plan or approval of the underlying evidence.

**Feedback and scope.** Read related comments together before applying individual edits. Compare author revisions with the preceding draft and distinguish approved choices from suggestions. If several comments change the section’s purpose, revisit the affected claims, evidence, order and ending together. Use the existing mode and confirmation rules. Preserve accepted passages and flag any conflict outside the authorized scope.

When a correction changes the logic, propose a revised outline from the available feedback. The author can refine it or supply their own. For an example, see [linked comments](../examples/revision-judgment-zh.md#case-5).

## Logic-chain reset

When prose is smooth but wrong:

1. Author supplies or endorses a plain chain: ¶1 does X → ¶2 does Y → ¶3 does Z.
2. Agent applies chain (Mode B, confirm gate).  
3. Separate Mode A polish unless the author requested the combined pass.

Use the approved abstract and contract when available. In chapter-first work use the author-approved outline and scoped decisions. The local chain governs paragraph order.

## Prompt grammar

1. Role · 2. Scope (file + section/lines) · 3. Skill + mode · 4. Style anchor · 5. Intent lock · 6. **Confirm gate for B/C (mandatory)** · 7. Restate rules on complex revision · 8. Honor `【cite:…】` briefs exactly.

Templates: [../prompts/request-templates.md](../prompts/request-templates.md).

## When you fear losing the story

Apply [section diagnosis](argument.md) before proposing a structural plan. Reuse an approved plan without asking again.

## Placeholders

| Marker | Pass |
|--------|------|
| `【cite: …】` | Citation |
| `【待扩写】` / `【待补充】` | Content; Mode A leaves unless asked |

## Reviewer-comment session

1. User states rules. 2. Agent restates. 3. Comments one-by-one; confirm before structural moves.

## Division of labor

Contract · this file · [polish.md](polish.md) · [citation.md](citation.md) · [table-verify.md](table-verify.md)
