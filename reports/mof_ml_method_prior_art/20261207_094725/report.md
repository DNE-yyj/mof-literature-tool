# Literature Update

- Generated: `2026-12-07T09:47:25`
- Profile: `mof_ml_method_prior_art`
- Since: `2016-12-09`
- Papers retained: `16`

## Overview

Collected 16 deduplicated papers for profile `mof_ml_method_prior_art`. `ML` appears in 8 papers and `DFT` in 6. `Adsorption/separation` themes appear more often (11) than `catalysis` themes (3). `Interatomic-potential` or MLIP-style work appears in 4 papers and is a notable transfer path from COF-side methods to MOFs.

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

### 1. EGMOF: efficient generation of metal-organic frameworks using a hybrid diffusion-transformer architecture

- Date: `2026-11-28`
- Journal: Nature Communications
- Link: https://doi.org/10.1038/s41467-026-79640-0
- Tags: adsorption, generative_model, h2, md, ml, mof, priority_journal
- Authors: Seunghee Han, Yeonghun Kang, Taeun Bae, Junho Kim, Younghun Kim
- Why it matters: Here, we introduce EGMOF, a hybrid diffusion-transformer framework based on a modular, descriptor-mediated workflow.
- Innovation: Here, we introduce EGMOF, a hybrid diffusion-transformer framework based on a modular, descriptor-mediated workflow.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 2. Intranodal Proton Hopping in Nearly Defect-Free UiO-66: Evidence from Operando Nuclear Magnetic Resonance and Machine Learning-Accelerated Enhanced Sampling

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

### 3. LitMOF: An LLM Multi-Agent for Literature-Validated Metal-Organic Frameworks Database Correction and Expansion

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

### 4. Accelerating the discovery of nanoporous gas separation materials via Coulomb-enhanced classical density functional theory

- Date: `2026-12-02`
- Journal: Chemical Science
- Link: https://doi.org/10.1039/d6sc04283j
- Tags: adsorption, co2, dft, force_field, gcmc, h2, high_throughput, md, mof, porous_material, priority_journal, separation
- Authors: Yong Qiu, Yu Liu, Weiqiang Tang, Zhen Zhou, Yun Tian
- Why it matters: The design of advanced nanoporous materials for gas separations, such as carbon capture and alkyne purification, is increasingly driven by high-throughput screening.
- Innovation: The design of advanced nanoporous materials for gas separations, such as carbon capture and alkyne purification, is increasingly driven by high-throughput screening.
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 5. Photophysical and quenching principles governing advanced materials for fluorescence-based biosensing: mechanisms and analytical performance

- Date: `2026-11-30`
- Journal: Materials Horizons
- Link: https://doi.org/10.1039/d6mh01172a
- Tags: cof, crystal, h2, high_throughput, md, mof, oxide, perovskite, priority_journal, review, separation, two_d_material
- Authors: Georgian Alin Toader, Elena Alina Chiticaru, Mihaela-Raluca Dobrișan, Vadim V. Silberschmidt, Jana Ghițman
- Why it matters: In this review, we present a photophysics-centered framework for understanding and designing fluorescence-based biosensing processes, systematically correlating excited-state dynamics with analytical sensing performance.
- Innovation: In this review, we present a photophysics-centered framework for understanding and designing fluorescence-based biosensing processes, systematically correlating excited-state dynamics with analytical sensing performance.
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 6. Strategies for stable metal–organic framework–based Type III porous liquids: a comprehensive review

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

### 7. Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials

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

### 8. Generative Discovery of 3D Lieb‐Lattice Fluorides and Highly Birefringent Crystals

- Date: `2026-12-04`
- Journal: Advanced Materials
- Link: https://doi.org/10.1002/adma.75951
- Tags: active_learning, crystal, dft, generative_model, h2, high_throughput, md, priority_journal, transfer_learning
- Authors: Alexandr Izyurov, Viacheslav A. Korotnev, Liudmila A. Bereznikova, Frederic Arnold, Konstantin Kravtsov
- Why it matters: Here, we present a modular, closed-loop diffusion-based framework that bridges this gap by combining broad unconditional structural exploration with property-conditioned fine-tuning.
- Innovation: Here, we present a modular, closed-loop diffusion-based framework that bridges this gap by combining broad unconditional structural exploration with property-conditioned fine-tuning.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 9. Machine-learning interatomic potential-based enhanced sampling simulations reveal dynamic conformations and small molecule activation on a Au 9 nanocluster confined in a UiO-66-NH 2 MOF

- Date: `2026-12-02`
- Journal: Physical Chemistry Chemical Physics
- Link: https://doi.org/10.1039/d6cp02396g
- Tags: adsorption, catalysis, crystal, dft, h2, interatomic_potential, md, ml, mof, uncertainty
- Authors: Dhananjay Gupta, Tarak Karmakar
- Why it matters: Here, we present a molecular-level investigation of a single gold nanocluster, Au9, encapsulated within the chemically distinct octahedral and tetrahedral pores of the Zr-based MOF, UiO-66-NH2, using machine learning interatomic potential (MLIP)-driven enhanced sampling simulations.
- Innovation: Here, we present a molecular-level investigation of a single gold nanocluster, Au9, encapsulated within the chemically distinct octahedral and tetrahedral pores of the Zr-based MOF, UiO-66-NH2, using machine learning interatomic potential (MLIP)-driven enhanced sampling simulations.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 10. Predictive Synthesis of MOFs and COFs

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

### 11. Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms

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

### 12. Machine learning potential simulations reveal coupled thermodynamic and kinetic control of C 2 H 6 /C 2 H 4 retention in a prototypical ultramicroporous MOF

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

### 13. Adsorption-based Hydrogen Storage with Metal-Organic Frameworks using Deep Learning and Monte Carlo Simulation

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

### 14. erlen: A Unified Workbench and Constrained Language-Model Harness for Molecular Simulation and Quantum Chemistry Workflows

- Date: `2026-12-03`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15013307/v1
- Tags: co2, equivariant_ml, h2, high_throughput, md, mof, separation
- Authors: Leonard Dick
- Why it matters: erlen is a software workbench that connects molecular struc-ture procurement, simulation-box packing, classical and machine-learned molecular dynamics (MD), quantum chem-istry (QM), and high-throughput trajectory and electronicstructure analysis within a single desktop application and command-line suite.
- Innovation: erlen is a software workbench that connects molecular struc-ture procurement, simulation-box packing, classical and machine-learned molecular dynamics (MD), quantum chem-istry (QM), and high-throughput trajectory and electronicstructure analysis within a single desktop application and command-line suite.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 15. Reliable methane storage screening and inverse design of metal organic frameworks under distribution shift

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

### 16. Chemical Substructure Representations for Hierarchical Learning in Metal-Organic Frameworks

- Date: `2026-11-28`
- Journal: arXiv
- Link: https://arxiv.org/abs/2611.38905
- Tags: adsorption, gnn, h2, mof, porous_material, separation, water
- Authors: Michał Sanocki, Julija Zavadlav
- Why it matters: Here, we introduce hierMOF, a framework that captures this hierarchy by decomposing MOFs into their constituent building blocks and learning transferable representations at each structural level.
- Innovation: Here, we introduce hierMOF, a framework that captures this hierarchy by decomposing MOFs into their constituent building blocks and learning transferable representations at each structural level.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.
