# Research Design Development: Step-by-Step GPT Prompt Guide

*A reusable workflow for building a complete academic research design from scratch.*
*Prompts are written for GPT (with Deep Research where indicated). All outputs are in English.*

---

## How to Use This Guide

### Overall Workflow

```
Step 0  →  Step 1  →  Step 2  →  Step 3
 (Scope)   (Data)   (Methods)  (Results arch.)
                                    ↓
                               Step 4A
                           (Lit. block plan)
                                    ↓
                     Step 4B × N blocks (Deep Research)
                                    ↓
                               Step 4C
                             (GAP synthesis)
                                    ↓
                               Step 5
                          (Story flow + Abstract)
                                    ↓
                    Step 6A → Step 6B → Step 6C
                     (Intro outline → fill)
                                    ↓
                    Step 7A → 7B → 7C → 7D
                           (Discussion)
                                    ↓
                               Step 8
                          (Reference Excel)
```

### When to Enable GPT Deep Research

| Step | Deep Research Required? | Reason |
|------|------------------------|--------|
| Step 1A | Yes (web search) | Verify dataset URLs |
| Step 1B | Yes | Find frontier papers and their datasets |
| Step 2 | Recommended | Find methodological precedents |
| Step 4A | No | Structure planning only |
| Step 4B | **Yes, each block** | Core literature retrieval |
| Step 4C | No | Synthesis of already-retrieved literature |
| Step 5 | No | Narrative design from prior outputs |
| Step 6A–6B | No | Outline structuring only |
| Step 6C | **No** | Uses only the Step 4 library |
| Step 7A | No | Synthesis from actual results |
| Step 7B | **No** | Uses only the Step 4 library |
| Step 7C–7D | No | Analytical writing |
| Step 8 | No | Compilation only |

### Placeholder Convention

- `[PASTE ...]` — replace with the actual output from the indicated prior step
- `[TOPIC]` — your research topic in 3–5 words
- `[BLOCK_TOPIC]` — the specific thematic block for one literature review session
- `[ACTUAL FINDINGS]` — filled in after you have run your empirical analysis
- `[PLACEHOLDER: ...]` — do not fill in yet; leave as-is until results are available

---

## Universal System Prompt Header

**Paste this block at the very top of every GPT conversation before your step-specific prompt.**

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

## Step 0 — Research Scope Definition

**Purpose:** Lock down the research object, causal direction, unit of analysis, temporal and spatial scope, and estimand boundary before any data or literature work begins. Prevents scope drift in all subsequent steps.

**What you provide:** A 2–4 sentence description of your research idea (can be in Chinese; GPT will output in English).

**How the output feeds forward:** The estimand boundary statement and confounder list from this step are pasted into Steps 1, 2, 4A, and 5.

---

**Prompt:**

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

**Expected output:** Working title + scope table + estimand boundary paragraph + confounder list + identifying assumption.

---

## Step 1A — Public Dataset Discovery

**Purpose:** Identify all major publicly available datasets relevant to the research topic, with verified access information.

**Requires:** Deep Research / web search enabled.

**How the output feeds forward:** Dataset table is pasted into Step 2 (methods design) and Step 3 (results architecture).

---

**Prompt:**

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

**Expected output:** Markdown dataset table + URL Verification Checklist.

---

## Step 1B — Datasets Used in Frontier Research

**Purpose:** Identify which datasets leading published papers in this field have actually used, providing a benchmark for what is both feasible and credible.

**Requires:** Deep Research enabled.

**How the output feeds forward:** Combined with Step 1A output and pasted into Step 2.

---

**Prompt:**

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

**Expected output:** Per-paper dataset table + frontier research dataset summary table + Citation Verification Checklist.

---

## Step 2 — Methodological Design

**Purpose:** Select the causal identification strategy, fixed effects structure, outcome variable specification, and robustness framework, all grounded in methodological precedents with verified citations.

**Requires:** Deep Research recommended for finding methodological references.

**Input:** Paste Step 0 output (scope + confounders) and Step 1 outputs (dataset tables).

**How the output feeds forward:** Pasted into Step 3 (results architecture) and Step 5 (story flow).

---

**Prompt:**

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

**Expected output:** Identification strategy explanation + fixed effects rationale + outcome variable discussion + methods summary table + Citation Verification Checklist.

---

## Step 3 — Results Architecture

