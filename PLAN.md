# Biology Research Assistant — Example Plan

## Overview

A scientific research pipeline that assists biology researchers through the full research
lifecycle: literature review, hypothesis generation, experiment design, data analysis protocol
creation, and paper drafting. Demonstrates specialized agent roles (literature reviewer,
statistician, scientific writer), manual gates for human researcher approval, output contracts
with structured experiment designs, and citation management.

## Agents

| Agent | Model | Role |
|---|---|---|
| **literature-reviewer** | claude-haiku-4-5 | Searches and summarizes relevant papers, extracts key findings, builds citation database |
| **hypothesis-generator** | claude-sonnet-4-6 | Synthesizes literature findings into testable hypotheses, uses sequential thinking for logical reasoning |
| **experiment-designer** | claude-opus-4-6 | Designs rigorous experiments: controls, variables, sample sizes, protocols, equipment lists |
| **statistician** | claude-sonnet-4-6 | Defines statistical analysis plans: tests, power calculations, significance thresholds, visualization specs |
| **paper-writer** | claude-sonnet-4-6 | Drafts manuscript sections following journal conventions: abstract, intro, methods, results framework, discussion |
| **peer-reviewer** | claude-opus-4-6 | Reviews the complete research package for scientific rigor, methodology gaps, and logical consistency |

## Phase Pipeline

```
literature-search
    |
literature-synthesize
    |
generate-hypotheses
    |
researcher-approval (manual gate)
    |
design-experiment
    |
statistical-plan
    |
methodology-review --> verdict
    |           \
    |            rework --> design-experiment
    |
draft-paper
    |
peer-review --> verdict
    |           \
    |            rework --> draft-paper
    |            fail --> generate-hypotheses
    |
compile-package (command phase)
```

## Phases Detail

### 1. `literature-search` (agent: literature-reviewer)
- Read research topic and scope from `input/research-brief.md` via filesystem MCP
- Search for relevant papers, reviews, and preprints
- For each source: extract title, authors, year, journal, DOI, key findings, methodology, limitations
- Build initial citation database
- Output `workspace/citations.json` (structured citation records)
- Output `workspace/search-summary.md` (search strategy and coverage report)

### 2. `literature-synthesize` (agent: literature-reviewer)
- Read citations database and search summary
- Use sequential thinking MCP for cross-paper analysis
- Identify: consensus findings, contradictions, gaps in knowledge, emerging trends
- Map relationships between findings (supports, contradicts, extends)
- Output `workspace/literature-synthesis.json` (structured synthesis with gap analysis)
- Output `workspace/literature-review.md` (narrative literature review draft)

### 3. `generate-hypotheses` (agent: hypothesis-generator)
- Read literature synthesis and research brief
- Use sequential thinking MCP for logical derivation
- Generate 2-4 testable hypotheses ranked by:
  - Novelty (how much does this advance the field?)
  - Feasibility (can this be tested with standard lab equipment?)
  - Impact (what would confirming/refuting this mean?)
- For each hypothesis: state null hypothesis, alternative hypothesis, predicted outcomes, falsifiability criteria
- Output `workspace/hypotheses.json` (structured hypothesis set)

### 4. `researcher-approval` (manual gate)
- Pauses workflow for human researcher review
- Presents: literature synthesis, knowledge gaps, proposed hypotheses with rankings
- Researcher decides: approve hypotheses and continue, rework (back to generate-hypotheses), or redirect research scope
- This gate ensures human domain expertise guides the research direction

### 5. `design-experiment` (agent: experiment-designer)
- Read approved hypotheses, literature synthesis, and research brief
- Use sequential thinking MCP for rigorous experimental design
- For each approved hypothesis, design experiment including:
  - Independent variables and manipulation method
  - Dependent variables and measurement method
  - Control conditions (positive, negative, vehicle controls)
  - Sample size justification (preliminary power analysis)
  - Randomization and blinding strategy
  - Step-by-step protocol with timing
  - Equipment and reagent list with catalog numbers
  - Biosafety and ethical considerations
  - Expected timeline
- Output `workspace/experiment-design.json` (structured experiment specification)
- Output `workspace/protocol.md` (human-readable bench protocol)

### 6. `statistical-plan` (agent: statistician)
- Read experiment design and hypotheses
- Use sequential thinking MCP for statistical reasoning
- Define analysis plan including:
  - Primary and secondary endpoints
  - Statistical tests for each hypothesis (t-test, ANOVA, chi-square, regression, etc.)
  - Power analysis with effect size estimates (from literature)
  - Multiple comparison corrections (Bonferroni, FDR, etc.)
  - Assumptions to check (normality, homoscedasticity, independence)
  - Handling of missing data
  - Visualization specifications (plots, charts, tables)
  - Software and packages to use
- Output `workspace/statistical-plan.json` (structured analysis plan)
- Output `workspace/analysis-protocol.md` (human-readable analysis guide)

### 7. `methodology-review` (agent: peer-reviewer)
- Read experiment design, statistical plan, hypotheses, and literature synthesis
- Evaluate scientific rigor:
  - Are controls adequate?
  - Is sample size sufficient?
  - Are statistical tests appropriate?
  - Are there confounding variables not accounted for?
  - Is the protocol reproducible?
  - Are ethical considerations addressed?
- **Decision contract**: must issue verdict: `advance`, `rework`, `fail`
  - `advance` — methodology is sound, proceed to paper drafting
  - `rework` — specific issues identified, loop back to `design-experiment` with feedback
  - `fail` — fundamental problems, hypotheses need rethinking
- Output `workspace/methodology-review.json` (structured review with verdict and feedback)

