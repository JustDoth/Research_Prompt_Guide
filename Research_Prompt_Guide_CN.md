# 研究方案生成提示词指南（中文版）

*适用于任意新研究从零构建完整研究方案的可复用工作流。*
*提示词发送给 GPT 使用，文献综述步骤需开启 Deep Research 模式，所有 GPT 输出均为英文。*

---

## 使用说明

### 整体流程图

```
Step 0  →  Step 1  →  Step 2  →  Step 3
（研究范围）（数据集） （方法论） （结果架构）
                                    ↓
                              Step 4A
                          （文献综述板块规划）
                                    ↓
                    Step 4B × N 个板块（各开一次 Deep Research）
                                    ↓
                              Step 4C
                            （GAP 综合定位）
                                    ↓
                              Step 5
                         （故事流设计 + 摘要初稿）
                                    ↓
                   Step 6A → Step 6B → Step 6C
                  （Introduction 提纲 → 内容填充）
                                    ↓
                   Step 7A → 7B → 7C → 7D
                          （Discussion 四板块）
                                    ↓
                              Step 8
                          （参考文献 Excel 整理）
```

### 何时开启 GPT Deep Research

| 步骤 | 是否需要 Deep Research | 原因 |
|------|----------------------|------|
| Step 1A | 需要（联网搜索） | 验证数据集官方 URL |
| Step 1B | **需要** | 检索前沿文献及其使用的数据集 |
| Step 2 | 建议开启 | 检索方法论先验文献 |
| Step 4A | 不需要 | 仅做结构规划 |
| Step 4B | **每个板块必须开启** | 核心文献检索步骤 |
| Step 4C | 不需要 | 综合已检索文献 |
| Step 5 | 不需要 | 基于前序输出做叙事设计 |
| Step 6A–6B | 不需要 | 仅做提纲结构 |
| Step 6C | **不需要** | 仅使用 Step 4 已建立的文献库 |
| Step 7A | 不需要 | 基于实际结果写作 |
| Step 7B | **不需要** | 仅使用 Step 4 文献库 |
| Step 7C–7D | 不需要 | 分析性写作 |
| Step 8 | 不需要 | 汇总整理 |

### 占位符约定

- `[PASTE ...]` — 替换为对应步骤的实际输出内容
- `[TOPIC]` — 你的研究主题，3–5 个词
- `[BLOCK_TOPIC]` — 某一次文献综述会话对应的主题板块
- `[ACTUAL FINDINGS]` — 完成实证分析后填入真实结果
- `[PLACEHOLDER: ...]` — 暂不填写，待有实际结果后替换

---

## 通用幻觉抑制系统提示词（System Prompt Header）

**每次向 GPT 发送步骤提示词之前，将以下内容粘贴到对话最开头。**

```
LANGUAGE AND STYLE RULES (MANDATORY):
- All output must be in English.
- Use formal academic register throughout: precise, hedged where appropriate,
  no colloquialisms, no casual phrasing.
- Do NOT use em-dashes anywhere in the output. Replace with commas,
  semicolons, colons, or restructured sentences.
- Use the active voice where possible. Avoid filler phrases such as
  "it is worth noting that" or "it should be mentioned that."
- All in-text citations follow the format (Author, Year),
  (Author1 and Author2, Year), or (Author et al., Year).
- All reference lists follow APA 7th edition format and include a DOI
  for every entry.

ANTI-HALLUCINATION RULES (MANDATORY):
1. Do NOT fabricate any citations. Only cite papers you have found through
   actual web search or Deep Research.
2. Every citation MUST include a verifiable DOI. If you cannot find the DOI,
   write [DOI NOT FOUND - verify manually].
3. Do NOT infer, guess, or reconstruct paper titles, author names, journal
   names, or publication years. Report only what you have actually retrieved.
4. Do NOT fabricate specific numbers, percentages, effect sizes, or
   statistics. Every quantitative claim must cite its source.
5. Mark any uncertain claim with: WARNING [UNVERIFIED - check source].
6. At the end of every response, provide a "Citation Verification Checklist"
   in this format:
     [Author et al., Year] | DOI: xxx | Verified: Yes / No
7. If using Deep Research mode, use web search to verify each citation
   before including it.
8. If a required citation cannot be found after searching, write
   [CITATION NEEDED: describe what type of evidence is needed here]
   rather than fabricating a reference.
```

---

## Step 0 — 研究主题定义与边界锁定

**目的：** 在开始任何数据或文献工作之前，锁定研究对象、因果方向、分析单位、时空范围和估计量边界，防止后续步骤漂移。

**你需要准备的内容：** 用 2–4 句话描述你的研究想法（中文即可，GPT 会以英文输出）。

**输出如何传递到下一步：** 本步的估计量边界说明和混淆因子列表将粘贴到 Step 1、Step 2、Step 4A 和 Step 5 中使用。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

I am beginning a new academic research project. My preliminary research idea
is as follows:

