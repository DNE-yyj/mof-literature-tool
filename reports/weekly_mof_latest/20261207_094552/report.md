# Literature Update

- Generated: `2026-12-07T09:45:52`
- Profile: `mof_latest_custom`
- Since: `2025-12-07`
- Papers retained: `4`

## Overview

Collected 4 deduplicated papers for profile `mof_latest_custom`. `ML` appears in 3 papers and `DFT` in 2. `Adsorption/separation` themes appear more often (4) than `catalysis` themes (1). `Interatomic-potential` or MLIP-style work appears in 2 papers and is a notable transfer path from COF-side methods to MOFs.

## Innovation Patterns

- Data-driven screening is increasingly paired with physically grounded descriptors rather than pure geometry-only filters.
- Machine-learning models are commonly used as surrogates for expensive adsorption, electronic-structure, or catalytic calculations.
- DFT remains the main source of labels, descriptors, or mechanistic interpretation even in ML-heavy studies.

## Common Gaps

- Many screening papers still rely on idealized, defect-free structures and do not fully capture flexibility, humidity, or multicomponent conditions.
- ML papers often leave transferability and uncertainty outside the training distribution only partially resolved.
- Catalysis papers frequently identify thermodynamic trends without equally strong kinetic or explicit-environment treatment.

## Next Opportunities

- Connect adsorption descriptors to humid, multicomponent, and process-level targets instead of reporting only uptake/selectivity.
- For catalysis, combine DFT, microkinetics, and uncertainty-aware ML rather than stopping at static intermediate energetics.
- For transferable COF-side methods, port them to MOFs by adding node-aware descriptors, charge treatment, and local cluster corrections around metal sites.

## Paper Briefs

### 1. Intranodal Proton Hopping in Nearly Defect-Free UiO-66: Evidence from Operando Nuclear Magnetic Resonance and Machine Learning-Accelerated Enhanced Sampling

- Date: `2026-12-02`
- Journal: Journal of the American Chemical Society
- Link: https://doi.org/10.1021/jacs.6c13778
- Tags: adsorption, dft, h2, interatomic_potential, md, ml, mof, priority_journal
- Authors: Jian Zhi Hu, Yinan Xu, Jireh S. García Sánchez, Julian Schmid, Yinjie Ji
- Why it matters: Proton mobility in metal-organic frameworks (MOFs) is frequently attributed to defects or guest molecules, leaving the intrinsic behavior of pristine frameworks unresolved.
- Innovation: Proton mobility in metal-organic frameworks (MOFs) is frequently attributed to defects or guest molecules, leaving the intrinsic behavior of pristine frameworks unresolved.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 2. Strategies for stable metal–organic framework–based Type III porous liquids: a comprehensive review

- Date: `2026-12-03`
- Journal: Science and Technology of Advanced Materials
- Link: https://doi.org/10.1080/14686996.2026.2767983
- Tags: adsorption, catalysis, co2, h2, high_throughput, mof, porous_material, priority_journal, review, separation
- Authors: Shengjie Song, Juan Tao, Liangjun Li, Douglas Sie Nguong Law, Chen Qu
- Why it matters: Future research should focus on high-throughput screening, the development of low-viscosity solvents, standardized evaluation methods, and the fabrication of stimuli-responsive porous liquids.
- Innovation: Future research should focus on high-throughput screening, the development of low-viscosity solvents, standardized evaluation methods, and the fabrication of stimuli-responsive porous liquids.
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility. Catalytic conclusions are likely thermodynamics-heavy unless kinetics or explicit environment are included.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 3. Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms

- Date: `2026-12-03`
- Journal: arXiv
- Link: https://arxiv.org/abs/2612.05566
- Tags: adsorption, dft, foundation_model, h2, interatomic_potential, ml, mof, separation, transfer_learning
- Authors: Nancy Semwal, Utkarsh Bhardwaj, Manoj Kumar Warrier
- Why it matters: Metal-organic frameworks (MOFs) offer chemically tuneable pores for gas adsorption, and Mg-MOF-74 stands out for one of the highest room-temperature CO$_2$ uptakes in the literature.
- Innovation: Metal-organic frameworks (MOFs) offer chemically tuneable pores for gas adsorption, and Mg-MOF-74 stands out for one of the highest room-temperature CO$_2$ uptakes in the literature.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 4. Adsorption-based Hydrogen Storage with Metal-Organic Frameworks using Deep Learning and Monte Carlo Simulation

- Date: `2026-12-03`
- Journal: Curtin University Research Data Collection
- Link: https://doi.org/10.25917/curtin.35200717.v1
- Tags: adsorption, crystal, gcmc, gnn, h2, high_throughput, ml, mof, porous_material
- Authors: Yuting Bai
- Why it matters: Here, a hybrid deep-learning framework was introduced that leverages multi-level structural descriptors—including geometric descriptors, atomic-level structural information, and crystallographic features—to predict hydrogen uptake in MOFs.
- Innovation: Here, a hybrid deep-learning framework was introduced that leverages multi-level structural descriptors—including geometric descriptors, atomic-level structural information, and crystallographic features—to predict hydrogen uptake in MOFs.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.
