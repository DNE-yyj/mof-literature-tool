# Literature Update

- Generated: `2026-11-16T07:57:29`
- Profile: `mof_ml_method_prior_art`
- Since: `2016-11-18`
- Papers retained: `16`

## Overview

Collected 16 deduplicated papers for profile `mof_ml_method_prior_art`. `ML` appears in 8 papers and `DFT` in 3. `Adsorption/separation` themes appear more often (8) than `catalysis` themes (4). `Interatomic-potential` or MLIP-style work appears in 2 papers and is a notable transfer path from COF-side methods to MOFs.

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

### 1. Toward Computationally Guided ATRP for Energy Materials: An Evidence-Graded Parameter–Structure–Function Framework

- Date: `2026-11-01`
- Journal: Progress in Polymer Science
- Link: https://doi.org/10.1016/j.progpolymsci.2026.102206
- Tags: active_learning, catalyst_descriptor, dft, h2, md, ml, mof, polymer, review, uncertainty
- Authors: Hailing Ma, Minghai Shen, Rushik Radadiya, Yao Tong, Yew Mun Hung
- Why it matters: Cu-ATRP model, in which DFT descriptors were evaluated against experimentally derived activation free energies and reactivities using a nine-ligand training set and a nine-ligand held-out set (mean unsigned error, 1.1 kcal mol−1 across all 18 ligands; 17/18 predictions within ±2 kcal mol−1).
- Innovation: Cu-ATRP model, in which DFT descriptors were evaluated against experimentally derived activation free energies and reactivities using a nine-ligand training set and a nine-ligand held-out set (mean unsigned error, 1.1 kcal mol−1 across all 18 ligands; 17/18 predictions within ±2 kcal mol−1).
- Likely limitations: Descriptor transfer depends on whether the proposed active-site model remains physically faithful in MOF node or defect environments. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 2. Defect engineering in metal-organic frameworks for enhanced hydrogen storage: Unlocking hidden active sites – A review

- Date: `2026-11-04`
- Journal: Next Energy
- Link: https://doi.org/10.1016/j.nxener.2026.101159
- Tags: adsorption, h2, ml, mof, porous_material, review
- Authors: Charles Olawale Ogunnigbo, Olukorede Tijani Adenuga, Omolayo Michael Ikumapayi, Timothy Adeniyi Adekanye
- Why it matters: While hydrogen is a promising clean energy carrier to achieve carbon neutrality, its widespread adoption has been hindered by the absence of efficient, safe, and scalable hydrogen storage solutions.
- Innovation: While hydrogen is a promising clean energy carrier to achieve carbon neutrality, its widespread adoption has been hindered by the absence of efficient, safe, and scalable hydrogen storage solutions.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 3. Predictive Synthesis of MOFs and COFs

- Date: `2026-10-08`
- Journal: arXiv (Cornell University)
- Link: https://arxiv.org/abs/2610.12739
- Tags: cof, crystal, h2, ml, mof, review, uncertainty
- Authors: Bin Feng, Reid A. Coyle, Shyam Chand Pal, Peter Walther, Saeun Park
- Why it matters: Predictive synthesis concerns the prospective modeling of how a targeted structure can be realized.
- Innovation: Predictive synthesis concerns the prospective modeling of how a targeted structure can be realized.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 4. Discovering Physically Interpretable Mathematical Expression for Predicting CO2 Adsorption in Metal-Organic Frameworks via Machine Learning-Symbolic Regression

- Date: `2026-08-15`
- Journal: arXiv (Cornell University)
- Link: https://arxiv.org/abs/2608.14990
- Tags: adsorption, catalyst_descriptor, co2, h2, md, ml, mof, symbolic_regression, transfer_learning
- Authors: Yimin Shao, Shengluo Ma, Shenghong Ju, Yijun Shi, Wei Li
- Why it matters: This work presents a machine learning-symbolic regression (ML-SR) strategy to develop a physically interpretable formula for predicting low pressure CO2 adsorption capacity in hypothetical metal-organic frameworks (hMOFs).
- Innovation: This work presents a machine learning-symbolic regression (ML-SR) strategy to develop a physically interpretable formula for predicting low pressure CO2 adsorption capacity in hypothetical metal-organic frameworks (hMOFs).
- Likely limitations: Descriptor transfer depends on whether the proposed active-site model remains physically faithful in MOF node or defect environments. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 5. ZeoBench: A Benchmark for Self-Supervised Learning on 3D Zeolite Representations