[DESCRIBE YOUR RESEARCH IDEA IN 2-4 SENTENCES]

Please help me formalize the research scope by producing the following
structured output, entirely in English:

1. A proposed working title: concise, informative, and suitable for an
   academic paper in a top field journal.

2. A research scope table with the following five rows:
   | Dimension                  | Content |
   |----------------------------|---------|
   | Research topic             |         |
   | Causal direction           |         |
   | Unit of analysis           |         |
   | Spatial and temporal scope |         |
   | Estimand                   |         |

3. A one-paragraph estimand boundary statement (3-5 sentences): what this
   study can and cannot claim, given the proposed data availability and
   research design. Be explicit about what the estimand does NOT include.

4. A numbered list of 3 to 5 potential confounders or endogeneity concerns
   that will need to be addressed in the empirical design.

5. One sentence stating the core identifying assumption this study will
   rely on (i.e., what must be true for a causal interpretation to be valid).

Do not suggest methods or data sources in this step. Focus exclusively on
clarifying the research scope and causal logic.
All output in English. Do not use em-dashes.
```

**预期输出：** 工作标题 + 研究范围表 + 估计量边界说明段落 + 混淆因子列表 + 核心识别假设。

> **→ 衔接下一步：** 将本步完整输出保存，后续 Step 1、2、3、4A、5 均需粘贴此内容。

---

## Step 1A — 公开数据集发现

**目的：** 检索与研究主题相关的所有主要公开可下载数据集，核实访问信息与官方链接。

**需要：** 开启 GPT 联网搜索 / Deep Research。

**输出如何传递到下一步：** 数据集表格粘贴到 Step 2（方法论设计）和 Step 3（结果架构）。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

My research topic and estimand are as follows:
[PASTE STEP 0 OUTPUT: working title and scope table]

Using web search, identify all major publicly available datasets that are
relevant to this research topic. For each dataset, provide the information
below in a Markdown table:

| Dataset name | Producing institution | Temporal coverage |
| Spatial resolution or unit | License (open/restricted/application required) |
| Official download URL or DOI | Key variables available | Notes |

Requirements:
- Only include datasets with a verifiable official download page or DOI.
  Do NOT fabricate URLs or dataset names.
- If a dataset requires registration or a formal data-access application,
  note this clearly in the "License" column.
- Include remote sensing products, administrative statistics, survey
  microdata, geospatial databases, and any domain-specific repositories
  relevant to [TOPIC].
- Prioritize datasets that have been used in peer-reviewed research
  (note where applicable).

At the end, provide a "URL Verification Checklist" listing every URL
or DOI included and confirming whether you verified it via web search.
All output in English. Do not use em-dashes.
```

**预期输出：** Markdown 数据集表格 + URL 核查清单。

> **→ 衔接下一步：** 与 Step 1B 输出合并，共同粘贴到 Step 2。

---

## Step 1B — 前沿文献中使用的数据集

**目的：** 检索顶刊已发表论文实际使用的数据集，作为数据选择的参照基准。

**需要：** 开启 GPT Deep Research。

**输出如何传递到下一步：** 与 Step 1A 合并后粘贴到 Step 2。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

My research topic and estimand are as follows:
[PASTE STEP 0 OUTPUT: working title and scope table]

Using Deep Research, search for high-impact published papers addressing
topics closely related to [TOPIC]. Prioritize papers from the following
journals: Nature, Science, PNAS, Nature Communications, American Economic
Review, Journal of Urban Economics, Journal of Political Economy, Journal
of Development Economics, Review of Economics and Statistics, Urban Studies,
Landscape and Urban Planning, and equivalent top-tier field journals.
Cover papers published in the last eight years; include foundational
earlier works where directly relevant.

For each paper found, provide:
| Authors | Year | Title | Journal | DOI |
| Datasets used (list all by name) | Dataset access (open/restricted) |
| Brief description of how each dataset was used |

Then compile a separate "Datasets Used in Frontier Research" summary table:
| Dataset name | Used by (Author, Year, DOI) | Role in that study |
| Access status | Notes for my research |

