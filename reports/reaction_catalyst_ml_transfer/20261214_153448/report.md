# Literature Update

- Generated: `2026-12-14T15:34:48`
- Profile: `reaction_catalyst_ml_transfer`
- Since: `2016-12-16`
- Papers retained: `27`

## Overview

Collected 27 deduplicated papers for profile `reaction_catalyst_ml_transfer`. This transfer profile keeps non-MOF ML papers when they carry a concrete method signal; 27 retained papers are outside direct MOF literature. 27 papers contain transferable method tags and 10 appear in priority journals or major venue families. 21 papers also carry explicit material-system tags, helping judge whether the chemistry is close enough to MOFs.

## Innovation Patterns

- Selection lens: cross-material ML papers are retained when they show a concrete transferable method signal; generic MOF-side ML is treated as lower novelty unless it adds a new angle.

- Foundation, self-supervised, and transfer-learning models are the main route for reusing labels across sparse MOF property tasks.
- Generative and inverse-design workflows are most useful for MOFs when topology, charge, linker-node compatibility, and synthesizability are built in.
- Uncertainty-aware active learning offers a practical way to decide which MOF DFT, GCMC, or MD calculations to run next.

## Common Gaps

- Many cross-material ML methods report strong in-domain metrics but do not prove transfer to porous, metal-node-containing frameworks.
- Methods already used in recent MOF work are only useful here if they add a new representation, label space, uncertainty treatment, or experimental loop.
- High-impact venue status is helpful for triage, but MOF feasibility still depends on data availability, charge treatment, topology constraints, and validation cost.

## Next Opportunities

- For each retained method, run a quick MOF prior-art check and keep only routes that are not already saturated in recent MOF papers.
- Translate promising non-MOF methods into MOF-specific benchmarks with metal-node-aware descriptors, topology constraints, and guest-loaded validation cases.
- Prioritize workflows that reduce label-generation cost or open a new observable, such as flexibility, defects, humid adsorption, diffusion barriers, or active-site reconstruction.

## Paper Briefs

### 1. Strength of Interlayer Metal–Metal Coupling as Key Active Site Configuration and Atomic Descriptor for Single-Atom Catalysts

- Date: `2026-07-09`
- Journal: Journal of the American Chemical Society
- Link: https://doi.org/10.1021/jacs.6c04989
- Tags: catalysis, catalyst_descriptor, electrocatalysis, h2, ml, priority_journal, separation, uncertainty
- Authors: Liangliang Xu, Jiankang Wang, Hanxu Yao, Jinpei Huang, Zijing Li
- Why it matters: Using machine learning and data mining, we further identify local electronic-structure descriptors that enable quantitative structure-activity relationships to guide catalyst design.
- Innovation: Using machine learning and data mining, we further identify local electronic-structure descriptors that enable quantitative structure-activity relationships to guide catalyst design.
- Likely limitations: Descriptor transfer depends on whether the proposed active-site model remains physically faithful in MOF node or defect environments. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.

### 2. Descriptors for High‐Entropy Electrocatalysis: Linking Mechanisms to Inverse Design

- Date: `2026-12-04`
- Journal: Advanced Energy Materials
- Link: https://doi.org/10.1002/aenm.71867
- Tags: adsorption, catalysis, electrocatalysis, generative_model, h2, ml, priority_journal, review, separation
- Authors: Jin Wang, Qiyang Cheng, Mengfan Wang, Yanzheng He, Yunfei Huan
- Why it matters: This Review develops a descriptor‐centered framework that connects the compositional complexity of high‐entropy electrocatalysts with their catalytic mechanisms and rational design.
- Innovation: This Review develops a descriptor‐centered framework that connects the compositional complexity of high‐entropy electrocatalysts with their catalytic mechanisms and rational design.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 3. Machine learning-accelerated inverse design of energy materials: A critical review of graph neural networks, physics-informed models, and generative AI for batteries, perovskite solar cells, and electrocatalysts

