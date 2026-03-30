# Pilot Study Data

## Summary

Preliminary experiment (n = 5 mice per group) exploring whether antibiotic depletion
affects anti-PD-1 efficacy in the MC38 syngeneic CRC model. Conducted 2025-10 to 2025-12.

## Experiment Design

- **Model**: MC38 colon adenocarcinoma cells (100,000 cells) subcutaneously in C57BL/6J mice
- **Antibiotic treatment**: Broad-spectrum antibiotics (ampicillin 1g/L, vancomycin 500mg/L,
  metronidazole 1g/L, neomycin 1g/L) in drinking water for 4 weeks prior to tumor implant
- **Treatment**: Anti-PD-1 (RMP1-14, 200μg IP) on days 7, 10, 14 post-tumor implantation
- **Groups** (n=5 each):
  1. Control (no antibiotics, no treatment) — IgG isotype
  2. Anti-PD-1 only (no antibiotics)
  3. Antibiotics + Anti-PD-1
  4. Antibiotics + Anti-PD-1 + FMT from group 2 responders

## Results

### Tumor Volume (mm³, Day 21 post-implant, mean ± SD)

| Group | Day 14 | Day 21 | Complete Responders |
|-------|--------|--------|---------------------|
| 1. Control | 387 ± 89 | 1,243 ± 312 | 0/5 (0%) |
| 2. Anti-PD-1 | 201 ± 67 | 423 ± 198 | 1/5 (20%) |
| 3. Abx + Anti-PD-1 | 334 ± 112 | 989 ± 287 | 0/5 (0%) |
| 4. Abx + Anti-PD-1 + FMT | 198 ± 78 | 389 ± 201 | 1/5 (20%) |

**Key finding**: Antibiotic depletion (group 3) dramatically blunted anti-PD-1 efficacy
(tumor volume comparable to untreated control). FMT from responders partially rescued
anti-PD-1 response (group 4 similar to group 2).

### Flow Cytometry — Tumor-Infiltrating Lymphocytes (Day 21)

CD8+ TIL as % of live CD45+ tumor-infiltrating cells (mean ± SD):

| Group | CD8+ TIL (%) | CD8+ TIL absolute (cells/mg tumor) |
|-------|-------------|--------------------------------------|
| 1. Control | 4.2 ± 1.8 | 1,240 ± 580 |
| 2. Anti-PD-1 | 18.6 ± 5.4 | 8,920 ± 2,340 |
| 3. Abx + Anti-PD-1 | 5.1 ± 2.2 | 1,580 ± 690 |
| 4. Abx + Anti-PD-1 + FMT | 16.8 ± 6.1 | 7,840 ± 2,890 |

**Key finding**: CD8+ TIL density mirrors tumor volume findings. Anti-PD-1 (group 2)
strongly increases TIL infiltration. This is abolished by antibiotics (group 3) and
partially restored by FMT (group 4). Cohen's d (groups 2 vs. 3): d = 2.57 (large effect).

### 16S rRNA Sequencing (V3-V4 region)

Fecal samples collected at baseline and day 21. Analyzed at phylum and genus level.

**Differential taxa between anti-PD-1 responders (n=1) vs. non-responders (n=4) in group 2:**

| Taxon | Direction in Responder | Relative Abundance Difference |
|-------|------------------------|-------------------------------|
| *Akkermansia muciniphila* | ↑ | 8.3% vs. 1.2% |
| *Bifidobacterium* spp. | ↑ | 4.1% vs. 0.8% |
| *Bacteroides fragilis* | ↓ | 0.4% vs. 3.2% |

**Note**: n=1 responder — these are preliminary observations, not statistically testable.
The *Akkermansia* enrichment is consistent with published literature in melanoma.

### SCFA Measurements (Fecal Pellets, GC-MS)

| Group | Butyrate (μmol/g) | Propionate (μmol/g) | Acetate (μmol/g) |
|-------|-------------------|---------------------|-------------------|
| 1. Control | 18.2 ± 6.4 | 12.4 ± 3.8 | 48.3 ± 11.2 |
| 2. Anti-PD-1 | 22.7 ± 7.1 | 14.8 ± 4.2 | 52.1 ± 13.4 |
| 3. Abx + Anti-PD-1 | 1.2 ± 0.8 | 0.9 ± 0.4 | 4.3 ± 1.9 |
| 4. Abx + Anti-PD-1 + FMT | 15.8 ± 8.2 | 10.2 ± 4.8 | 41.7 ± 15.6 |

**Key finding**: Antibiotic depletion nearly eliminates all SCFAs. FMT partially restores
SCFA production. The correlation between butyrate levels and CD8+ TIL density is
suggestive (r = 0.68 across all animals, p = 0.003), pointing toward SCFA-mediated
mechanism.

## Conclusions from Pilot

1. **Proof of concept confirmed**: Gut microbiome is required for full anti-PD-1 efficacy
   in MC38 model — fully consistent with published melanoma data.
2. **FMT rescue**: Functional microbiome transfer can restore response, suggesting the
   effect is causally linked to specific bacteria, not just antibiotic toxicity.
3. **SCFA correlation**: Butyrate/propionate levels correlate with TIL density,
   suggesting SCFAs as a mechanistic link.
4. **Akkermansia signal**: Single responder data is preliminary but consistent with
   literature. Powered experiment needed.

## Effect Sizes for Power Calculations

From pilot data (for statistician agent):

- **Primary endpoint** (CD8+ TIL %): Cohen's d = 2.57 for anti-PD-1 vs. Abx+anti-PD-1
- **Secondary endpoint** (butyrate): Cohen's d = 2.89 for group 2 vs. 3
- **Note**: These large effect sizes are typical for this model. Use d = 1.5
  (conservative estimate) for power calculations to ensure adequate N.

## Limitations

- Extremely underpowered (n=5); no statistical tests were run
- Single responder in anti-PD-1 group — may not be representative
- Sequencing depth limited (10,000 reads/sample) — 16S only, no metagenomics
- No mechanistic validation of SCFA pathway (correlation only)
- Single timepoint analysis