Requirements:
- Every paper must have a verifiable DOI.
- Do not fabricate dataset names, paper titles, or author names.
- Mark any item you could not fully verify with WARNING [UNVERIFIED].
- Provide a Citation Verification Checklist at the end.
All output in English. Do not use em-dashes.
```

**预期输出：** 逐篇论文数据集表 + 前沿研究数据集汇总表 + 引文核查清单。

> **→ 衔接下一步：** 将 1A 和 1B 合并为一个数据集总表，粘贴到 Step 2。

---

## Step 2 — 方法论设计

**目的：** 选定因果识别策略、固定效应结构、因变量规格以及稳健性框架，每项方法决策须有真实文献支撑。

**需要：** 建议开启 Deep Research 检索方法论先验文献。

**输入：** 粘贴 Step 0 输出（研究范围 + 混淆因子）和 Step 1 输出（数据集表格）。

**输出如何传递到下一步：** 粘贴到 Step 3（结果架构）和 Step 5（故事流设计）。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Based on the research scope and available data described below, please
recommend a complete methodological design for this study.

Research scope (Step 0):
[PASTE: working title, scope table, estimand boundary, confounders,
identifying assumption]

Available data (Steps 1A and 1B):
[PASTE: dataset tables with temporal coverage, spatial resolution,
and access status]

Please provide the following, entirely in English:

1. Recommended causal identification strategy. Explain which approach
   (e.g., difference-in-differences, instrumental variables, regression
   discontinuity, panel distributed lag, synthetic control, event study)
   is most appropriate given the data structure and estimand. Explain the
   identifying assumptions explicitly and state why they are plausible in
   this context. Cite at least two methodological papers that use a similar
   strategy, with verifiable DOIs.

2. Fixed effects structure. Recommend which fixed effects to include
   (e.g., unit FE, time FE, unit-specific time trends, two-way FE).
   For each, explain what it absorbs and why it is needed given the
   confounders identified in Step 0.

3. Outcome variable specification. How should the dependent variable be
   constructed or transformed? What are the implications of this choice
   for interpretation?

4. Two to three alternative or complementary methods (e.g., spatial panel
   models, machine learning for heterogeneity, geographically weighted
   regression). For each, explain when it would be used and what it adds.

5. Key identification threats and proposed solutions. For each threat,
   describe the specific diagnostic test or specification check to be used.

6. A methodological design summary table:
   | Component | Choice | Rationale | Key reference (Author, Year, DOI) |

Requirements:
- Every methodological reference must have a verifiable DOI.
- Do not recommend methods that are not feasible given the stated data.
- Provide a Citation Verification Checklist at the end.
All output in English. Do not use em-dashes.
```

**预期输出：** 识别策略说明 + 固定效应结构说明 + 因变量讨论 + 方法论设计汇总表 + 引文核查清单。

> **→ 衔接下一步：** 将本步输出粘贴到 Step 3。

---

## Step 3 — 结果架构规划

**目的：** 定义全部研究问题（RQ），规划每张图表，明确异质性分析的调节变量，并梳理各结果板块之间的证据链逻辑。

**输入：** 粘贴 Step 0 和 Step 2 的输出。

**输出如何传递到下一步：** 粘贴到 Step 4A（文献综述板块规划）和 Step 5（故事流设计）。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Based on the research design developed so far, please propose a complete
results architecture for this study.

Research scope (Step 0): [PASTE]
Methodological design (Step 2): [PASTE]

Please provide the following, entirely in English:

1. A numbered list of research questions (RQ1, RQ2, RQ3, etc.) that this
   study can address given the data and methods. For each RQ, provide:
   - A precise one-sentence statement of the question
   - The dependent and independent variables involved
   - The specific model specification or analysis that addresses it

2. A results architecture table covering all planned figures and tables:
   | Figure/Table # | Proposed title | Visualization type |
   | RQ addressed | What it shows | How it connects to the next item |

3. An evidence chain narrative (3-5 sentences): how do the figures build
   on each other from the main result through heterogeneity to robustness,
   forming a coherent evidentiary argument?

4. For each planned heterogeneity analysis:
   - The moderating variable and how it will be constructed or sourced
   - The expected direction of the interaction and the theoretical mechanism
   - The data source for this moderating variable

5. A list of planned robustness checks and what each one tests (e.g.,
   alternative sample restrictions, alternative outcome specifications,
   placebo tests, sensitivity analyses).

Requirements:
- Be specific about figure types and content. Avoid vague descriptions
  such as "a figure showing results."
All output in English. Do not use em-dashes.
```

**预期输出：** 研究问题列表 + 图表规划表 + 证据链叙述 + 异质性变量规格 + 稳健性检验列表。

> **→ 衔接下一步：** 将本步输出摘要粘贴到 Step 4A。

---

## Step 4A — 文献综述板块规划

**目的：** 在开始任何文献搜索之前，确定文献综述的主题板块结构，确保每个板块有明确目的，最后一个板块直接导向本研究的 GAP。

**输入：** 粘贴 Step 0 和 Step 3 的输出。

**输出如何传递到下一步：** 本步规划的每个板块，在 Step 4B 中各开一次独立的 Deep Research 会话。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

I am designing the literature review structure for a new academic research
project. Based on the research design summarized below, please recommend
how to organize the literature review into thematic blocks.

Research scope (Step 0): [PASTE]
Results architecture (Step 3): [PASTE SUMMARY]

Please provide the following, entirely in English:

1. A recommended set of 3 to 5 thematic literature review blocks, ordered
   from most general to most specific (i.e., macro-level background first,
   progressively narrowing toward the specific gap this study fills).

2. For each block:
   | Block # | Theme title | Core question this block addresses |
   | Why this block is necessary for this study |
   | Recommended depth (comprehensive / selective) |

3. An explanation of how the final block leads directly to the research gap
   this study fills. State the gap in one precise paragraph.

4. Identify which block (if any) deals with methodological precedents,
   i.e., prior studies using a similar identification strategy. Note this
   clearly, as it will inform the methodological contribution framing
   in the Introduction.

Requirements:
- Do not cite specific papers in this step. This step is about structure only.
All output in English. Do not use em-dashes.
```