- Date: `2026-07-30`
- Journal: Next Materials
- Link: https://doi.org/10.1016/j.nxmate.2026.102969
- Tags: active_learning, battery, catalysis, crystal, dft, electrocatalysis, electrolyte, generative_model, gnn, h2, high_throughput, md, ml, perovskite, physics_informed, review, uncertainty
- Authors: Ignatius Echezona Ekengwu, Bonaventure Onyeka Ekengwu
- Why it matters: The global urgency to transition away from fossil fuels has placed extraordinary pressure on materials scientists to deliver breakthroughs in energy storage, solar energy conversion, and electrocatalysis — and to deliver them faster than the conventional trial-and-error research cycle allows.
- Innovation: The global urgency to transition away from fossil fuels has placed extraordinary pressure on materials scientists to deliver breakthroughs in energy storage, solar energy conversion, and electrocatalysis — and to deliver them faster than the conventional trial-and-error research cycle allows.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 4. AI-enabled reasoning bridges the realization gap for computationally designed electrocatalysts

- Date: `2026-12-07`
- Journal: Nature Communications
- Link: https://doi.org/10.1038/s41467-026-79906-7
- Tags: adsorption, battery, catalysis, dft, electrocatalysis, electrolyte, foundation_model, gnn, h2, high_throughput, ml, priority_journal, separation
- Authors: Xingyu Wang, Xinyue Wang, Shijia Li, Yuanjun Chen, Ziyun Wang
- Why it matters: Here we show that combining data-driven screening with rule-constrained chemical reasoning narrows this gap.
- Innovation: Here we show that combining data-driven screening with rule-constrained chemical reasoning narrows this gap.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 5. Machine Learning for Synthetic Organic Chemistry: Methods, Applications, and Best Practices

- Date: `2026-08-28`
- Journal: Angewandte Chemie Novit
- Link: https://doi.org/10.1002/anov.70032
- Tags: foundation_model, h2, ml, priority_journal, review
- Authors: Niklas Hölter, Felix Katzenburg, Florian Boser, Frank Glorius
- Why it matters: The growing integration of artificial intelligence (AI) and machine learning (ML) is transforming experimental chemistry laboratories.
- Innovation: The growing integration of artificial intelligence (AI) and machine learning (ML) is transforming experimental chemistry laboratories.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 6. Molecular dynamics simulations of MXenes: interatomic potentials, predictive reliability, and machine-learning opportunities

- Date: `2027-01-01`
- Journal: Nanoscale Advances
- Link: https://doi.org/10.1039/d6na00908e
- Tags: catalysis, dft, force_field, generative_model, h2, high_throughput, interatomic_potential, md, ml, review, separation, two_d_material, uncertainty
- Authors: Md Ashikur Rahman, Ning Zhang
- Why it matters: We further discuss integrating high-throughput DFT and MD datasets with ML for property prediction, mechanism discovery, and inverse design.
- Innovation: We further discuss integrating high-throughput DFT and MD datasets with ML for property prediction, mechanism discovery, and inverse design.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 7. Integrating Molecular Simulations and Machine Learning to Understand and Predict Pollutant Degradation by Electrochemical Advanced Oxidation Processes

- Date: `2026-12-09`
- Journal: Electrochem
- Link: https://doi.org/10.3390/electrochem7040049
- Tags: active_learning, catalysis, dft, electrocatalysis, equivariant_ml, h2, high_throughput, interatomic_potential, md, ml, review, uncertainty, water
- Authors: Thuat Thanh Trinh
- Why it matters: ML complements this mechanistic depth by predicting degradation kinetics and efficiencies, discovering electrode and electrocatalyst materials through descriptor-based screening and active learning, and accelerating simulation itself through machine learning interatomic potentials.
- Innovation: ML complements this mechanistic depth by predicting degradation kinetics and efficiencies, discovering electrode and electrocatalyst materials through descriptor-based screening and active learning, and accelerating simulation itself through machine learning interatomic potentials.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 8. Developing reaction generality through substrate-adaptive optimization: Modular access to functionalized activated olefins

- Date: `2026-12-01`
- Journal: Cell Reports Physical Science
- Link: https://doi.org/10.1016/j.xcrp.2026.103695
- Tags: active_learning, h2, ml, reaction_dataset, transfer_learning
- Authors: Shaoting Peng, Woonkee S. Jo, Daniel Pacheco Gutiérrez, Chaemin Kim, Alan R. Healy
- Why it matters: Here, we demonstrate how accessible machine learning tools can use compact reaction-development datasets as reusable prior knowledge to enable substrate-adaptive optimization.
- Innovation: Here, we demonstrate how accessible machine learning tools can use compact reaction-development datasets as reusable prior knowledge to enable substrate-adaptive optimization.
- Likely limitations: Catalyst generality inferred from sparse historical reaction data can still reflect reporting bias and needs targeted validation. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.

