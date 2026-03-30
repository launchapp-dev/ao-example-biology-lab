# Biology Research Assistant

AI-powered biology research pipeline — from literature review to manuscript draft, with human researcher approval gates and rigorous scientific peer review.

## What It Does

The Biology Research Assistant guides a research project through the full scientific lifecycle:
it searches and synthesizes the published literature, generates ranked testable hypotheses,
designs rigorous experiments (with controls, power analysis, and step-by-step protocols),
builds a pre-registered statistical analysis plan, and drafts a complete manuscript ready
for researcher review. Two AI peer review gates enforce scientific quality before the
final research package is compiled.

## Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                       biology-research                          │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼
  ┌──────────────┐    Haiku scans literature, builds
  │literature-   │    citation database (citations.json)
  │search        │
  └──────┬───────┘
         │
         ▼
  ┌──────────────┐    Haiku + sequential-thinking identifies
  │literature-   │    gaps, contradictions, emerging trends
  │synthesize    │
  └──────┬───────┘
         │
         ▼
  ┌──────────────┐    Sonnet + sequential-thinking derives
  │generate-     │    2-4 ranked testable hypotheses
  │hypotheses    │
  └──────┬───────┘
         │
         ▼
  ┌──────────────┐    ⏸ HUMAN GATE — researcher reviews
  │researcher-   │    literature & hypotheses, approves
  │approval      │    or redirects
  └──────┬───────┘
         │
         ▼
  ┌──────────────┐    Opus designs full experiment:
  │design-       │    controls, protocol, equipment,
  │experiment    │◄─────────────────────────────┐
  └──────┬───────┘                              │ rework
         │                                      │
         ▼                                      │
  ┌──────────────┐    Sonnet pre-registers       │
  │statistical-  │    analysis plan with         │
  │plan          │    power calculations         │
  └──────┬───────┘                              │
         │                                      │
         ▼                                      │
  ┌──────────────┐    Opus reviews methodology  │
  │methodology-  │──→ advance                   │
  │review        │──→ rework ──────────────────►┘
  └──────┬───────┘──→ fail ─────────────────► generate-hypotheses
         │ advance
         ▼
  ┌──────────────┐    Sonnet drafts full
  │draft-paper   │◄─────────────────────────────┐
  └──────┬───────┘                              │ rework
         │                                      │
         ▼                                      │
  ┌──────────────┐    Opus reviews manuscript   │
  │peer-review   │──→ advance                   │
  └──────┬───────┘──→ rework ──────────────────►┘
         │ advance  ──→ fail ──────────────► generate-hypotheses
         ▼
  ┌──────────────┐    Assembles output/ package
  │compile-      │    (manuscript, protocol,
  │package       │    analysis guide, references)
  └──────────────┘
```

## Quick Start

```bash
# 1. Edit the research brief with your topic
vim input/research-brief.md

# 2. (Optional) Add pilot data
vim input/prior-results/pilot-data.md

# 3. Start the daemon and run the full pipeline
cd examples/biology-lab
ao daemon start
ao queue enqueue \
  --title "gut-microbiome-immunotherapy" \
  --description "Investigating gut microbiome composition in checkpoint inhibitor response" \
  --workflow-ref biology-research

# 4. Monitor progress
ao daemon stream --pretty

# 5. When researcher-approval gate triggers, review and approve:
ao task list        # find the task ID
ao task get <id>    # review context and approve in the UI
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **literature-reviewer** | claude-haiku-4-5 | Searches literature, extracts structured citation data, synthesizes field gaps |
| **hypothesis-generator** | claude-sonnet-4-6 | Derives ranked testable hypotheses from synthesis using sequential reasoning |
| **experiment-designer** | claude-opus-4-6 | Designs rigorous experiments: protocols, controls, power analysis, equipment lists |
| **statistician** | claude-sonnet-4-6 | Pre-registers analysis plans: test selection, power calculations, correction strategies |
| **paper-writer** | claude-sonnet-4-6 | Drafts complete manuscript sections following journal conventions |
| **peer-reviewer** | claude-opus-4-6 | Reviews methodology and manuscripts for scientific rigor, issues advance/rework/fail |

## How It Works

### Phase 1-2: Literature Foundation
The `literature-reviewer` (Haiku) searches PubMed, bioRxiv, and systematic reviews. It
extracts structured citation data — study type, effect sizes, model systems, limitations —
and synthesizes it using sequential-thinking to map consensus, contradictions, and gaps.

### Phase 3: Hypothesis Generation
The `hypothesis-generator` (Sonnet) uses sequential-thinking to derive 2-4 hypotheses
grounded in mechanistic reasoning. Each hypothesis is scored for novelty, feasibility,
and impact. Null and alternative hypotheses are explicitly stated.