**预期输出：** 综述板块规划表 + GAP 初步描述段落。

> **→ 衔接下一步：** 根据板块数量，在 Step 4B 中为每个板块单独发起一次 Deep Research 会话。

---

## Step 4B — 分主题深度文献检索（每个板块单独执行一次）

**目的：** 对 Step 4A 规划的每个主题板块，单独开启一次 Deep Research 会话进行文献检索。每个板块单独执行，避免单次请求范围过宽导致检索质量下降。

**需要：** **每个板块必须开启 Deep Research，单独一次会话。**

**使用方法：** 对每个板块重复使用以下提示词，每次替换 `[BLOCK_TOPIC]` 和 `[BLOCK_PURPOSE]`。

**输出如何传递到下一步：** 所有板块的 Step 4B 输出合并后粘贴到 Step 4C、Step 6C 和 Step 7B。

---

**提示词（每个板块重复一次）：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Please conduct a focused literature review on the following thematic block.

Block topic: [BLOCK_TOPIC]
  示例：填入该板块的主题，如 "urban spatial expansion and land use change"

Purpose of this block in my research:
[BLOCK_PURPOSE]
  示例：说明该板块对本研究的作用，如 "to establish the scale and trajectory
  of urban expansion globally, which contextualizes why the spatial
  allocation of new built-up land matters for disaster risk"

Using Deep Research (web search), identify and review high-impact published
papers relevant to this block. Prioritize the following journals: Nature,
Science, PNAS, Nature Communications, American Economic Review, Journal of
Urban Economics, Journal of Political Economy, Journal of Development
Economics, Review of Economics and Statistics, Urban Studies, Landscape and
Urban Planning, and equivalent top-tier field journals. Cover the past 10 to
15 years; include foundational earlier works where directly relevant.

For each paper, provide:
| Authors | Year | Title | Journal | DOI | Core finding | Method used |
| Key limitation | Relevance to my research |

Then provide:
1. A narrative summary (3-5 sentences): how has the field in this block
   evolved? What debates or tensions exist? What remains unresolved?
2. A list of 1 to 3 unresolved questions or gaps specific to this block.

Requirements:
- Every paper must have a verifiable DOI.
- Do not fabricate titles, author names, or journal names.
- Mark any item you could not fully verify with WARNING [UNVERIFIED].
- Provide a Citation Verification Checklist at the end.
All output in English. Do not use em-dashes.
```

**预期输出（每个板块）：** 文献表 + 板块叙述摘要 + 板块内未解决问题列表 + 引文核查清单。

> **→ 衔接下一步：** 所有板块完成后，将所有输出合并，粘贴到 Step 4C。

---

## Step 4C — 综合 GAP 定位

**目的：** 将所有板块的综述结果综合分析，精确定位本研究填补的 GAP，生成研究线索表和可直接用于 Introduction 的 GAP 桥接段落。

**输入：** 粘贴全部 Step 4B 输出 + Step 0 和 Step 3 摘要。**本步不做新的文献搜索。**

**输出如何传递到下一步：** 研究线索表和 GAP 桥接段落将粘贴到 Step 5、Step 6A、Step 6C 和 Step 7B。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

I have completed thematic literature reviews for [N] blocks. Please
synthesize these reviews to produce a structured research gap statement.

All block summaries and narrative paragraphs (Steps 4B, all blocks):
[PASTE ALL STEP 4B OUTPUTS]

Research scope and results architecture (Steps 0 and 3):
[PASTE RELEVANT OUTPUTS]

Please provide the following, entirely in English:

1. A "research strands" table presenting each block as a distinct line
   of inquiry:
   | Strand # | Strand label | Representative papers (Author, Year, DOI) |
   | Core finding | Key limitation |
   | How my study extends or bridges this strand |

2. A precise research gap statement (2-4 sentences): what specific question
   has existing research NOT answered, and why does it matter that it has
   not been answered?

3. A one-sentence contribution statement: what does this study do that no
   existing study has done? Make it specific and falsifiable.

4. A gap-bridging narrative paragraph (5-8 sentences) suitable for direct
   use in the Introduction. This paragraph should connect the strands to
   the gap to the contribution in a logical arc. Cite only papers from
   the provided block summaries. Do not use em-dashes.

Requirements:
- Only cite papers that appear in the provided block summaries.
  Do not introduce new papers at this stage.
All output in English. Do not use em-dashes.
```