### 9. Physics-based molecular fingerprints from spectral graph theory provide efficient geometry-aware measures of chemical similarity

- Date: `2026-12-09`
- Journal: Chemical Science
- Link: https://doi.org/10.1039/d6sc06309h
- Tags: equivariant_ml, h2, high_throughput, ml, priority_journal
- Authors: Jacob Toney, Ayleen Farnood, Samir Darouich, Heather J. Kulik
- Why it matters: Here, we introduce novel physics-inspired molecular fingerprints based on principles from spectral graph theory.
- Innovation: Here, we introduce novel physics-inspired molecular fingerprints based on principles from spectral graph theory.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 10. High-order tensor neural network for iteration-free structure relaxation

- Date: `2026-12-11`
- Journal: Nature Communications
- Link: https://doi.org/10.1038/s41467-026-79929-0
- Tags: catalysis, crystal, dft, h2, high_throughput, interatomic_potential, ml, priority_journal, two_d_material
- Authors: Shaobo Yu, Haoting Zhang, Yu Han, Zhennan Zhang, Zhiyue Guo
- Why it matters: Structure relaxation is important for the discovery of new materials, yet conventional ab initio optimization remains a major bottleneck in high-throughput screening workflows.
- Innovation: Structure relaxation is important for the discovery of new materials, yet conventional ab initio optimization remains a major bottleneck in high-throughput screening workflows.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Add kinetics, explicit environment effects, and active-site reconstruction checks. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: MLIP route can transfer to MOFs if trained on flexible, guest-loaded, and charged configurations.

### 11. Rational design and activity origin analysis of high-entropy perovskite oxides for the oxygen evolution reaction via an integrated strategy

- Date: `2027-01-01`
- Journal: Chemical Science
- Link: https://doi.org/10.1039/d6sc07314j
- Tags: adsorption, catalysis, dft, equivariant_ml, force_field, gnn, h2, md, ml, oxide, perovskite, priority_journal
- Authors: Ge Feng, Xiaoge Peng, Jie Pan, Zheng Lu, Xing Zhong
- Why it matters: High-entropy perovskite oxides (HEPOs) are promising candidates for the oxygen evolution reaction (OER) due to lattice distortion, the cocktail effect, and the hysteretic diffusion effect.
- Innovation: High-entropy perovskite oxides (HEPOs) are promising candidates for the oxygen evolution reaction (OER) due to lattice distortion, the cocktail effect, and the hysteretic diffusion effect.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 12. Recent applications of AI methods in PEMFC membrane electrode assembly: a review

- Date: `2026-12-01`
- Journal: Energy and AI
- Link: https://doi.org/10.1016/j.egyai.2026.100996
- Tags: active_learning, catalysis, h2, high_throughput, md, ml, review, surrogate_model
- Authors: Yiquan Rui, Xianzhi Chen, Qing Du, Jiawei Huang, Yuze Hou
- Why it matters: Adopting a hierarchical "micro-meso-macro" framework, this paper first discusses AI-driven electrocatalyst research at the microscopic scale, highlighting high-throughput screening, morphology characterization, and intrinsic descriptor identification for both platinum-based and platinum-free catalysts to boost the intrinsic kinetics of MEAs.
- Innovation: Adopting a hierarchical "micro-meso-macro" framework, this paper first discusses AI-driven electrocatalyst research at the microscopic scale, highlighting high-throughput screening, morphology characterization, and intrinsic descriptor identification for both platinum-based and platinum-free catalysts to boost the intrinsic kinetics of MEAs.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 13. Toward a Spin‐Magnetic Genome in Water Oxidation Catalysis: A Review

