# Literature Update

- Generated: `2026-11-30T09:49:11`
- Profile: `mof_ml_method_prior_art`
- Since: `2016-12-02`
- Papers retained: `11`

## Overview

Collected 11 deduplicated papers for profile `mof_ml_method_prior_art`. `ML` appears in 5 papers and `DFT` in 6. `Adsorption/separation` themes appear more often (5) than `catalysis` themes (2). `Interatomic-potential` or MLIP-style work appears in 3 papers and is a notable transfer path from COF-side methods to MOFs.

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

### 1. Toward computationally guided ATRP for energy materials: an evidence-graded parameter–structure–function framework

- Date: `2026-11-13`
- Journal: Progress in Polymer Science
- Link: https://doi.org/10.1016/j.progpolymsci.2026.102206
- Tags: active_learning, catalyst_descriptor, dft, h2, md, ml, mof, polymer, review, uncertainty
- Authors: Hailing Ma, Minghai Shen, Rushik Radadiya, Yao Tong, Yew Mun Hung
- Why it matters: Cu-ATRP model, in which DFT descriptors were evaluated against experimentally derived activation free energies and reactivities using a nine-ligand training set and a nine-ligand held-out set (mean unsigned error, 1.1 kcal mol−1 across all 18 ligands; 17/18 predictions within ±2 kcal mol−1).
- Innovation: Cu-ATRP model, in which DFT descriptors were evaluated against experimentally derived activation free energies and reactivities using a nine-ligand training set and a nine-ligand held-out set (mean unsigned error, 1.1 kcal mol−1 across all 18 ligands; 17/18 predictions within ±2 kcal mol−1).
- Likely limitations: Descriptor transfer depends on whether the proposed active-site model remains physically faithful in MOF node or defect environments. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 2. LitMOF: An LLM Multi-Agent for Literature-Validated Metal-Organic Frameworks Database Correction and Expansion

- Date: `2026-11-23`
- Journal: Nature Communications
- Link: https://doi.org/10.1038/s41467-026-79242-w
- Tags: adsorption, co2, crystal, foundation_model, h2, high_throughput, ml, mof, priority_journal, separation
- Authors: Honghui Kim, Dohoon Kim, Jihan Kim
- Why it matters: These errors propagate through high-throughput screening and machine-learning workflows, limiting the reliability of data-driven materials discovery.
- Innovation: These errors propagate through high-throughput screening and machine-learning workflows, limiting the reliability of data-driven materials discovery.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 3. Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials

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

### 4. Predictive Synthesis of MOFs and COFs

- Date: `2026-10-08`
- Journal: arXiv
- Link: https://arxiv.org/abs/2610.12739
- Tags: cof, crystal, h2, ml, mof, review, uncertainty
- Authors: Bin Feng, Reid A. Coyle, Shyam Chand Pal, Peter Walther, Saeun Park
- Why it matters: Predictive synthesis concerns the prospective modeling of how a targeted structure can be realized.
- Innovation: Predictive synthesis concerns the prospective modeling of how a targeted structure can be realized.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 5. Machine learning prediction of energy density in MOF-derived supercapacitors

- Date: `2026-11-26`
- Journal: Materials Today Sustainability
- Link: https://doi.org/10.1016/j.mtsust.2026.101492
- Tags: battery, electrocatalysis, electrolyte, h2, ml, mof
- Authors: Bahaaudin Mohammadnoor Raffah, M. B. Latif, Yas Al‐Hadeethi, Taoreed Olakunle Owolabi
- Why it matters: This study develops data-driven predictive frameworks to investigate the dependence of energy density on key electrochemical descriptors of MOF-derived supercapacitors.
- Innovation: This study develops data-driven predictive frameworks to investigate the dependence of energy density on key electrochemical descriptors of MOF-derived supercapacitors.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 6. Machine learning potential simulations reveal coupled thermodynamic and kinetic control of C 2 H 6 /C 2 H 4 retention in a prototypical ultramicroporous MOF