**预期输出：** 研究线索表 + GAP 精确表述 + 研究贡献一句话 + Introduction 可直接使用的 GAP 桥接段落。

> **→ 衔接下一步：** 将本步四项输出全部保存，粘贴到 Step 5。

---

## Step 5 — 故事流设计 → 摘要初稿

**目的：** 组装论文的五个叙事节点（宏观背景、领域背景与 GAP、本研究做了什么、发现、宏观启示），并综合为 200–250 词的摘要初稿，定量结果部分用占位符标记。

**输入：** 粘贴 Step 0、Step 1-2 关键决策、Step 3 和 Step 4C 的输出。

**输出如何传递到下一步：** 摘要是 Step 6A–7D 的叙事种子，完成实证分析后用真实结果替换占位符。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

I am now ready to design the narrative structure of my paper and draft an
abstract. Please work through the following five nodes sequentially,
producing one section at a time, then synthesize them into an abstract.

Inputs:
- Research scope (Step 0): [PASTE]
- Data and key methodological decisions (Steps 1-2): [PASTE SUMMARY]
- Results architecture (Step 3): [PASTE]
- GAP synthesis: gap statement, strands table, and gap-bridging narrative
  (Step 4C): [PASTE]

Node 1 (Macro context, 2-4 sentences): Why does the problem addressed by
this study matter in the real world? Frame the broader economic, social,
environmental, or policy stakes. Do not cite papers in this node. Do not
fabricate statistics.

Node 2 (Field context and gap, 3-5 sentences): What is already known in
this field, and what is the specific gap? Draw directly on the research
strands and gap statement from Step 4C. End with the precise gap statement.

Node 3 (What this study does, 2-3 sentences): Describe the data used, the
empirical strategy, and the type of result produced. Write in the present
tense. Do not state specific numerical results yet; use
[PLACEHOLDER: describe finding type] for all quantitative outcomes.

Node 4 (Broad implications, 2-3 sentences): What does this study contribute
to science and policy? Name the specific type of decision-maker or policy
domain that benefits from these results.

Node 5 (Abstract, 200-250 words): Synthesize nodes 1-4 into a single
abstract following this structure:
  - Sentences 1-2: macro context and problem
  - Sentences 3-4: gap and why existing research has not addressed it
  - Sentences 5-6: what this study does (data, method, scope)
  - Sentences 7-8: main findings (use [PLACEHOLDER: result] for numbers)
  - Sentences 9-10: implications

Requirements:
- Do not fabricate numerical results anywhere.
  Use [PLACEHOLDER: describe finding type] for all quantitative results.
- Do not use em-dashes.
All output in English. Academic register throughout.
```

**预期输出：** 五个叙事节点段落 + 200–250 词摘要初稿（含 PLACEHOLDER 标记）。

> **→ 衔接下一步：** 将五个节点段落和摘要全部保存，粘贴到 Step 6A。

---

## Step 6A — Introduction：段落级提纲

**目的：** 确定 Introduction 的段落数量，为每段写出核心论点句，建立段落间的逻辑转折链条。

**输入：** 粘贴 Step 5 的摘要和叙事节点，以及 Step 4C 的 GAP 综合结果。

**输出如何传递到下一步：** 段落提纲表输入 Step 6B（二级提纲）。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Based on the abstract and narrative structure from Step 5, please produce
a paragraph-level outline for the Introduction section of this paper.

Abstract (Step 5, Node 5): [PASTE]
Story flow nodes 1-4 (Step 5): [PASTE]
Research strands and gap (Step 4C): [PASTE]

Please provide the following, in English:

1. A recommended number of paragraphs for the Introduction. For a standard
   10,000-word empirical paper, this is typically 4 to 7 paragraphs.
   Justify the number briefly.

2. A paragraph outline table with one row per paragraph:
   | Para # | Topic sentence (one sentence summarizing the paragraph's
   argument, written as a declarative statement, not a question) |
   | Story node it addresses |
   | Logical connector opening the next paragraph
   (e.g., "However, ...", "Building on this evidence, ...",
   "Despite this progress, ...", "To address this gap, ...") |

3. A one-paragraph note on the overall logical arc: how does the
   Introduction move from the general problem to the specific contribution?

4. Identify where the contribution statement appears in the Introduction
   (which paragraph). Draft a 1-2 sentence contribution statement that is
   specific and testable (i.e., it makes a concrete empirical claim about
   what the study establishes).

Requirements:
- Do not cite papers in this step. This step is about structure only.
- Do not use em-dashes.
All output in English.
```

**预期输出：** 段落提纲表 + 逻辑弧说明 + 研究贡献陈述草稿。

> **→ 衔接下一步：** 将段落提纲表粘贴到 Step 6B。

---

## Step 6B — Introduction：二级提纲（段内逻辑，无需引文）

**目的：** 将 Step 6A 的每个段落扩展为 2–4 个子要点，明确段内内容类型和展开顺序。本步无需具体引文。