- Date: `2026-12-10`
- Journal: Advanced Energy Materials
- Link: https://doi.org/10.1002/aenm.71922
- Tags: catalysis, electrocatalysis, force_field, h2, photocatalysis, priority_journal, review, uncertainty, water
- Authors: Krishnendu Roy, Horst‐Günter Rubahn, Mirabbos Hojamberdiev
- Why it matters: Particular emphasis is placed on catalyst design and modulation strategies, characterization techniques, newly proposed spin‐related activity descriptors, and critical experimental protocols required for reliable evaluation and comparison.
- Innovation: Particular emphasis is placed on catalyst design and modulation strategies, characterization techniques, newly proposed spin‐related activity descriptors, and critical experimental protocols required for reliable evaluation and comparison.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 14. Microscale high-throughput screening-assisted discovery of a photo/copper dual catalytic system for benzylic C(sp 2)–C(sp 3) Suzuki–Miyaura coupling: data mining and mechanistic insights

- Date: `2026-12-09`
- Journal: Chemical Science
- Link: https://doi.org/10.1039/d6sc05841h
- Tags: catalysis, catalyst_descriptor, h2, high_throughput, photocatalysis, priority_journal
- Authors: Fujun Li, Yun Zou, Hongge Zhao, Peihao Cheng, Shuyang Liu
- Why it matters: Herein, we report a copper/photoredox catalytic system for the coupling of benzyl halides with arylboronic acids under ambient aerobic conditions, delivering up to 96% yield and enabling the synthesis of a key intermediate of Entrectinib.
- Innovation: Herein, we report a copper/photoredox catalytic system for the coupling of benzyl halides with arylboronic acids under ambient aerobic conditions, delivering up to 96% yield and enabling the synthesis of a key intermediate of Entrectinib.
- Likely limitations: Descriptor transfer depends on whether the proposed active-site model remains physically faithful in MOF node or defect environments. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.

### 15. Boundary Interphases in Solid‐State Batteries: From Structural Defects to Design Elements

- Date: `2026-11-29`
- Journal: Advanced Energy Materials
- Link: https://doi.org/10.1002/aenm.71878
- Tags: battery, electrocatalysis, electrolyte, h2, priority_journal, review, uncertainty
- Authors: Yuhao Wang, Yang Shao‐Horn, Ju Li, Weiran Zhang
- Why it matters: Solid‐state batteries offer enhanced safety and higher energy density.
- Innovation: Solid‐state batteries offer enhanced safety and higher energy density.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 16. Assessing the Transferability of General-Purpose MachineLearning Interatomic Potentials for Heterogeneous Catalysis with HetCat26

- Date: `2026-09-24`
- Journal: arXiv
- Link: https://arxiv.org/abs/2609.30621
- Tags: adsorption, catalysis, dft, equivariant_ml, foundation_model, h2, high_throughput, interatomic_potential, ml, oxide
- Authors: Alexandre Peuch, Angus Whiteside, Giaan Kler-Young, Kaifeng Niu, Jinwoo Hwang
- Why it matters: Here, we introduce HetCat26, a collection of benchmark tests designed to assess pre-trained MLIPs across key aspects of catalytic modeling, including surface energetics, metal-metal oxide interactions, adsorption, and catalytic reaction networks.
- Innovation: Here, we introduce HetCat26, a collection of benchmark tests designed to assess pre-trained MLIPs across key aspects of catalytic modeling, including surface energetics, metal-metal oxide interactions, adsorption, and catalytic reaction networks.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 17. Data-driven dimensionless analysis of CO 2 conversion and plasma non-equilibrium in plasma-catalytic systems

- Date: `2026-12-10`
- Journal: Physica Scripta
- Link: https://doi.org/10.1088/1402-4896/aec9af
- Tags: catalysis, h2, ml, reaction_dataset, surrogate_model, uncertainty
- Authors: Haoyue Liu, Yiming Yao, Daqian Zhu, Zeming Zhang, Yuhai Ding
- Why it matters: Based on datasets generated from zero-dimensional plasma kinetic simulations, the framework integrates adaptive dimensionless surrogate modeling, uncertainty quantification, active-subspace analysis, and explicit dimensionless correlation modeling to identify response-specific dominant dimensionless descriptors for CO 2 conversion and the electron-to-gas temperature ratio (T e / T g).
- Innovation: Based on datasets generated from zero-dimensional plasma kinetic simulations, the framework integrates adaptive dimensionless surrogate modeling, uncertainty quantification, active-subspace analysis, and explicit dimensionless correlation modeling to identify response-specific dominant dimensionless descriptors for CO 2 conversion and the electron-to-gas temperature ratio (T e / T g).
- Likely limitations: Catalyst generality inferred from sparse historical reaction data can still reflect reporting bias and needs targeted validation. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.