**Purpose:** Define all research questions, plan every figure and table, specify heterogeneity analyses with their moderating variables, and articulate the evidence chain connecting the results.

**Input:** Paste Step 0 and Step 2 outputs.

**How the output feeds forward:** Pasted into Step 4A (lit. block planning) and Step 5 (story flow).

---

**Prompt:**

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

**Expected output:** RQ list + results architecture table + evidence chain narrative + heterogeneity variable specifications + robustness check list.

---

## Step 4A — Literature Review Block Planning

**Purpose:** Determine the thematic structure of the literature review before conducting any searches, ensuring each block is purposeful and the final block leads directly to the research gap.

**Input:** Paste Step 0 and Step 3 outputs.

**How the output feeds forward:** Each block identified here becomes one separate Deep Research session in Step 4B.

---

**Prompt:**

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

**Expected output:** Block planning table + gap preliminary paragraph.

---

## Step 4B — Thematic Literature Search (One Session per Block)

**Purpose:** For each block identified in Step 4A, conduct a focused Deep Research session to retrieve high-quality literature. Running one block per session prevents scope overload and maintains retrieval quality.

**Requires:** Deep Research enabled. Repeat this prompt once per block, replacing `[BLOCK_TOPIC]` and `[BLOCK_PURPOSE]` each time.

**How the output feeds forward:** All Step 4B tables are combined and pasted into Step 4C, Step 6C, and Step 7B.

---

**Prompt (repeat for each block):**