### Phase 4: Human Gate (Manual)
The workflow pauses for the researcher to review the literature synthesis and ranked
hypotheses. This ensures domain expertise guides the direction before expensive
experiment design begins. The researcher can approve, modify hypotheses, or redirect scope.

### Phase 5-6: Experimental Design
The `experiment-designer` (Opus) designs a complete experiment: model system selection,
variable definitions, control conditions, step-by-step bench protocol with exact reagent
catalog numbers, equipment list, biosafety classification, and a preliminary power analysis.

The `statistician` (Sonnet) then pre-registers the analysis plan: primary/secondary endpoints,
test selection with justification, full power analysis with effect sizes from the literature,
multiple comparison strategy, assumption checks, and visualization specifications.

### Phase 7: Methodology Review Gate
The `peer-reviewer` (Opus) evaluates scientific rigor across 5 dimensions. Verdict routing:
- **advance** → proceed to paper drafting
- **rework** → return to experiment design with specific feedback (max 3 attempts)
- **fail** → fundamental problems, return to hypothesis generation

### Phase 8: Paper Drafting
The `paper-writer` (Sonnet) drafts a complete manuscript: structured abstract, introduction
with funnel narrative, methods section formatted for submission, expected results with figure
plans, discussion with limitations, and formatted references from the citation database.

### Phase 9: Peer Review Gate
The `peer-reviewer` (Opus) reviews the manuscript for internal consistency, citation quality,
writing clarity, and journal format compliance. Same advance/rework/fail routing.

### Phase 10: Package Compilation
A shell command assembles all outputs into the `output/` directory.

## Understanding the Review Gates

Both review gates (`methodology-review` and `peer-review`) use the same three-verdict system:

| Verdict | Meaning | Routing |
|---|---|---|
| `advance` | Ready to proceed | Next phase |
| `rework` | Fixable issues found | Back to design/drafting with feedback |
| `fail` | Fundamental problems | Back to hypothesis generation |

The `max_rework_attempts` guard (3 for methodology, 2 for peer review) prevents infinite loops.

## Configuration

| File | Purpose |
|---|---|
| `config/journal-style.yaml` | Target journal: section requirements, word limits, citation format |
| `config/lab-equipment.yaml` | Available equipment (constrains experiment design feasibility) |
| `config/statistical-defaults.yaml` | Default alpha, power, preferred software |

## Directory Structure

```
biology-lab/
├── input/
│   ├── research-brief.md          # ← Edit this: your research question
│   └── prior-results/
│       └── pilot-data.md          # ← Optional: preliminary data
├── config/
│   ├── journal-style.yaml
│   ├── lab-equipment.yaml
│   └── statistical-defaults.yaml
├── templates/
│   ├── manuscript-template.md
│   └── protocol-template.md
├── workspace/                     # Intermediate artifacts (AI-generated)
│   ├── citations.json
│   ├── literature-synthesis.json
│   ├── hypotheses.json
│   ├── experiment-design.json
│   ├── statistical-plan.json
│   ├── methodology-review.json
│   ├── manuscript-draft.md
│   └── peer-review.json
└── output/                        # Final deliverables
    ├── manuscript.md
    ├── literature-review.md
    ├── bench-protocol.md
    ├── analysis-protocol.md
    ├── references.json
    └── research-package.json
```

## AO Features Demonstrated

| Feature | Where |
|---|---|
| **Specialized agent roles** | 6 agents mirroring a real research team |
| **Manual approval gate** | `researcher-approval` pauses for human domain expertise |
| **Output contracts** | Structured JSON between every phase (citations, hypotheses, designs, plans) |
| **Decision contracts** | Both review phases issue advance/rework/fail with required fields |
| **Rework loops** | `methodology-review` → back to `design-experiment`; `peer-review` → back to `draft-paper` |
| **Cross-loop routing** | `fail` verdict on either review sends back to `generate-hypotheses` |
| **Multi-model routing** | Haiku (fast parsing) → Sonnet (synthesis/writing) → Opus (design/review) |
| **Sequential-thinking MCP** | Used in 5 phases for structured scientific reasoning |
| **Filesystem MCP** | Read briefs, write workspace artifacts, manage citation database |
| **Command phase** | Shell-based final package assembly |
| **Multiple workflows** | Full pipeline + quick-review + hypothesis-only |
| **max_rework_attempts** | Loop guards prevent infinite rework cycles |

## Requirements

- **AO daemon** running with filesystem and sequential-thinking MCP servers available
- **Node.js** (for MCP servers via npx)
- No external API keys required — all agents use Claude models via AO

## Disclaimer

This tool assists with research planning and manuscript drafting. It does not replace
actual scientific peer review, institutional review, or expert domain knowledge. All
generated protocols, citations, and statistical plans must be verified by qualified
researchers before use in actual experiments.