### 18. Physics-Informed Multiobjective Bayesian Optimization for Discovering High-Entropy Alloy Catalysts for CO2-to-CO Reduction

- Date: `2026-12-10`
- Journal: Journal of Chemical Theory and Computation
- Link: https://doi.org/10.1021/acs.jctc.6c01102
- Tags: active_learning, adsorption, alloy, catalysis, co2, electrocatalysis, gnn, h2, md, ml, physics_informed, separation, surrogate_model
- Authors: Seyed Mohsen Hosseini-Ardali, Ahmed Ragab, Ivo A. W. Filot, Martha White, Soumaya Yacout
- Why it matters: Here, we present a unified, physics-informed computational framework that integrates graph neural network (GNN) surrogate modeling, Monte Carlo/Molecular Dynamics (MC/MD) simulations, and multiobjective Bayesian optimization (MOBO) to accelerate the discovery of high-performance and cost-effective HEA catalysts for CO2-to-CO conversion.
- Innovation: Here, we present a unified, physics-informed computational framework that integrates graph neural network (GNN) surrogate modeling, Monte Carlo/Molecular Dynamics (MC/MD) simulations, and multiobjective Bayesian optimization (MOBO) to accelerate the discovery of high-performance and cost-effective HEA catalysts for CO2-to-CO conversion.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 19. Machine learning-guided tuning of coordination environment in tungsten single-atom catalysts for enhanced polysulfide conversion in Li–S batteries

- Date: `2027-01-01`
- Journal: Digital Discovery
- Link: https://doi.org/10.1039/d6dd00509h
- Tags: battery, catalysis, ml, symbolic_regression
- Authors: Wenwu Zhang, Hailin Gong, Zijun Yang, Yan Dong, Jiayi Qin
- Why it matters: A SISSO-derived descriptor links local coordination with activity, offering guidance for designing efficient Li–S battery cathode catalysts.
- Innovation: A SISSO-derived descriptor links local coordination with activity, offering guidance for designing efficient Li–S battery cathode catalysts.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Catalytic conclusions are likely thermodynamics-heavy unless kinetics or explicit environment are included.
- Next step: Add kinetics, explicit environment effects, and active-site reconstruction checks. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Potentially useful as a neighboring-method reference.

### 20. Machine learning and statistical models as decision-support tools in asymmetric catalysis: a perspective

- Date: `2026-12-08`
- Journal: Asymmetry
- Link: https://doi.org/10.55092/asymmetry20260009
- Tags: catalysis, force_field, h2, ml, review, uncertainty
- Authors: Leon Ganser, Laura Ielo, Esther Heid, Katharina Bica
- Why it matters: Machine learning is increasingly discussed as a tool for asymmetric catalysis, yet its adoption in everyday catalyst development remains limited.
- Innovation: Machine learning is increasingly discussed as a tool for asymmetric catalysis, yet its adoption in everyday catalyst development remains limited.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 21. Machine learning aided material design, A deterministic and bayesian algorithm fusion

- Date: `2026-12-04`
- Journal: arXiv
- Link: https://arxiv.org/abs/2612.07096
- Tags: ml, review, uncertainty
- Authors: Ioannis Kouroudis
- Why it matters: This thesis is a publication-based dissertation.
- Innovation: This thesis is a publication-based dissertation.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 22. Electronic and spin-state origins of catalytic activity in single-atom-doped RuO 2 for Mg–CO 2 batteries

- Date: `2027-01-01`
- Journal: Industrial Chemistry and Materials
- Link: https://doi.org/10.1039/d6im00401f
- Tags: battery, catalysis, symbolic_regression
- Authors: Satheesh Mani, Md Mahbubul Islam
- Why it matters: Dopant-specific spin and oxidation-state evolution controls Mg–CO 2 overpotential, distilled by SISSO into for rational single-atom catalyst design.
- Innovation: Dopant-specific spin and oxidation-state evolution controls Mg–CO 2 overpotential, distilled by SISSO into for rational single-atom catalyst design.
- Likely limitations: Catalytic conclusions are likely thermodynamics-heavy unless kinetics or explicit environment are included.
- Next step: Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Potentially useful as a neighboring-method reference.