**输入：** 粘贴 Step 6A 段落提纲表。

**输出如何传递到下一步：** 两级提纲作为 Step 6C 内容填充的骨架。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Based on the paragraph-level outline from Step 6A, please expand each
paragraph into a two-level outline.

Paragraph-level outline (Step 6A): [PASTE]

For each paragraph, provide the following in nested Markdown list format:

## Paragraph [N]: [Topic sentence from Step 6A]
*Within-paragraph ordering logic: [e.g., general to specific,
chronological, problem-to-evidence, known-to-unknown]*
- Sub-point 1: [One action sentence describing what type of content goes
  here, e.g., "Quantify the global scale of urban expansion since 1985
  using aggregate land-cover statistics."]
- Sub-point 2: [...]
- Sub-point 3: [...]

Each sub-point should specify WHAT TYPE OF CONTENT is needed, not the
actual content itself. Aim for 2 to 4 sub-points per paragraph.

Requirements:
- Do not cite specific papers or state specific numbers in this step.
- Do not use em-dashes.
All output in English.
```

**预期输出：** 完整两级提纲（Markdown 嵌套列表格式）。

> **→ 衔接下一步：** 将两级提纲连同 Step 4B 全部文献表一起粘贴到 Step 6C。

---

## Step 6C — Introduction：内容填充（使用 Step 4 文献库，无需 Deep Research）

**目的：** 按两级提纲逐段写作完整 Introduction，仅从 Step 4 已建立的文献库中调取引文，不做任何新的文献搜索。每句有据可查，每段末附 APA 7th 参考文献列表。

**注意：本步不开启 Deep Research。**

**输入：** 粘贴完整两级提纲（Step 6B）+ 所有 Step 4B 文献表。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Please write the complete Introduction section of this paper. You must draw
exclusively on the literature library provided below. Do NOT introduce any
papers not present in this library.

Two-level outline (Step 6B): [PASTE FULL TWO-LEVEL OUTLINE]

Literature library (all papers from Step 4B, all blocks):
[PASTE ALL STEP 4B TABLES IN THIS FORMAT:
Authors | Year | Title | Journal | DOI | Core finding | Relevance to research]

Writing instructions:
1. Follow each paragraph's two-level outline exactly. Do not skip
   sub-points or change their order without explicit justification.
2. Every factual or interpretive claim must be supported by an in-text
   citation in the format (Author, Year) or (Author et al., Year).
3. At the end of each paragraph, insert a reference block listing all
   papers cited in that paragraph, formatted in APA 7th edition with DOIs.
4. If a sub-point cannot be supported by any paper in the literature library,
   write: WARNING [NO SUPPORTING CITATION IN LIBRARY - supplementary
   search required], then continue to the next sub-point.
5. Do NOT fabricate numbers, statistics, or quantitative claims. Every
   number must come from a paper in the library. If a needed statistic
   is not available, write [STATISTIC NEEDED: describe the type of data
   required here].
6. Write in formal academic English. Target 150-250 words per paragraph.
   Avoid repeating information across paragraphs.
7. Do not use em-dashes anywhere.

At the end of the full Introduction, provide:
(a) A complete reference list (APA 7th edition, with DOIs) for all cited papers
(b) A Citation Verification Checklist confirming that each DOI comes from
    the provided library
```

**预期输出：** 完整 Introduction 正文 + 每段末参考文献块 + 末尾完整 APA 7th 参考文献列表 + 引文核查清单。

> **→ 衔接下一步：** 完成实证分析后，将实际结果填入 Step 5 摘要的占位符，然后开始 Step 7。

---

## Step 7A — Discussion：结论（Conclusion）

**目的：** 总结主要发现，在估计量边界内明确说明发现的意义，以宏观重要性收尾，不重复摘要内容。

**前提条件：** 发送此提示词之前，先将实际实证结果填入 `[ACTUAL FINDINGS]`，替换所有 PLACEHOLDER。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Please write the Conclusion subsection of the Discussion for this paper.

Main findings (fill in actual results):
[ACTUAL FINDINGS: list each finding with direction, magnitude, and
confidence level. Example: "A one-standard-deviation increase in X is
associated with a Y% reduction in Z (p < 0.01, 95% CI: [a, b])."]

Abstract with real results (updated from Step 5): [PASTE]
Contribution statement (from Step 6A): [PASTE]

Writing instructions:
1. Summarize the main findings in 3 to 5 sentences. Do not simply
   restate the abstract.
2. State explicitly what these findings establish at the level of the
   estimand defined in Step 0.
3. Use hedged language where identification assumptions may not hold
   perfectly (e.g., "the evidence is consistent with...", "the results
   suggest...", "under the identifying assumption that...").
4. Do not overstate causal language beyond what the design supports.
5. Close with one sentence on the broader significance of the finding
   for science or policy.
6. Do not use em-dashes. All output in English. Academic register.
```

**预期输出：** Conclusion 子节（5–8 句话）。

> **→ 衔接下一步：** 将实际结果和 Conclusion 文本保存，粘贴到 Step 7B。

---

## Step 7B — Discussion：与前人研究比较（Comparison to Prior Work）

**目的：** 将本研究的每个主要发现与 Step 4 文献库中最相关的先前研究进行结构化比较，明确说明一致、延伸还是分歧，并对分歧提出合理解释。

**仅使用 Step 4 文献库，不做新的文献搜索。**

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Please write the "Comparison to Prior Work" subsection of the Discussion.
Draw only on the literature library compiled in Step 4. Do NOT introduce
papers not in that library.

Main findings: [PASTE ACTUAL FINDINGS]
Literature library (Step 4B, all blocks): [PASTE]
Research strands table (Step 4C): [PASTE]

Writing instructions:
1. For each main finding, identify the most directly comparable prior
   studies from the library. State clearly whether the finding is:
   (a) consistent with prior work, (b) an extension of prior work,
   or (c) in tension with prior work.

2. Structure each comparison using the following format:
   "[Finding X] is consistent with / extends / diverges from
   [Author et al., Year, DOI] in the following respect: [explanation]."

3. For any divergence, propose at least one plausible explanation
   (e.g., difference in geographic context, scale of analysis,
   identification strategy, time period, or outcome variable).

4. Cite only papers from the provided literature library.
   Do not fabricate prior results.

5. Do not use em-dashes. All output in English. Academic register.
```

**预期输出：** 每个主要发现对应一个结构化比较段落。

> **→ 衔接下一步：** 将 7A 和 7B 文本保存，粘贴到 Step 7C。

---

## Step 7C — Discussion：研究局限性（Limitations）

**目的：** 按三类局限性（数据、识别、外推）精确陈述本研究的局限，说明每条局限存在的真实原因，并指出未来研究如何改进。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Please write the Limitations subsection of the Discussion.

Research design (Steps 0 and 2): [PASTE]
Datasets used (Step 1): [PASTE KEY DATASETS AND THEIR CONSTRAINTS]
Main findings: [PASTE ACTUAL FINDINGS]

Writing instructions:
1. Identify 3 to 5 genuine limitations. Organize them into three categories:
   (a) data limitations, (b) identification limitations,
   (c) generalizability limitations.

2. For each limitation, provide:
   - A precise description: what cannot be claimed or ruled out because
     of this limitation?
   - The specific reason this limitation exists (e.g., data not publicly
     available at required granularity, identification assumption cannot be
     directly tested, sample restricted to X context).
   - A statement of whether and how future research could address it.

3. Write limitations honestly but not self-defeatingly. A limitation
   should be stated with precision, not as a vague disclaimer.

4. Do not use em-dashes. All output in English. Academic register.
```

**预期输出：** Limitations 子节，按三类组织，共 3–5 条局限。

> **→ 衔接下一步：** 将局限性文本保存，粘贴到 Step 7D。

---

## Step 7D — Discussion：贡献与政策启示

**目的：** 在承认局限性的前提下，精确陈述学术贡献，并提出每条均可落地、可追溯到具体发现的政策建议。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Please write the final subsection of the Discussion, covering both academic
contributions and policy implications.

Main findings: [PASTE ACTUAL FINDINGS]
Limitations (Step 7C): [PASTE]
Research gap and strands (Step 4C): [PASTE]

Part 1: Academic contributions (3-4 sentences).
Despite the limitations listed above, state precisely what this study
contributes to scientific knowledge. Be specific: which gap does it fill?
What methodological advance does it make, if any? What type of evidence
does it provide that did not exist before?

Part 2: Policy implications (3 to 5 recommendations).
For each recommendation, provide the following four elements:
  WHO: which actor should take action (e.g., municipal planning authority,
       national disaster risk reduction agency, urban developers,
       international development finance institutions)
  WHAT: the specific action recommended (e.g., "revise residential zoning
       regulations to exclude zones identified as high-risk by [specific
       criterion derived from findings]")
  WHY: how this action connects to a specific finding from this study
       (state the finding explicitly)
  EXPECTED OUTCOME: what risk reduction or planning improvement would
       result from this action

Requirements:
- Do NOT write vague recommendations such as "policymakers should pay
  more attention to disaster risk." Every recommendation must be
  operationally specific and traceable to a finding.
- Do not use em-dashes. All output in English. Academic register.
```

**预期输出：** 学术贡献段落（3–4 句）+ 3–5 条结构化政策建议（每条含 WHO / WHAT / WHY / EXPECTED OUTCOME）。

> **→ 衔接下一步：** 至此论文主体写作完成，进入 Step 8 整理参考文献。

---

## Step 8 — 参考文献 Excel 整理

**目的：** 将 Step 4、6、7 中出现的所有文献去重、结构化，生成可直接粘贴进 Excel 的 CSV 表格，并对每条文献的 DOI 验证状态进行标注。

---

**提示词：**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Please compile a complete, deduplicated reference list from all the
literature collected across this research project.

Paste all literature sources here:
[PASTE: all Step 4B tables + Step 6C reference list + Step 7B references]

Instructions:
1. Deduplicate: if the same paper appears more than once, keep one entry.

2. For each unique paper, provide one row using | as the column delimiter:

Title | Authors (Last, F.M. format for all authors) | Year | Journal |
Volume | Issue | Pages | DOI | Core finding (1-2 sentences) |
Method used | Where cited in this paper
(e.g., Intro Para 2; Discussion 7B) | DOI verified (Yes / WARNING)

3. Sort rows alphabetically by the first author's last name.

4. For every DOI, confirm whether it was verified during the literature
   search. Mark unverified DOIs as: WARNING [UNVERIFIED DOI - check].

5. If a paper is missing a DOI, write [DOI NOT FOUND] in that field.

6. After the table, provide a summary line:
   Total references: X | Verified DOIs: Y | Unverified: Z | Missing: W

Requirements:
- Do not add papers that did not appear in the provided source tables.
- Output the CSV table first, then the summary line.
All output in English. Do not use em-dashes.
```

**预期输出：** 竖线分隔 CSV 表格（可直接粘贴进 Excel）+ 汇总统计行。

---

## 附录 A — 最终研究方案 .md 文件空白模板

使用以下空白模板，将各步骤输出组装为完整研究方案文件，结构参照 `Research_Design_V10_Global.md`。

```markdown
# [Working Title]
**[Subtitle if applicable]**

*Research Design [Version] | [Date]*

---

## Table of Contents
- [0. Research Overview](#sec-0)
- [1. Theoretical Framework and Literature Position](#sec-1)
- [2. Data Architecture](#sec-2)
- [3. Unit of Analysis Definition](#sec-3)
- [4. Dependent Variable](#sec-4)
- [5. Treatment Variable](#sec-5)
- [6. Control Variables](#sec-6)
- [7. Core Model and Causal Identification](#sec-7)
- [8. Heterogeneity Analysis](#sec-8)
- [9. Robustness Checks and Causal Validation](#sec-9)
- [10. Figure and Table Logic](#sec-10)
- [11. Key References](#sec-11)

---

## 0. Research Overview
[粘贴：Step 0 研究范围表 + 估计量边界说明]

### 0.1 Core Research Questions
[粘贴：Step 3 的研究问题列表 RQ1–RQN]

### 0.2 Identification Logic
[粘贴：Step 2 的识别假设 + 固定效应结构说明]

---

## 1. Theoretical Framework and Literature Position

### 1.1 Research Gap: The Missing Strand
[粘贴：Step 4C 的研究线索表 + GAP 精确表述]

### 1.2 Key Methodological Predecessors
[粘贴：Step 4B 方法论板块的叙述摘要]

---

## 2. Data Architecture
[粘贴：Step 1A + 1B 数据集表格]

---

## 3. Unit of Analysis Definition
[定义分析单位的操作化方式，包括聚合或空间处理步骤]

---

## 4. Dependent Variable
[定义因变量的构造方法、变换方式与解释]

---

## 5. Treatment Variable
[定义处理变量/核心解释变量、阈值与测量方法]

---

## 6. Control Variables
[列出控制变量、数据来源和纳入理由]

---

## 7. Core Model and Causal Identification
[粘贴：Step 2 的模型方程 + 固定效应结构 + 识别策略]

---

## 8. Heterogeneity Analysis
[粘贴：Step 3 的异质性变量规格]

---

## 9. Robustness Checks and Causal Validation
[粘贴：Step 3 的稳健性检验列表 + Step 2 的识别威胁与诊断方案]

---

## 10. Figure and Table Logic
[粘贴：Step 3 的图表规划表 + 证据链叙述]

---

## 11. Key References
[粘贴：Step 8 的 APA 7th 参考文献列表]
```

---

## 附录 B — Claude Code + Zotero MCP 辅助核查（可选）

如果你使用 Zotero 管理文献，可在 Claude Code 中通过 Zotero MCP 对 GPT 检索到的文献进行交叉核查。

**使用场景：**
1. Step 4B 检索到文献后，在 Claude Code 中查询本地 Zotero 文库，确认该文献是否已收录、DOI 是否一致。
2. 对 GPT 给出的 DOI 进行二次验证，防止捏造。
3. 从已读文献的笔记和摘要中调取内容，辅助 Step 5–7 的叙事设计。

**在 Claude Code 中发送的示例指令：**
> "搜索我的 Zotero 文库中与城市扩张和洪水风险相关的文献，列出标题、作者、年份和 DOI。"

> "查找 DOI 为 10.xxxx/xxxxx 的文献，确认它是否在我的 Zotero 文库中，并返回摘要。"

---

*指南版本：1.0 | 适用于任意实证研究方向*