- Date: `2026-11-06`
- Journal: arXiv (Cornell University)
- Link: https://arxiv.org/abs/2611.09880
- Tags: adsorption, catalysis, crystal, high_throughput, ml, mof, self_supervised, separation, transfer_learning, zeolite
- Authors: Aaron Sun, Yachan Liu, Ping Yang, Peng Bai, Subhransu Maji
- Why it matters: We present ZeoBench, a benchmark for self-supervised learning on dense 3D representations of all-silica zeolites, and evaluate the resulting features on six existing downstream adsorption-property prediction tasks, across a range of training set sizes.
- Innovation: We present ZeoBench, a benchmark for self-supervised learning on dense 3D representations of all-silica zeolites, and evaluate the resulting features on six existing downstream adsorption-property prediction tasks, across a range of training set sizes.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 6. Achieving Accurate Prediction of Water Adsorption in Mildly Hydrophobic MOFs

- Date: `2026-11-04`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15011663/v1
- Tags: adsorption, dft, h2, interatomic_potential, md, mof, porous_material, water
- Authors: Sabrina Grigoletto, Ruben Goeminne, Mohammad Wahiduzzaman, Louis Vanduyfhuys, Véronique Van Speybroeck
- Why it matters: Here, we develop a machine-learning interatomic potential (MLIP), trained on reliable density functional theory reference data, for the prototypical mildly hydrophobic channel MOF MIP-211(Al).
- Innovation: Here, we develop a machine-learning interatomic potential (MLIP), trained on reliable density functional theory reference data, for the prototypical mildly hydrophobic channel MOF MIP-211(Al).
- Likely limitations: Abstract-level evidence is promising, but validation breadth is unclear without reading the full paper.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 7. RepMOBO: Representation-Guided Multi-Objective Bayesian Optimization for Pareto-Optimal MOF Discovery

- Date: `2026-11-03`
- Journal: Research Square
- Link: https://doi.org/10.21203/rs.3.rs-11033745/v1
- Tags: active_learning, adsorption, crystal, h2, high_throughput, mof
- Authors: Suihua He, Zhongyuan Ming, Xing Liu, Yihe Zhang, Hao Ren
- Why it matters: Here we propose RepMOBO, a representation-guided multi-objective Bayesian optimization framework, using multi-vapour MOF adsorption to examine how handcrafted physicochemical descriptors and pretrained structural embeddings shape low-budget Pareto discovery.
- Innovation: Here we propose RepMOBO, a representation-guided multi-objective Bayesian optimization framework, using multi-vapour MOF adsorption to examine how handcrafted physicochemical descriptors and pretrained structural embeddings shape low-budget Pareto discovery.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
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

### 9. Identifying Hidden Trends in Complex Data to Design Best Metal-Organic-Framework Catalysts for Oxygen Evolution Reaction

- Date: `2026-09-01`
- Journal: Research Square
- Link: https://doi.org/10.21203/rs.3.rs-10782265/v1
- Tags: catalysis, catalyst_descriptor, dft, h2, ml, mof
- Authors: Liangliang Xu, Jian Zhou, Canhui Zhang, Jiaqian Wang, Jinpei Huang
- Why it matters: Here we introduce hidden trend mining, integrating descriptor learning, gradient boosting regression, and subgroup discovery to identify local structure activity relationships.
- Innovation: Here we introduce hidden trend mining, integrating descriptor learning, gradient boosting regression, and subgroup discovery to identify local structure activity relationships.
- Likely limitations: Descriptor transfer depends on whether the proposed active-site model remains physically faithful in MOF node or defect environments. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 10. Predictive Life Cycle Assessment of Metal-Organic Frameworks

