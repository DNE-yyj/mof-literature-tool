# Literature Update

- Generated: `2026-12-14T15:35:18`
- Profile: `mof_ml_method_prior_art`
- Since: `2016-12-16`
- Papers retained: `15`

## Overview

Collected 15 deduplicated papers for profile `mof_ml_method_prior_art`. `ML` appears in 6 papers and `DFT` in 4. `Adsorption/separation` themes appear more often (8) than `catalysis` themes (5). `Interatomic-potential` or MLIP-style work appears in 4 papers and is a notable transfer path from COF-side methods to MOFs.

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

### 1. Thermal transport in covalent organic frameworks and metal–organic frameworks

- Date: `2027-01-01`
- Journal: Chemical Science
- Link: https://doi.org/10.1039/d6sc06748d
- Tags: cof, crystal, h2, high_throughput, mof, porous_material, priority_journal, review
- Authors: Austin M. Evans
- Why it matters: This Perspective is informed by recent high-throughput screening studies, which provide guidance on achieving ultra-high or ultra-low thermal conductivity and dynamically switching between these states in both MOFs and COFs.
- Innovation: This Perspective is informed by recent high-throughput screening studies, which provide guidance on achieving ultra-high or ultra-low thermal conductivity and dynamically switching between these states in both MOFs and COFs.
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Validate the method on a broader material set and compare against experimental observables.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 2. Concerted, Facile CO2 Hydrogenation in Ni-MOF-74 Revealed by Machine Learning Interatomic Potential-Based Enhanced Sampling Simulations

- Date: `2026-12-10`
- Journal: The Journal of Physical Chemistry Letters
- Link: https://doi.org/10.1021/acs.jpclett.6c03194
- Tags: catalysis, co2, dft, h2, interatomic_potential, md, ml, mof, separation
- Authors: Dhananjay, Nishtha Sharma, Tarak Karmakar
- Why it matters: Metal-organic frameworks (MOFs) with open metal sites are promising heterogeneous catalysts, but the atomistic and dynamic details that govern their reactivity are difficult to access experimentally due to spatiotemporal resolution limits.
- Innovation: Metal-organic frameworks (MOFs) with open metal sites are promising heterogeneous catalysts, but the atomistic and dynamic details that govern their reactivity are difficult to access experimentally due to spatiotemporal resolution limits.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Add kinetics, explicit environment effects, and active-site reconstruction checks.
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

### 4. Design strategies and practical challenges of metal organic framework derived carbon electrocatalysts for rechargeable zinc air batteries

- Date: `2026-12-09`
- Journal: Discover Electrochemistry
- Link: https://doi.org/10.1007/s44373-026-00191-6
- Tags: adsorption, battery, catalysis, force_field, high_throughput, mof, porous_material, review
- Authors: Mustapha Balarabe Idris, Habu Abba, Mohammed Zaharaddeen Musa, Bhekie B. Mamba, Xolile Godfrey Fuku
- Why it matters: Rechargeable zinc-air batteries (ZABs) have emerged as promising next-generation energy-storage systems owing to their high theoretical energy density, low cost, environmental benignity, and intrinsic safety.
- Innovation: Rechargeable zinc-air batteries (ZABs) have emerged as promising next-generation energy-storage systems owing to their high theoretical energy density, low cost, environmental benignity, and intrinsic safety.
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility. Catalytic conclusions are likely thermodynamics-heavy unless kinetics or explicit environment are included.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 5. Framework Charges Inform Deep Learning of Metal-Organic Framework Hydrophobicity through the Pore Electrostatic Potential

- Date: `2026-12-04`
- Journal: arXiv
- Link: https://arxiv.org/abs/2612.07458
- Tags: crystal, gnn, h2, high_throughput, ml, mof, multimodal, physics_informed, separation, water
- Authors: Sunghyun Yoon, Juhwan Noh, Yongchul G. Chung
- Why it matters: We report the Charge-aware Multi-modal neural Network (CMoNet), which receives the partial atomic charges as atom features of a crystal graph and as the electrostatic potential and field on a grid in the pores, and classifies a MOF from its predicted $\log_{10} K_\mathrm{H}$.
- Innovation: We report the Charge-aware Multi-modal neural Network (CMoNet), which receives the partial atomic charges as atom features of a crystal graph and as the electrostatic potential and field on a grid in the pores, and classifies a MOF from its predicted $\log_{10} K_\mathrm{H}$.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 6. An interpretable CatBoost–Grey Wolf Optimizer framework for cross-study modeling of COF/MOF photocatalytic pesticide degradation

- Date: `2026-11-16`
- Journal: Next Materials
- Link: https://doi.org/10.1016/j.nxmate.2026.104070
- Tags: catalysis, cof, h2, mof, photocatalysis, review, symbolic_regression
- Authors: Mostafa Khajeh, Mansour Ghaffari‐Moghaddam
- Why it matters: Herein, a harmonized dataset is collected and curated for 644 records published across eight peer-reviewed studies for a selection of 29 experimental condition-catalyst material combinations (18 parent framework designs, nine pesticides and one binary pesticide mixture) and supplemented with structure-derived molecular descriptors for the pesticides.
- Innovation: Herein, a harmonized dataset is collected and curated for 644 records published across eight peer-reviewed studies for a selection of 29 experimental condition-catalyst material combinations (18 parent framework designs, nine pesticides and one binary pesticide mixture) and supplemented with structure-derived molecular descriptors for the pesticides.
- Likely limitations: Catalytic conclusions are likely thermodynamics-heavy unless kinetics or explicit environment are included.
- Next step: Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 7. Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms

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

