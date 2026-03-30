# Biology Research Assistant — Agent Context

This is an AO workflow repository for AI-assisted scientific research in biology.
Six specialized agents collaborate to take a research question from literature review
through manuscript draft.

## Directory Map

| Path | Purpose |
|---|---|
| `input/research-brief.md` | Researcher-provided topic, scope, constraints |
| `input/prior-results/pilot-data.md` | Preliminary data (if available) |
| `input/researcher-notes.md` | Researcher modifications post-approval gate |
| `config/journal-style.yaml` | Target journal formatting requirements |
| `config/lab-equipment.yaml` | Available equipment (bounds experiment feasibility) |
| `config/statistical-defaults.yaml` | Default statistical thresholds and software |
| `workspace/` | Intermediate artifacts — agents read/write here |
| `output/` | Final compiled deliverables — do not write here directly |
| `templates/` | Manuscript and protocol templates |

## Workspace Artifacts (Schema Summary)

**citations.json** — Array of citation objects with: title, authors, year, journal, doi,
pmid, study_type, key_findings[], methodology, model_system, sample_sizes, limitations,
relevance_score, conflicts_of_interest

**literature-synthesis.json** — { themes[], contradictions[], knowledge_gaps[], trends[] }

**hypotheses.json** — { research_question, hypotheses[], recommended_primary, ranking_rationale }

**experiment-design.json** — { hypothesis_id, model_system, independent_variables[],
dependent_variables[], controls[], sample_size, randomization, blinding, protocol_steps[],
equipment[], reagents[], biosafety_level, institutional_approvals[], timeline_days,
technical_pitfalls[] }

**statistical-plan.json** — { primary_endpoint, secondary_endpoints[], power_analysis,
multiple_comparisons, assumption_checks[], missing_data, visualizations[], software,
success_criteria }

**methodology-review.json** — { verdict, overall_score, dimension_scores{}, critical_issues[],
strengths[], feedback_for_designer }

**manuscript-draft.md** — Full manuscript in Markdown (Abstract, Introduction, Methods,
Expected Results, Discussion, References)

**figures-plan.json** — [{ id, title, type, description, data_source }]

**peer-review.json** — { verdict, section_scores{}, overall_score, critical_issues[],
strengths[], feedback_for_writer }

## Review Verdict Rules

Both `methodology-review` and `peer-review` phases issue one of three verdicts:
- `advance` — proceed to next phase
- `rework` — fixable issues, return to previous phase (target specified in workflows.yaml)
- `fail` — fundamental problems, route back to hypothesis generation

Always populate the `feedback_for_designer` or `feedback_for_writer` field with specific,
actionable notes — the next agent will read this field to understand what needs to change.

## Agent Model Assignments

| Agent | Model | Why |
|---|---|---|
| literature-reviewer | claude-haiku-4-5 | Speed-optimized for high-volume literature parsing |
| hypothesis-generator | claude-sonnet-4-6 | Balanced reasoning for hypothesis synthesis |
| experiment-designer | claude-opus-4-6 | Most capable model for rigorous protocol design |
| statistician | claude-sonnet-4-6 | Strong quantitative reasoning for analysis plans |
| paper-writer | claude-sonnet-4-6 | Strong writing capability for manuscript drafting |
| peer-reviewer | claude-opus-4-6 | Maximum rigor for review and quality gate decisions |

## Scientific Standards

- Never fabricate citations — use only DOIs/PMIDs from citations.json
- Sample size justifications must reference actual effect sizes from the literature
- Statistical tests must be appropriate for the data distribution
- All claims in the manuscript must be supported by citations in citations.json
- Protocols must be reproducible — another lab must be able to follow them exactly

## Output Package

The `compile-package` command phase assembles `output/` from `workspace/`.
Do not write directly to `output/` — all intermediate work goes to `workspace/`.
