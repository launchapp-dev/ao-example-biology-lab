# Research Brief

## Research Question

Investigating the role of gut microbiome composition in modulating immune response to
checkpoint inhibitor therapy in colorectal cancer models.

## Background

Immune checkpoint inhibitors (ICIs), particularly anti-PD-1 and anti-PD-L1 antibodies,
have transformed oncology but show highly variable response rates in colorectal cancer
(CRC). Response rates for mismatch-repair proficient (pMMR) CRC remain below 10%,
despite high rates in MSI-H tumors. Emerging evidence implicates the gut microbiome
as a modulator of ICI efficacy, with studies showing that specific bacterial taxa
correlate with response in melanoma and NSCLC. Whether similar microbiome-immune axes
operate in CRC — and whether they can be therapeutically exploited — is unclear.

## Primary Research Aim

Determine whether gut microbiome composition predicts and mechanistically modulates
CD8+ T cell tumor infiltration and anti-tumor efficacy in response to PD-1 blockade
in syngeneic colorectal cancer models.

## Specific Research Questions

1. Do specific bacterial taxa (e.g., *Akkermansia muciniphila*, *Bifidobacterium* spp.,
   *Faecalibacterium prausnitzii*) correlate with CD8+ TIL density and tumor regression
   in anti-PD-1-treated CRC?
2. Does antibiotic depletion of the gut microbiome blunt anti-PD-1 efficacy, and can
   it be rescued by fecal microbiota transplantation (FMT) from responder mice?
3. What is the mechanistic pathway linking microbiome composition to T cell infiltration —
   short-chain fatty acid (SCFA) production, systemic cytokine modulation, or
   direct cross-presentation effects?

## Model Systems

Preferred model systems (in priority order):
1. **Syngeneic mouse model**: MC38 cells in C57BL/6 mice (microsatellite stable CRC)
2. **Germ-free mice** with defined microbiota reconstitution (available in our facility)
3. **In vitro validation**: coculture of bacteria-conditioned media with tumor-infiltrating
   lymphocytes isolated from tumor specimens

## Scope and Constraints

### In Scope
- In vivo mouse experiments (IACUC approval pending — application submitted 2026-01-15)
- Flow cytometry-based immune profiling
- 16S rRNA amplicon sequencing for microbiome profiling
- Short-chain fatty acid measurement (GC-MS via core facility)
- In vitro mechanistic validation

### Out of Scope
- Human clinical samples (IRB not yet obtained; plan for Phase 2)
- Metagenomic sequencing (budget constraint; 16S is sufficient for Phase 1)
- Metabolomics beyond SCFA panel

### Budget
- Total: $180,000 (includes animal facility costs, sequencing, reagents)
- Sequencing budget: ~$30,000 (allows 100-120 samples at 16S depth)

### Timeline
- Target start date: 2026-04-01
- Target completion: 2026-12-31 (9 months)
- Key milestones:
  - M3: Pilot experiment with 5 mice/group complete
  - M6: Main experiment complete, sequencing returned
  - M9: Analysis complete, manuscript submitted

## Prior Work

See `input/prior-results/pilot-data.md` for our preliminary mouse experiment data.

## Target Journal

Cell Reports Medicine (see `config/journal-style.yaml`)

## Team

- PI: Senior immunologist with ICI expertise
- Postdoc: Microbiome specialist, experienced with germ-free mouse models
- Graduate student: Flow cytometry and in vitro assays
- Bioinformatics: Outsourced to institutional core (16S analysis pipeline)

## Notes for AI

- Prioritize the *Akkermansia* angle — we have preliminary data showing correlation
  in our pilot. See pilot-data.md.
- Focus the primary hypothesis on the mechanistic pathway most tractable with our
  available equipment (SCFA measurement + flow cytometry).
- Be conservative with sample sizes — we have a tight budget. Use the minimum N
  that achieves 0.80 power with the effect sizes from our pilot data.
- We do NOT have human samples yet — do not include clinical validation in Phase 1.