- Date: `2026-11-25`
- Journal: Physical Chemistry Chemical Physics
- Link: https://doi.org/10.1039/d6cp03227c
- Tags: adsorption, dft, h2, interatomic_potential, md, ml, mof, porous_material, separation
- Authors: Junying Chen, Shixiang Tang, Mingsong Shi, Xin Wang, Dingguo Xu
- Why it matters: The separation of ethane from ethylene is important in the petrochemical industry but remains highly energy-intensive.
- Innovation: The separation of ethane from ethylene is important in the petrochemical industry but remains highly energy-intensive.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 7. Quantifying force-field and partial-charge uncertainty in high-throughput grand canonical Monte Carlo screening of metal–organic frameworks for CO 2 capture

- Date: `2026-11-25`
- Journal: RSC Advances
- Link: https://doi.org/10.1039/d6ra09230f
- Tags: adsorption, co2, cof, dft, force_field, gcmc, h2, high_throughput, mof, separation, uncertainty
- Authors: Mohammad Masrur Hossain
- Why it matters: Grand-canonical Monte Carlo (GCMC) screens rank metal-organic frameworks (MOFs) for CO2 capture, but their force field and partial-charge scheme are chosen by convention.
- Innovation: Grand-canonical Monte Carlo (GCMC) screens rank metal-organic frameworks (MOFs) for CO2 capture, but their force field and partial-charge scheme are chosen by convention.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 8. Reliable methane storage screening and inverse design of metal organic frameworks under distribution shift

- Date: `2026-10-31`
- Journal: Discover Artificial Intelligence
- Link: https://doi.org/10.1007/s44163-026-02574-5
- Tags: adsorption, crystal, gcmc, generative_model, h2, high_throughput, mof
- Authors: Safiul Haque Chowdhury, Rakib Ahammed Diptho, Pial Ghosh
- Why it matters: We study the methane deliverable (working) capacity across a public database of 252,353 frameworks described by 14 geometric and 148 chemical descriptors, with uptake from grand canonical Monte Carlo simulation at 5.8 and 65 bar.
- Innovation: We study the methane deliverable (working) capacity across a public database of 252,353 frameworks described by 14 geometric and 148 chemical descriptors, with uptake from grand canonical Monte Carlo simulation at 5.8 and 65 bar.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 9. Ligand Connectivity Control of Hubbard Interactions at Metal Sites in Frameworks and Oxides Revealed by Theory-Guided Agents

- Date: `2026-11-24`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15012676/v1
- Tags: dft, foundation_model, h2, high_throughput, mof, oxide
- Authors: Daqian Bian, Zhengming Zhang, Lina Zhang, Xu Huang, Yiping Lu
- Why it matters: This work supports high-throughput modelling of charge localization and transfer, rational ligand engineering and physical-chemistry discovery from existing data.
- Innovation: This work supports high-throughput modelling of charge localization and transfer, rational ligand engineering and physical-chemistry discovery from existing data.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 10. Accelerating interatomic potential development through student-driven exploration and reliability-aware distillation

- Date: `2026-11-23`
- Journal: arXiv
- Link: https://arxiv.org/abs/2611.30229
- Tags: battery, dft, electrolyte, h2, interatomic_potential, mof
- Authors: Ruiqi Dong, Haotian Huang, Yubin Hu, Guixiang Zeng
- Why it matters: Conventional two-stage distillation first establishes a teacher through teacher-driven configuration exploration, a costly first stage for complex materials, and then uses its predictions to supervise students, potentially propagating teacher-label errors.
- Innovation: Conventional two-stage distillation first establishes a teacher through teacher-driven configuration exploration, a costly first stage for complex materials, and then uses its predictions to supervise students, potentially propagating teacher-label errors.
- Likely limitations: Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 11. Characterizing adsorption thermodynamics in carbon capture materials: an efficient first-principles approach

- Date: `2026-11-18`
- Journal: arXiv
- Link: https://arxiv.org/abs/2611.24759
- Tags: adsorption, co2, dft, h2, high_throughput, interatomic_potential, md, mof, porous_material, separation
- Authors: Anna T. Bui, Grant M. Rotskoff, Thomas E. Markland
- Why it matters: Here we develop a neural classical density functional (cDFT) framework for carbon capture processes that allows direct calculation of adsorption isotherms from low to high loading limits of metal-organic frameworks (MOFs) without grand canonical simulations.
- Innovation: Here we develop a neural classical density functional (cDFT) framework for carbon capture processes that allows direct calculation of adsorption isotherms from low to high loading limits of metal-organic frameworks (MOFs) without grand canonical simulations.
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.