### 23. Large Language Model-Assisted Development of Reliable Machine Learning Models for Hydrogen Evolution Reaction Catalysts

- Date: `2026-09-28`
- Journal: ACS Sustainable Chemistry & Engineering
- Link: https://doi.org/10.1021/acssuschemeng.6c03296
- Tags: catalysis, foundation_model, h2, ml, uncertainty
- Authors: Lanxin Guo, Haoyu Yang, Chi‐Yang Li, Ahmed Badreldin, Shengyao Wang
- Why it matters: Reliable experimental datasets are essential for accelerating sustainable hydrogen production through data-driven electrocatalyst discovery.
- Innovation: Reliable experimental datasets are essential for accelerating sustainable hydrogen production through data-driven electrocatalyst discovery.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 24. A Large Language Model-Driven Nanozyme Database Enables Machine Learning-Guided Discovery of Hydrolase Mimics

- Date: `2026-12-01`
- Journal: bioRxiv (Cold Spring Harbor Laboratory)
- Link: https://doi.org/10.64898/2026.11.29.770096
- Tags: foundation_model, h2, high_throughput, ml, separation
- Authors: Jiang Du, Yihan Tang, Chenxin Zhu, Bing Jiang, Yunlei Chen
- Why it matters: Nanozymes are nanomaterials with enzyme-like catalytic activities that have attracted considerable research interest and accumulated massive literature results.
- Innovation: Nanozymes are nanomaterials with enzyme-like catalytic activities that have attracted considerable research interest and accumulated massive literature results.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 25. Uncertainty-Aware Retrospective Active Learning for Electrodeposited Fe-Co-Ni Oxygen Evolution Catalysts

- Date: `2027-01-01`
- Journal: Journal of Materials Chemistry A
- Link: https://doi.org/10.1039/d6ta06613e
- Tags: active_learning, catalysis, uncertainty, water
- Authors: Samuel Brhane Alemayohu, Andraž Stariha, Marjan Bele, Črtomir Donik, Irena Paulin
- Why it matters: The development of efficient and stable oxygen evolution catalysts based on earth-abundant elements remains a challenge for scalable water electrolysis.
- Innovation: The development of efficient and stable oxygen evolution catalysts based on earth-abundant elements remains a challenge for scalable water electrolysis.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Catalytic conclusions are likely thermodynamics-heavy unless kinetics or explicit environment are included.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 26. Descriptor-Based Pre-Training Improves Reaction Property Prediction

- Date: `2026-09-11`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15008692/v1
- Tags: gnn, h2, ml, self_supervised, transfer_learning
- Authors: Akshat Shirish Zalte, Cheng FANG, Yiting Zheng, Essam Metwally, Alan G. Cheng
- Why it matters: We introduce CheMeleon-Rxn, a pre-trained reaction graph neural network that adapts the CheMeleon framework to condensed graphs of reaction (CGR) and demonstrates that descriptor-regression is an effective pre-training strategy for low-data reaction property prediction.
- Innovation: We introduce CheMeleon-Rxn, a pre-trained reaction graph neural network that adapts the CheMeleon framework to condensed graphs of reaction (CGR) and demonstrates that descriptor-regression is an effective pre-training strategy for low-data reaction property prediction.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 27. Mechanistic and data-driven investigation of copper (II) removal from wastewater onto a cellulose nanocrystal–chitosan composite: DFT, soft computing, and Monte Carlo simulation

- Date: `2026-12-03`
- Journal: Cleaner Water
- Link: https://doi.org/10.1016/j.clwat.2026.100359
- Tags: adsorption, crystal, dft, h2, ml, uncertainty
- Authors: Banza Jean Claude, Vhahangwele Masindi, Georgina Calypso Kalogerakis
- Why it matters: The production of sustainable and efficient adsorbents for the removal of heavy metals from industrial wastewater is still indispensable.
- Innovation: The production of sustainable and efficient adsorbents for the removal of heavy metals from industrial wastewater is still indispensable.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
