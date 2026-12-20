# Manuscript Writing Kit

[![English](https://img.shields.io/badge/lang-English-0b57d0)](README.md)
[![简体中文](https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-c41e3a)](README_zh.md)

面向 LaTeX + BibTeX 的学术写作技能，涵盖项目准备、写作契约、分节起草与润色、Zotero 选材、引文管理和文献对比表核对。

[示例 13–17](examples/revision-judgment-zh.md#case-13) 结合情绪表达研究的写作实践，说明如何根据科学问题组织证据、判断推论范围。

**版本：** 1.12.0 · [CHANGELOG](CHANGELOG.md) · [许可](LICENSE) · Agent 入口：[SKILL.md](SKILL.md)

[确定交付范围](SKILL.md#start-with-the-requested-outcome) · [按任务选模块](SKILL.md#routing-protocol) · [维护写作合同](modules/contract/module.md#contract-maintenance)

[引文核查](modules/citation.md#evidence-queue)按可用并发名额动态派发任务。子代理逐句返回证据，主代理复核缺口、协调跨段引用和代表性研究的取舍，统一修改正文与BibTeX 文件。

综述围绕学界对科学问题的认识展开。新写或整体重写时，先比较近期综述，在写作前和写作中查阅经典与前沿研究原文。默认[分阶段成稿](modules/synthesis.md#staged-drafting)。无引文阶段完成领域层面的知识综合与论证构建，禁止举例，包括假想情境、具体案例及匿名介绍单篇研究。保留实证结论、分歧及必要条件。作者确认后逐项核证、插入引文，此时才根据上下文决定是否有必要介绍代表性研究。作者明确要求直接交带引文稿时按其要求执行。

全面修订文献综述时，按[综述流程](modules/synthesis.md#review-sequence)梳理章节论证、更新证据、按发现归纳并就近引证。局部润色时用[段落检查](modules/polish.md#paragraph-check)保留有实质作用的概括与衔接。

## 安装

在应用可发现的共享技能目录中维护一份实体仓库。已有安装请先检查本地改动。兼容的应用共用这一目录。

```bash
git clone https://github.com/BAK262/manuscript-writing-kit.git ~/.agents/skills/manuscript-writing-kit
```

Windows PowerShell 的目标路径使用 "$HOME/.agents/skills/manuscript-writing-kit"。保留根目录下的 SKILL.md。支持自主选用的应用可按写作请求匹配本技能，也可以显式调用。

## 工作环境

| 层级 | 建议 |
|------|------|
| 编辑与编译 | IDE + 插件：**Visual Studio Code** 或其变体（如 **Cursor**）；LaTeX 编译/预览扩展；本机 TeX（`pdflatex` / `bibtex` 或项目指定引擎） |
| 对话改稿 | 能读写项目文件的 Agent；在会话中加载本包（如 `/manuscript-writing-kit`，或该产品的等价方式） |

模块内路径默认相对**项目根**；以契约 §0 为准。

## 开始使用

直接说明写作范围与预期结果。项目写作请指明论文所在位置，也可使用[请求模板](prompts/request-templates.md)。逐章写作时，将作者已定稿的参照章节和适用范围记在契约 §0，摘要尚未定稿时也可继续修订其他章节。

| 情况 | 模板 |
|------|------|
| 新开论文 | New paper bootstrap |
| 已有初稿、摘要仍为草稿 | 按已确认的章节范围写作和改稿，摘要定稿后再确定契约 §1–§4 |
| 摘要已定稿，调整结构 | **Mode B**（先列修改 → 确认 → 再改） |
| 摘要已定稿，只改措辞 | **Mode A** |
| 处理引用 | Citation pass |
| 段内论证顺序需重理 | Logic-chain reset，再另发一条 Mode A |

依据文献起草正文时，先按小节查阅作者整理的 [Zotero 分类](modules/zotero.md)，对照原文核实关键论据，沿用已有 BibTeX 引用键。写回 Zotero 需有相应授权。全文编译时核对项目指定的引擎。仅评读粘贴的文字时无需配置这些工具。

### 模式

| 模式 | 含义 | 默认 |
|------|------|------|
| **A** | 只改措辞；保留每段主旨 | 未指定范围的措辞润色默认使用 |
| **B** | 可调段序或合并；先列出修改并等待确认 | |
| **C** | 较大重写；改科学含义前需明确说明 | |

### 主路径

```text
环境 → 骨架 + 契约 §0 → 初稿
  → 冻结摘要 → 契约 §1–§4
  → 按节：Mode B（确认）→ Mode A → 引用 / 表核
  → 投稿前核对
```

细节：[modules/bootstrap.md](modules/bootstrap.md)、[modules/collaboration.md](modules/collaboration.md)。

### 术语

| 用语 | 含义 |
|------|------|
| 冻结摘要 | 由你定稿的 abstract；正文与图表跟它对齐 |
| 写作契约 | 本篇可主张什么、如何命名（`WRITING_CONTRACT.md`） |
| 文风锚点 | 优先使用作者为相应章节或文体指定的定稿，其次参考相邻定稿和引言 |
| Mode A / B / C | 见上表 |
| 引用简报 | 正文中的 `【cite: …】` 及检索约束 |
| 叙事权威 | 以冻结后的摘要为准 |

### 请求示例

```text
Mode B，范围 @main.tex Related Work。
文风锚点：摘要 + Introduction。
先列出结构修改，确认后再改。
```

## 可选配套

| 需求 | 可另载技能 | 本包内做法 |
|------|------------|------------|
| Cover letter / 投稿信 | 如 `nature-writing` | 直接用 LaTeX 写信 |
| 更偏 Nature 腔的英文 | 如 `nature-polishing` | [modules/polish.md](modules/polish.md) |

## 目录

| 路径 | 作用 |
|------|------|
| `SKILL.md` | Agent 按意图加载模块 |
| `modules/` | 环境、bootstrap、协作、契约、润色、引用、Zotero、表核、venue |
| 写作指导 | [全文统稿与贡献提炼](modules/whole-manuscript.md) · [章节论证](modules/argument.md) · [文献综合](modules/synthesis.md) · [润色](modules/polish.md) |
| `examples/` | 写作示例，包括[中文学术写作修改前后对照](examples/revision-judgment-zh.md) |
| `prompts/request-templates.md` | 请求骨架 |

## 论文项目中的文件

| 文件 | 常见位置 |
|------|----------|
| 主 `.tex` | `manuscript/`（或契约 §0） |
| 写作契约 | `manuscript/WRITING_CONTRACT.md` |
| 冻结摘要 | `\begin{abstract}...\end{abstract}` |

空白模板：[modules/contract/contract-template.md](modules/contract/contract-template.md)。  
填写示意：[examples/example-contract.md](examples/example-contract.md)（虚构名称与伦理编号）。