- Date: `2026-11-11`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15011987/v1
- Tags: catalysis, crystal, h2, high_throughput, mof, separation, water
- Authors: Julian Nöhl, Johannes Schilling, Georges Mouchaham, Shaohan Chen, Farid Nouar
- Why it matters: This work presents a predictive life cycle assessment framework for estimating the environmental impacts of MOF synthesis and disposal directly from structural information: the Life Cycle Environmental Assessment Predictor for MOFs (LEAP-MOF).
- Innovation: This work presents a predictive life cycle assessment framework for estimating the environmental impacts of MOF synthesis and disposal directly from structural information: the Life Cycle Environmental Assessment Predictor for MOFs (LEAP-MOF).
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility. Catalytic conclusions are likely thermodynamics-heavy unless kinetics or explicit environment are included.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 11. ChemSPAR: An auditable, chemistry-constrained framework for sparsifying periodic graphs of metal–organic frameworks

- Date: `2026-11-07`
- Journal: Computational Materials Science
- Link: https://doi.org/10.1016/j.commatsci.2026.115225
- Tags: crystal, gnn, h2, ml, mof
- Authors: Mehrdad Jalali, Binh Vu, Swati Chandna, Mohammad H. Nadimi-Shahraki
- Why it matters: Graph neural networks (GNNs) for metal–organic frameworks (MOFs) usually connect every atom pair within a cutoff, so most edges are not chemical bonds.
- Innovation: Graph neural networks (GNNs) for metal–organic frameworks (MOFs) usually connect every atom pair within a cutoff, so most edges are not chemical bonds.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 12. Molecular dynamics simulation of gas diffusion in metal-organic frameworks based on a classical force field and machine-learned interatomic potential

- Date: `2026-11-07`
- Journal: Microporous and Mesoporous Materials
- Link: https://doi.org/10.1016/j.micromeso.2026.114447
- Tags: force_field, interatomic_potential, md, mof
- Authors: Shayan Jalalmanesh, S. Mehdi Vaez Allaei, Muhammad Sahimi
- Why it matters: Molecular dynamics simulation of gas diffusion in metal-organic frameworks based on a classical force field and machine-learned interatomic potential
- Innovation: Molecular dynamics simulation of gas diffusion in metal-organic frameworks based on a classical force field and machine-learned interatomic potential
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 13. Physicochemical Prioritization of Hypothetical Metal–Organic Frameworks for Experimental Synthesis

- Date: `2026-11-05`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15011707/v1
- Tags: h2, high_throughput, mof
- Authors: Yue Che, Damin Zhang, Wei Hu, Ao Sun, Zijin Jia
- Why it matters: Here, we develop a physicochemically informed strategy to prioritize MOFs for synthesis by integrating molecular synthetic accessibility, framework geometry, electronic structure, solvent removal stability, and thermodynamic stability through positive–unlabeled learning.
- Innovation: Here, we develop a physicochemically informed strategy to prioritize MOFs for synthesis by integrating molecular synthetic accessibility, framework geometry, electronic structure, solvent removal stability, and thermodynamic stability through positive–unlabeled learning.
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Validate the method on a broader material set and compare against experimental observables.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 14. An auditable multi-agent forum for scientific workflows with a computational MOF case study

- Date: `2026-11-03`
- Journal: Materials Today Communications
- Link: https://doi.org/10.1016/j.mtcomm.2026.116528
- Tags: active_learning, adsorption, foundation_model, high_throughput, mof
- Authors: Wentao Yang, Yifei Chen, Yihua Lu, Jiagen Li, Xi Zhu
- Why it matters: We present Core-Forum, a persistent multi-agent forum architecture designed to organize these records in a common research thread.
- Innovation: We present Core-Forum, a persistent multi-agent forum architecture designed to organize these records in a common research thread.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.

### 15. Topology-Based Generation of Hypothetical Metal−Organic Frameworks through Single-Metal Nodes and Symmetry-Aware Linker Rotation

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

### 16. Property-Defining Feature Extraction in Porous Crystalline Materials Using Attention-Guided Cooperative Game Theory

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
