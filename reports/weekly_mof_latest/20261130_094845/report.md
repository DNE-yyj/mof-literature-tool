# Literature Update

- Generated: `2026-11-30T09:48:45`
- Profile: `mof_latest_custom`
- Since: `2025-11-30`
- Papers retained: `1`

## Overview

Collected 1 deduplicated papers for profile `mof_latest_custom`. `ML` appears in 0 papers and `DFT` in 0. `Catalysis` themes appear more often (1) than `adsorption/separation` themes (0).

## Innovation Patterns

- Data-driven screening is increasingly paired with physically grounded descriptors rather than pure geometry-only filters.

## Common Gaps

- Many screening papers still rely on idealized, defect-free structures and do not fully capture flexibility, humidity, or multicomponent conditions.
- ML papers often leave transferability and uncertainty outside the training distribution only partially resolved.
- Catalysis papers frequently identify thermodynamic trends without equally strong kinetic or explicit-environment treatment.

## Next Opportunities

- Connect adsorption descriptors to humid, multicomponent, and process-level targets instead of reporting only uptake/selectivity.
- For catalysis, combine DFT, microkinetics, and uncertainty-aware ML rather than stopping at static intermediate energetics.
- For transferable COF-side methods, port them to MOFs by adding node-aware descriptors, charge treatment, and local cluster corrections around metal sites.

## Paper Briefs

### 1. Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials

- Date: `2026-11-25`
- Journal: The Chemical Record
- Link: https://doi.org/10.1002/tcr.70279
- Tags: electrocatalysis, generative_model, high_throughput, mof, review
- Authors: Qixian Huang, Guoqiang Yuan, Shu Jiang, Jie Liu, Qianli Ma
- Why it matters: This article systematically reviews the latest advancements in data infrastructure (including structural descriptors, text representations, and knowledge graphs) and inverse design methods, and summarizes typical applications of AI in the fields of gas storage and electrochemical energy storage.
- Innovation: This article systematically reviews the latest advancements in data infrastructure (including structural descriptors, text representations, and knowledge graphs) and inverse design methods, and summarizes typical applications of AI in the fields of gas storage and electrochemical energy storage.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.
