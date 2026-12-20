## [supplementary] interactive alluvial diagram for poster presented at 2026 Society for Neuroeconomics conference.
Poster title = The effects of prefrontal rTMS on learning in value-based decision making

## PROSPERO-registered review:
Repetitive transcranial magnetic stimulation (rTMS) and value-based decision-making: protocol for a systematic review and meta-analysis  
https://www.crd.york.ac.uk/PROSPERO/view/CRD420251163728

## Poster objective
To determine whether prefrontal rTMS alters value-based learning by pooling task-based measures from controlled experiments and clinical trials, including both descriptive and model-based learning measures.

## Methods summary
- Sub-analysis of a PRISMA 2020-guided, PROSPERO-registered systematic review.
- Embase, PsycINFO, PubMed, and Web of Science were searched from inception to 23 Oct 2025.
- Descriptive and model-based outcomes were converted to Hedges’ g with standard errors.
- Active vs. control change-score g was used when available; otherwise, post-intervention g was used.
- Comparable constructs were pooled separately by:
  - change-score vs. post-intervention effect size,
  - valence,
  - descriptive vs. model-based measure,
  - diagnosis.

## Interactive alluvial diagram
Alluvial diagram organizes effect sizes according to: rTMS protocol → Participants → Target → Task → Measure.
Ribbons are colored by result:
- Significant increase**
- Null
- Significant decrease**

## R v4.6.0 using:
- `readxl`
- `readr`
- `tidyverse`
- `janitor`
- `ggalluvial`
- `ggplot2`

Meta-analytic effect sizes and figures were produced using custom scripts and:
- `metafor`
- `ggplot2`

## AI use
GPT-5.5 assisted with writing and refining the code to generate the diagram.