```
[PASTE UNIVERSAL SYSTEM PROMPT HEADER ABOVE]

Please conduct a focused literature review on the following thematic block.

Block topic: [BLOCK_TOPIC]
  Example: "urban spatial expansion and land use change"

Purpose of this block in my research:
[BLOCK_PURPOSE]
  Example: "to establish the scale and trajectory of urban expansion globally,
  which contextualizes why the spatial allocation of new built-up land matters
  for disaster risk"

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

**Expected output (per block):** Literature table + narrative summary + unresolved questions list + Citation Verification Checklist.

---

## Step 4C — GAP Synthesis

**Purpose:** Synthesize all thematic blocks into a precise research gap statement, a research strands table, and a gap-bridging narrative paragraph ready for use in the Introduction.

**Input:** Paste all Step 4B outputs and the Step 0 + Step 3 summaries. No new literature search.

**How the output feeds forward:** The strands table and gap narrative are pasted into Steps 5, 6A, 6C, and 7B.

---

**Prompt:**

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

**Expected output:** Research strands table + gap statement + contribution sentence + Introduction-ready gap-bridging paragraph.

---

## Step 5 — Story Flow and Abstract Draft

**Purpose:** Assemble the five narrative nodes of the paper (macro context, field context and gap, what this study does, findings, implications) and synthesize them into a 200-250 word abstract draft, with result placeholders where actual numbers will go.

**Input:** Paste key outputs from Steps 0, 1, 2, 3, and 4C.

**How the output feeds forward:** The abstract is the seed for Steps 6A through 7D and is updated with real results after analysis.

---

**Prompt:**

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

**Expected output:** Five narrative node paragraphs + 200-250 word abstract draft with placeholders.

---

## Step 6A — Introduction: Paragraph-Level Outline

**Purpose:** Determine the number of Introduction paragraphs, define each paragraph's core argument, and map the logical transitions between paragraphs.

**Input:** Paste Step 5 abstract and narrative nodes, and Step 4C gap synthesis.

**How the output feeds forward:** The paragraph table is the input for Step 6B.

---

**Prompt:**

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

**Expected output:** Paragraph outline table + logical arc note + contribution statement draft.

---

## Step 6B — Introduction: Two-Level Outline (No Citations Needed)

**Purpose:** Expand each paragraph from Step 6A into 2-4 sub-points, specifying the type of content and the within-paragraph ordering logic. No citations are required at this stage.

**Input:** Paste Step 6A paragraph outline table.

**How the output feeds forward:** The two-level outline is the input for Step 6C (content fill).

---

**Prompt:**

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

**Expected output:** Full two-level outline in nested Markdown format.

---

## Step 6C — Introduction: Content Fill (Uses Step 4 Library Only)

**Purpose:** Write the complete Introduction by filling in the two-level outline using only the literature collected in Step 4. No new literature search. Every claim must be supported by a paper from the provided library.

**Input:** Paste the full two-level outline (Step 6B) and all Step 4B literature tables.

**How the output feeds forward:** The Introduction text and reference list feed into Step 7 and Step 8.

---

**Prompt:**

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

**Expected output:** Full Introduction text + per-paragraph reference blocks + complete APA 7th reference list + Citation Verification Checklist.

---

## Step 7A — Discussion: Conclusion

**Purpose:** Summarize the main findings without repeating the abstract, state what the findings establish at the level of the estimand, and close with the broader significance.

**Pre-condition:** Replace all `[PLACEHOLDER]` tags with actual empirical results before sending this prompt.

---

**Prompt:**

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

**Expected output:** Conclusion subsection (5-8 sentences).

---

## Step 7B — Discussion: Comparison to Prior Work

**Purpose:** Situate the findings within the existing literature by explicitly comparing each result to the most relevant prior studies from the Step 4 library.

**Uses Step 4 library only. No new literature search.**

---

**Prompt:**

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

**Expected output:** Comparison subsection with one structured paragraph per main finding.

---

## Step 7C — Discussion: Limitations

**Purpose:** State genuine limitations precisely, organized by category, with explanations of why each limitation exists and how future research might address it.

---

**Prompt:**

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

**Expected output:** Limitations subsection organized into three categories, 3-5 limitations total.

---

## Step 7D — Discussion: Contributions and Policy Implications

**Purpose:** State the academic contributions precisely, then provide operationally specific policy recommendations each traceable to a finding.

---

**Prompt:**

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
       national disaster risk reduction agency, urban developers, international
       development finance institutions)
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

**Expected output:** Academic contributions paragraph (3-4 sentences) + 3-5 structured policy recommendations.

---

## Step 8 — Reference List Compilation (Excel-Ready)

**Purpose:** Deduplicate and structure all references from Steps 4, 6, and 7 into a CSV table ready to paste into Excel, with DOI verification status for each entry.

---

**Prompt:**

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

**Expected output:** Pipe-delimited CSV table (paste into Excel) + summary statistics.

---

## Appendix A — Final Research Design Document Template

Use this blank template to assemble all step outputs into a single research design `.md` file, structured analogously to `Research_Design_V10_Global.md`.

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
[PASTE: Step 0 scope table + estimand boundary statement]

### 0.1 Core Research Questions
[PASTE: RQ list from Step 3]

### 0.2 Identification Logic
[PASTE: identifying assumption and fixed effects rationale from Step 2]

---

## 1. Theoretical Framework and Literature Position

### 1.1 Research Gap
[PASTE: research strands table and gap statement from Step 4C]

### 1.2 Key Methodological Predecessors
[PASTE: methodological block summary from Step 4B]

---

## 2. Data Architecture
[PASTE: dataset tables from Steps 1A and 1B]

---

## 3. Unit of Analysis Definition
[Define how the unit of analysis is operationalized; include any
clustering or aggregation procedures]

---

## 4. Dependent Variable
[Define outcome variable construction, transformation, and interpretation]

---

## 5. Treatment Variable
[Define treatment/explanatory variable, thresholds, and measurement]

---

## 6. Control Variables
[List control variables, their sources, and rationale for inclusion]

---

## 7. Core Model and Causal Identification
[PASTE: model equation + fixed effects structure + identification strategy
from Step 2]

---

## 8. Heterogeneity Analysis
[PASTE: heterogeneity variable specifications from Step 3]

---

## 9. Robustness Checks and Causal Validation
[PASTE: robustness check list from Step 3 + identification threat responses
from Step 2]

---

## 10. Figure and Table Logic
[PASTE: results architecture table from Step 3 + evidence chain narrative]

---

## 11. Key References
[PASTE: APA 7th reference list from Step 8]
```

---

## Appendix B — Claude Code + Zotero Cross-Check (Optional)

If you manage your literature in Zotero, you can use the Zotero MCP in Claude Code to cross-check any paper before citing it.

**Use case:** After Step 4B retrieves papers, ask Claude Code to verify whether a specific paper is already in your Zotero library, retrieve its stored metadata, or search for papers on a topic that you may have already collected.

**Example Claude Code command:**
> "Search my Zotero library for papers on urban expansion and flood risk. List title, author, year, and DOI for any matches."

This allows you to (1) avoid duplicating papers already in your library, (2) cross-check DOIs retrieved by GPT against your own verified records, and (3) pull abstracts or notes from papers you have already read to inform the narrative in Steps 5-7.