### 8. The representation defines the evidence: a descriptor grammar for chemically auditable MOF adsorption machine learning

- Date: `2027-01-01`
- Journal: Journal of Materials Chemistry A
- Link: https://doi.org/10.1039/d6ta06884g
- Tags: adsorption, high_throughput, ml, mof
- Authors: Hosein Alimardani, Shayan Abaei, Fatemeh Masoudi, Mehrdad Asgari
- Why it matters: A descriptor grammar for MOF adsorption machine learning reveals how structural representation influences prediction accuracy, ranking stability and candidate selection, enabling more chemically auditable screening.
- Innovation: A descriptor grammar for MOF adsorption machine learning reveals how structural representation influences prediction accuracy, ranking stability and candidate selection, enabling more chemically auditable screening.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 9. A Machine-Learned Interatomic Potential Free-Energy Surface for the First Step of MIL-101(Cr) Secondary Building Unit Formation

- Date: `2027-01-01`
- Journal: Materials Advances
- Link: https://doi.org/10.1039/d6ma01471b
- Tags: dft, interatomic_potential, md, mof
- Authors: Orlando A. Mendible-Barreto, Yamil Javier Colon
- Why it matters: Metal-organic framework (MOF) self-assembly mechanisms remain poorly characterized because ab initio molecular dynamics (AIMD) are accurate but too computationally expensive to converge the free-energy surfaces (FES) that govern secondary building...
- Innovation: Metal-organic framework (MOF) self-assembly mechanisms remain poorly characterized because ab initio molecular dynamics (AIMD) are accurate but too computationally expensive to converge the free-energy surfaces (FES) that govern secondary building...
- Likely limitations: Abstract-level evidence is promising, but validation breadth is unclear without reading the full paper.
- Next step: Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 10. Computational Investigation of Nanoporous Materials for Environmental Sustainability Applications

- Date: `2026-12-09`
- Journal: UNSWorks (University of New South Wales, Sydney, Australia)
- Link: http://hdl.handle.net/1959.4/109410
- Tags: adsorption, crystal, dft, force_field, h2, high_throughput, interatomic_potential, md, mof, porous_material, separation, water
- Authors: Jierui Zhang
- Why it matters: Metal-organic frameworks (MOFs) are highly porous crystalline materials that have been used in many sustainability applications.
- Innovation: Metal-organic frameworks (MOFs) are highly porous crystalline materials that have been used in many sustainability applications.
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 11. Adsorption-based Hydrogen Storage with Metal-Organic Frameworks using Deep Learning and Monte Carlo Simulation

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

### 12. Reliable methane storage screening and inverse design of metal organic frameworks under distribution shift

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

### 13. Gaussian Process Transfer Active Learning for Data-Efficient Gas Mixtures Adsorption Predictions in Metal Organic Frameworks (MOFs)

- Date: `2027-01-01`
- Journal: Digital Discovery
- Link: https://doi.org/10.1039/d6dd00631k
- Tags: active_learning, adsorption, high_throughput, mof
- Authors: Ashiat Bakare, Etinosa Osaro, Krishnendu Mukherjee, Zhongyu Cheng, Alexander William Dowling
- Why it matters: Metal-organic frameworks (MOFs) are strong candidates for adsorption-based processes that are important for achieving global sustainable energy demands.
- Innovation: Metal-organic frameworks (MOFs) are strong candidates for adsorption-based processes that are important for achieving global sustainable energy demands.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 14. Stability‐Aware Structural Cleaning of Metal–Organic Frameworks for Reliable Molecular Simulation and High‐Throughput Screening

- Date: `2026-12-09`
- Journal: Advanced Functional Materials
- Link: https://doi.org/10.1002/adfm.80156
- Tags: adsorption, gnn, h2, high_throughput, ml, mof, separation, water
- Authors: Guobin Zhao, Kairui Liang, Xiaoyan Li
- Why it matters: Here, we develop a stability‐aware structural post‐processing strategy integrating two complementary modules.
- Innovation: Here, we develop a stability‐aware structural post‐processing strategy integrating two complementary modules.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 15. Polyetheramine grafted zirconium metal organic frameworks for superior clay swelling inhibition

- Date: `2026-12-12`
- Journal: Discover Nano
- Link: https://doi.org/10.1186/s11671-026-05204-2
- Tags: h2, high_throughput, mof, polymer
- Authors: Mohammed Jamal Awl, Elaf Fadhil Salih, Gonay Nadhim Rashid, Pshtiwan T. Jaf, Ahmed Rafiq AlBajalan
- Why it matters: Wellbore instability in water-sensitive shale formations remains a critical operational challenge, demanding high-performance inhibitors that avoid the environmental and logistical penalties of bulk commodity salts.
- Innovation: Wellbore instability in water-sensitive shale formations remains a critical operational challenge, demanding high-performance inhibitors that avoid the environmental and logistical penalties of bulk commodity salts.
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Validate the method on a broader material set and compare against experimental observables.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.
