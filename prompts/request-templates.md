# Request templates

Load `/manuscript-writing-kit` (or host equivalent) and point at the main `.tex`. Fill brackets.

## Chapter drafting and review

```text
按已确认提纲起草下一节。按项目契约选取同章定稿作为风格参照。只写目标节，标明需要补证的判断。
```

```text
只评读这一节，不改文件。结合全章，指出最影响读者理解的论证或证据问题，区分局部措辞与结构调整。
```

```text
综合这些研究，交代最关键的比较条件、共同发现和限制。保留原始研究的结论边界。
```

## Example: preferred vs vague

```text
Vague:     Polish this section (structure and wording together).
Preferred: Mode B on @[main.tex] [SECTION]. Style anchor: the closest approved example.
           List structural edits first; apply after confirmation.
```

## Mode A — paragraph polish

```text
Role: academic editor for [VENUE].
Task: /manuscript-writing-kit polish, Mode A.
Scope: @[main.tex] [SECTION or Lxxx–Lyyy].
Style anchor: use the approved section for this scope in the contract.
Lock: keep each paragraph’s main point; language only.
```

## Mode B — reorganize (confirm required)

```text
Role: [VENUE] domain expert.
Task: /manuscript-writing-kit polish, Mode B on @[main.tex] [SECTION].
Style anchor: the approved chapter or genre sample.
Required: list proposed structural edits first. Wait for my confirmation, then apply.
```

## Logic-chain reset (Mode B only)

```text
Logic chain for [SECTION]:
1. …
2. …
3. …
Apply with Mode B. List any edits beyond this chain and wait for OK.
Style anchor: the closest approved example. Honor contract terminology.
```

## Logic-chain then Mode A — combined exception

Use only when you explicitly want one turn. Prefer two messages (B, then A).

```text
EXCEPTION combined pass: apply this logic chain with Mode B (confirm structural extras), then Mode A polish on the same range.
Chain:
1. …
2. …
3. …
Style anchor: the closest approved example.
```

## Citation pass (body frozen)

```text
Role: [VENUE] expert.
Task: citation on @[main.tex] [SECTION].
Do not rewrite body; resolve cites / 【cite:…】 only.
Parallelism: full | batched | inline (default: full if subagents work, else inline).
```

## Citation pass (default)

```text
manuscript-writing-kit citation on @[main.tex] [SECTION or Lxxx–Lyyy].
Honor every 【cite:…】 brief. Use the evidence queue. Report the ledger, actual tier, rechecks and open gaps.
```

## Table verify

```text
table-verify on [table path or Table N].
Update table + .bib; remove scratch reports when done. Honor contract terminology.
```

## Reviewer comments (session open)

```text
Role: [VENUE] expert.
Revise @[main.tex] from reviewer comments.
Rules: writing contract; style anchor = approved text for this scope.
Restate these requirements; I will send comments one by one.
```

## New paper bootstrap

```text
manuscript-writing-kit bootstrap for [VENUE].
Scaffold, WRITING_CONTRACT.md §0, confirm compile.
I will draft and freeze the abstract myself before §1–§4.
```

## Existing draft, abstract not frozen

```text
Draft @[section] under the approved outline and use the approved examples in §0.
Do not fill WRITING_CONTRACT §1–§4 yet; abstract is not frozen.
```
