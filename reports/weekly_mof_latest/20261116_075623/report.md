# Literature Update

- Generated: `2026-11-16T07:56:23`
- Profile: `mof_latest_custom`
- Since: `2025-11-16`
- Papers retained: `2`

## Overview

Collected 2 deduplicated papers for profile `mof_latest_custom`. `ML` appears in 1 papers and `DFT` in 0. `Adsorption/separation` themes appear more often (1) than `catalysis` themes (1).

## Innovation Patterns

- Data-driven screening is increasingly paired with physically grounded descriptors rather than pure geometry-only filters.
- Machine-learning models are commonly used as surrogates for expensive adsorption, electronic-structure, or catalytic calculations.

## Common Gaps

- Many screening papers still rely on idealized, defect-free structures and do not fully capture flexibility, humidity, or multicomponent conditions.
- ML papers often leave transferability and uncertainty outside the training distribution only partially resolved.
- Catalysis papers frequently identify thermodynamic trends without equally strong kinetic or explicit-environment treatment.

## Next Opportunities

- Connect adsorption descriptors to humid, multicomponent, and process-level targets instead of reporting only uptake/selectivity.
- For catalysis, combine DFT, microkinetics, and uncertainty-aware ML rather than stopping at static intermediate energetics.
- For transferable COF-side methods, port them to MOFs by adding node-aware descriptors, charge treatment, and local cluster corrections around metal sites.

## Paper Briefs

### 1. Property-Defining Feature Extraction in Porous Crystalline Materials Using Attention-Guided Cooperative Game Theory

- Date: `2026-11-08`
- Journal: Journal of Chemical Information and Modeling
- Link: https://doi.org/10.1021/acs.jcim.6c02337
- Tags: adsorption, catalysis, co2, crystal, h2, high_throughput, ml, mof, separation
- Authors: Kwabena Koranteng Asiedu, Luke E. K. Achenie, Nana Yaw Asiedu
- Why it matters: To help researchers identify these features rapidly and inform next generation design, we introduce the Explainable Crystal Transformer (ExCT); an attention-guided cooperative game-theoretic workflow for extracting property-defining structural features in porous crystalline materials by combining attention-based representation learning, Shapley-style attribution, and local surrogate-fidelity screening.
- Innovation: To help researchers identify these features rapidly and inform next generation design, we introduce the Explainable Crystal Transformer (ExCT); an attention-guided cooperative game-theoretic workflow for extracting property-defining structural features in porous crystalline materials by combining attention-based representation learning, Shapley-style attribution, and local surrogate-fidelity screening.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 2. Topology-Based Generation of Hypothetical Metal−Organic Frameworks through Single-Metal Nodes and Symmetry-Aware Linker Rotation

- Date: `2026-11-14`
- Journal: Chemistry of Materials
- Link: https://doi.org/10.1021/acs.chemmater.6c02674
- Tags: co2, h2, high_throughput, mof, oxide, physics_informed, separation
- Authors: Jungwoo Lee, Young-Hun Kim, Gunho Lee, Jihan Kim
- Why it matters: Here, we present PORMAKE2, an upgraded topology-based hypothetical MOF generator designed to improve both access to small-pore structures and geometric fidelity.
- Innovation: Here, we present PORMAKE2, an upgraded topology-based hypothetical MOF generator designed to improve both access to small-pore structures and geometric fidelity.
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.