### 8. `draft-paper` (agent: paper-writer)
- Read all workspace artifacts: literature review, hypotheses, experiment design, statistical plan
- Read citation database for proper references
- Draft manuscript sections:
  - Abstract (structured: background, objective, methods, expected results, significance)
  - Introduction (context, gap, hypothesis, approach)
  - Methods (experiment design + statistical plan, formatted for journal submission)
  - Expected Results (predicted outcomes for each hypothesis, with planned figures/tables)
  - Discussion (implications, limitations, future directions)
  - References (formatted citations)
- Output `workspace/manuscript-draft.md` (complete manuscript draft)
- Output `workspace/figures-plan.json` (planned figures and tables)

### 9. `peer-review` (agent: peer-reviewer)
- Read complete manuscript draft plus all supporting workspace artifacts
- Evaluate the paper for:
  - Scientific accuracy and logical consistency
  - Methods clarity and reproducibility
  - Appropriate use of citations
  - Writing quality and journal conventions
  - Completeness of all required sections
  - Internal consistency (methods match analysis plan, citations match claims)
- **Decision contract**: must issue verdict: `advance`, `rework`, `fail`
  - `advance` — paper is ready for researcher review
  - `rework` — writing or structural issues, loop back to `draft-paper`
  - `fail` — fundamental scientific issues, back to `generate-hypotheses`
- Output `workspace/peer-review.json` (structured review with scores and feedback)

### 10. `compile-package` (command phase)
- Assemble all outputs into `output/` directory
- Generate research package: `output/research-package.json` (all structured data)
- Generate final manuscript: `output/manuscript.md`
- Generate literature review: `output/literature-review.md`
- Generate bench protocol: `output/bench-protocol.md`
- Generate analysis protocol: `output/analysis-protocol.md`
- Generate citation list: `output/references.json`
- Generate manifest: `output/manifest.json`

## Workflow Definitions

### Primary: `biology-research` (full pipeline)
```yaml
phases:
  - literature-search
  - literature-synthesize
  - generate-hypotheses
  - researcher-approval
  - design-experiment
  - statistical-plan
  - methodology-review:
      on_verdict:
        rework:
          target: design-experiment
        fail:
          target: generate-hypotheses
      max_rework_attempts: 3
  - draft-paper
  - peer-review:
      on_verdict:
        rework:
          target: draft-paper
        fail:
          target: generate-hypotheses
      max_rework_attempts: 2
  - compile-package
```

### Secondary: `quick-review` (literature review only)
```yaml
phases:
  - literature-search
  - literature-synthesize
  - compile-package
```

### Tertiary: `hypothesis-only` (up through hypothesis generation)
```yaml
phases:
  - literature-search
  - literature-synthesize
  - generate-hypotheses
```

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| filesystem | @modelcontextprotocol/server-filesystem | Read research briefs, write workspace and output files |
| sequential-thinking | @modelcontextprotocol/server-sequential-thinking | Structured scientific reasoning for hypothesis generation, experiment design, statistical planning, and peer review |

## Supporting Files

### Config
- `config/journal-style.yaml` — Target journal formatting conventions (section requirements, citation style, word limits)
- `config/lab-equipment.yaml` — Available lab equipment and capabilities (constrains experiment design)
- `config/statistical-defaults.yaml` — Default significance thresholds, power requirements, preferred software

### Sample Data
- `input/research-brief.md` — A realistic research brief: "Investigating the role of gut microbiome composition in modulating immune response to checkpoint inhibitor therapy in colorectal cancer models"
- `input/prior-results/pilot-data.md` — Sample pilot study data from preliminary experiments

### Templates
- `templates/manuscript-template.md` — Journal manuscript template with section headings and guidelines
- `templates/protocol-template.md` — Lab protocol template with safety and equipment sections

### Output
- `output/` — Final deliverables (manuscript, protocols, citation list)
- `workspace/` — Intermediate artifacts (parsed literature, hypotheses, designs, reviews)

## AO Features Demonstrated

1. **Specialized agent roles** — 6 agents mirroring real research team roles (reviewer, designer, statistician, writer)
2. **Manual approval gates** — Human researcher approves hypotheses before expensive experiment design
3. **Output contracts** — Structured JSON between every phase (citations, hypotheses, experiment specs, stats plans)
4. **Decision contracts** — Methodology review (advance/rework/fail) and peer review (advance/rework/fail) with distinct routing
5. **Phase routing with rework loops** — Failed methodology sends back to experiment design; failed peer review sends back to drafting or hypothesis generation
6. **Multi-model routing** — Haiku for literature parsing, Sonnet for synthesis/statistics/writing, Opus for experiment design and peer review
7. **Sequential-thinking MCP** — Used in 4 phases for structured scientific reasoning
8. **Filesystem MCP** — Read research briefs, manage workspace artifacts, compile output packages
9. **Command phases** — Shell command for final package assembly
10. **Multiple workflows** — Full research pipeline + quick literature review + hypothesis-only
11. **Citation management** — Structured citation database built and maintained across phases

## README Outline

1. One-liner: "AI-powered biology research assistant — from literature review to manuscript draft"
2. What it does (paragraph)
3. Workflow diagram (ASCII)
4. Quick start: `cd examples/biology-lab && ao daemon start`
5. Agents table
6. How it works (phase-by-phase walkthrough)
7. Understanding the review gates (methodology review + peer review)
8. Configuration (journal style, lab equipment, statistical defaults)
9. Sample research brief
10. AO features demonstrated
11. Disclaimer: not a substitute for actual scientific peer review
