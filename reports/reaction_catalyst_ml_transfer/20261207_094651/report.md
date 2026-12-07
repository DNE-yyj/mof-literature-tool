# Literature Update

- Generated: `2026-12-07T09:46:51`
- Profile: `reaction_catalyst_ml_transfer`
- Since: `2016-12-09`
- Papers retained: `29`

## Overview

Collected 29 deduplicated papers for profile `reaction_catalyst_ml_transfer`. This transfer profile keeps non-MOF ML papers when they carry a concrete method signal; 29 retained papers are outside direct MOF literature. 29 papers contain transferable method tags and 8 appear in priority journals or major venue families. 24 papers also carry explicit material-system tags, helping judge whether the chemistry is close enough to MOFs.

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

### 4. Machine Learning for Synthetic Organic Chemistry: Methods, Applications, and Best Practices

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

### 5. Developing reaction generality through substrate-adaptive optimization: Modular access to functionalized activated olefins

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

### 6. Boundary Interphases in Solid‐State Batteries: From Structural Defects to Design Elements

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

### 7. Computational Discovery of Two-Dimensional Carbon Nitride-Supported Single-Atom Catalysts for Efficient Oxygen Evolution and Reduction

- Date: `2026-11-28`
- Journal: ACS Catalysis
- Link: https://doi.org/10.1021/acscatal.6c07896
- Tags: adsorption, catalysis, dft, electrocatalysis, h2, high_throughput, ml, symbolic_regression, two_d_material
- Authors: Long Zhang, Zhaojie Tan, Renjie Mo, Long Li, Ivo A. W. Filot
- Why it matters: Here, we present a framework that combines multiscale computational methods with interpretable machine learning to design and screen carbon nitride-supported transition metal atoms (TM/CxNy) for the oxygen evolution reaction (OER) and oxygen reduction reaction (ORR).
- Innovation: Here, we present a framework that combines multiscale computational methods with interpretable machine learning to design and screen carbon nitride-supported transition metal atoms (TM/CxNy) for the oxygen evolution reaction (OER) and oxygen reduction reaction (ORR).
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Potentially useful as a neighboring-method reference.

### 8. ReConLiG: Reaction-Guided Design of Organometallic Ligands via Decoupled Generative Pretraining and Contrastive Alignment

- Date: `2026-11-20`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15012509/v1
- Tags: catalysis, generative_model, reaction_dataset, self_supervised, separation, transfer_learning
- Authors: Zihao Ye, Anqi Lin, Pengxiang Cai, Yeyun Chen, Zhehong Ai
- Why it matters: Existing generative models rely on predefined molecular descriptors or require extensive labelled data for reaction-specific fine-tuning.
- Innovation: Existing generative models rely on predefined molecular descriptors or require extensive labelled data for reaction-specific fine-tuning.
- Likely limitations: Catalyst generality inferred from sparse historical reaction data can still reflect reporting bias and needs targeted validation. Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer.
- Next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints.
- MOF relevance: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.

### 9. Scalable Prediction of Complex Surface Reconstructions under Reaction Conditions via Variable-Lattice Harmony-Search-Based Global Optimization

- Date: `2026-12-04`
- Journal: Journal of Chemical Theory and Computation
- Link: https://doi.org/10.1021/acs.jctc.6c01917
- Tags: catalysis, dft, h2, interatomic_potential, ml, oxide, transfer_learning, uncertainty
- Authors: Shi-Yang Chen, Xiao-Ming Cao
- Why it matters: Here, we develop variable-lattice Harmony-search-based Atomic Structural Global Optimization (HASGO) to identify catalyst active phases under reaction conditions.
- Innovation: Here, we develop variable-lattice Harmony-search-based Atomic Structural Global Optimization (HASGO) to identify catalyst active phases under reaction conditions.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 10. Microscale high-throughput screening-assisted discovery of a photo/copper dual catalytic system for benzylic C(sp 2)–C(sp 3) Suzuki–Miyaura coupling: data mining and mechanistic insights

- Date: `2026-10-22`
- Journal: Chemical Science
- Link: https://doi.org/10.1039/d6sc05841h
- Tags: catalysis, catalyst_descriptor, h2, high_throughput, photocatalysis, priority_journal
- Authors: Fujun Li, Yun Zou, Hongge Zhao, Peihao Cheng, Shuyang Liu
- Why it matters: Herein, we report a copper/photoredox catalytic system for the coupling of benzyl halides with arylboronic acids under ambient aerobic conditions, delivering up to 96% yield and enabling the synthesis of a key intermediate of Entrectinib.
- Innovation: Herein, we report a copper/photoredox catalytic system for the coupling of benzyl halides with arylboronic acids under ambient aerobic conditions, delivering up to 96% yield and enabling the synthesis of a key intermediate of Entrectinib.
- Likely limitations: Descriptor transfer depends on whether the proposed active-site model remains physically faithful in MOF node or defect environments. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.

### 11. Assessing the Transferability of General-Purpose MachineLearning Interatomic Potentials for Heterogeneous Catalysis with HetCat26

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

### 12. Physics-based molecular fingerprints from spectral graph theory provide efficient geometry-aware measures of chemical similarity

- Date: `2026-10-15`
- Journal: Chemical Science
- Link: https://doi.org/10.1039/d6sc06309h
- Tags: equivariant_ml, h2, high_throughput, ml, priority_journal
- Authors: Jacob Toney, Ayleen Farnood, Samir Darouich, Heather J. Kulik
- Why it matters: Here, we introduce novel physics-inspired molecular fingerprints based on principles from spectral graph theory.
- Innovation: Here, we introduce novel physics-inspired molecular fingerprints based on principles from spectral graph theory.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 13. Underexplored Catalysts as General Structures: Application of Machine Learning Techniques for Reaction‐Specific Datasets

- Date: `2026-07-10`
- Journal: Angewandte Chemie
- Link: https://doi.org/10.1002/ange.8169897
- Tags: catalysis, h2, high_throughput, ml, priority_journal, reaction_dataset
- Authors: Jiajing Li, Isaiah O. Betinol, Junshan Lai, Soresu Juyo, Jolene P. Reid
- Why it matters: General catalysts are usually identified through broad experimental screening to find structures that perform reliably across many substrates and reaction classes.
- Innovation: General catalysts are usually identified through broad experimental screening to find structures that perform reliably across many substrates and reaction classes.
- Likely limitations: Catalyst generality inferred from sparse historical reaction data can still reflect reporting bias and needs targeted validation. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.

### 14. Data-driven dimensionless analysis of CO 2 conversion and plasma non-equilibrium in plasma-catalytic systems

- Date: `2026-12-02`
- Journal: Physica Scripta
- Link: https://doi.org/10.1088/1402-4896/aec9af
- Tags: catalysis, co2, h2, ml, reaction_dataset, surrogate_model, uncertainty
- Authors: Haoyue Liu, Yiming Yao, Daqian Zhu, Zeming Zhang, Yuhai Ding
- Why it matters: Based on datasets generated from zero-dimensional plasma kinetic simulations, the framework integrates adaptive dimensionless surrogate modeling, uncertainty quantification, active-subspace analysis, and explicit dimensionless correlation modeling to identify response-specific dominant dimensionless descriptors for CO2 conversion and the electron-to-gas temperature ratio (Te/Tg).
- Innovation: Based on datasets generated from zero-dimensional plasma kinetic simulations, the framework integrates adaptive dimensionless surrogate modeling, uncertainty quantification, active-subspace analysis, and explicit dimensionless correlation modeling to identify response-specific dominant dimensionless descriptors for CO2 conversion and the electron-to-gas temperature ratio (Te/Tg).
- Likely limitations: Catalyst generality inferred from sparse historical reaction data can still reflect reporting bias and needs targeted validation. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.

### 15. Work Function and High‐Coverage Adsorption Energy as Hydrogen‐Evolution Descriptors on Ag‐Au‐Pd‐Pt Alloys

- Date: `2026-12-03`
- Journal: Angewandte Chemie
- Link: https://doi.org/10.1002/ange.2886310
- Tags: adsorption, alloy, electrocatalysis, gnn, h2, ml, priority_journal
- Authors: Zacharias Liasi, Ridha Zerdoumi, Felix Thelen, Geovane Arruda de Oliveira, Rico Zehl
- Why it matters: Hydrogen-evolution activity is commonly rationalized through hydrogen adsorption energies and the Sabatier principle, yet this descriptor picture becomes ambiguous on multimetallic surfaces, where each composition exposes a distribution of local adsorption environments.
- Innovation: Hydrogen-evolution activity is commonly rationalized through hydrogen adsorption energies and the Sabatier principle, yet this descriptor picture becomes ambiguous on multimetallic surfaces, where each composition exposes a distribution of local adsorption environments.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 16. Unveiling Nonlinear Driving Mechanisms of the Popularity of Internet-Famous Spaces: An Empirical Study of Nanjing Based on Social Media Data and Explainable Machine Learning

- Date: `2027-06-01`
- Journal: Journal of Urban Planning and Development
- Link: https://doi.org/10.1061/jupddm.upeng-7060
- Tags: catalysis, h2, ml, review, symbolic_regression
- Authors: Xia Wang, Changzheng Jiang, Xigang Zhu
- Why it matters: Abstract The proliferation of social media and the evolution of consumption patterns have positioned internet-famous spaces, locations that gain widespread visibility through digital platforms, as significant catalysts for shaping urban identity, directing consumption flows, and driving urban regeneration.
- Innovation: Abstract The proliferation of social media and the evolution of consumption patterns have positioned internet-famous spaces, locations that gain widespread visibility through digital platforms, as significant catalysts for shaping urban identity, directing consumption flows, and driving urban regeneration.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Catalytic conclusions are likely thermodynamics-heavy unless kinetics or explicit environment are included.
- Next step: Add kinetics, explicit environment effects, and active-site reconstruction checks. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Potentially useful as a neighboring-method reference.

### 17. Machine learning-guided tuning of coordination environment in tungsten single-atom catalysts for enhanced polysulfide conversion in Li–S batteries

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

### 18. Tailorable deep eutectic solvents for sustainable lignocellulose refining: from platform design to value-added products

- Date: `2026-11-26`
- Journal: National Science Review
- Link: https://doi.org/10.1093/nsr/nwag737
- Tags: active_learning, catalysis, force_field, h2, polymer, review, water
- Authors: Yongzhuang Liu, Kaixia Liang, Zhiqian Meng, Meng Liu, Qi Tang
- Why it matters: Efficient utilization of renewable carbon requires lignocellulosic biorefineries that can deconstruct plant cell walls while preserving the value of cellulose, hemicellulose and lignin.
- Innovation: Efficient utilization of renewable carbon requires lignocellulosic biorefineries that can deconstruct plant cell walls while preserving the value of cellulose, hemicellulose and lignin.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 19. Construction of Reliable Vertical Large Language Model Systems for Sustainable Catalysis: From Evidence‐Bound Knowledge Extraction to Closed‐Loop Catalyst Discovery

- Date: `2026-11-18`
- Journal: ChemSusChem
- Link: https://doi.org/10.1002/cssc.71230
- Tags: active_learning, catalysis, force_field, foundation_model, h2, review
- Authors: Xinlei Tu, Rubo Fang, Lixia Guo, Haowei Lyu, YaShuang Zhao
- Why it matters: Catalysis is central to energy conversion and green chemistry, but its development is constrained by fragmented literature data, complex reaction systems, difficult mechanistic identification, and reliance on empirical trial and error.
- Innovation: Catalysis is central to energy conversion and green chemistry, but its development is constrained by fragmented literature data, complex reaction systems, difficult mechanistic identification, and reliance on empirical trial and error.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 20. Role of Hydrogen Coverage and Surface Atom Arrangement in Predicting the Composition-Dependent Activity of Au–Pd/Pd(111) Surface Alloys for Hydrogen Evolution

- Date: `2026-11-30`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15013066/v1
- Tags: adsorption, alloy, catalysis, dft, h2, interatomic_potential, ml
- Authors: Leonardo Henrique de Morais, Mailde S. Ozório, Zacharias Liasi, Henrik H. Kristoffersen, Alfred Ludwig
- Why it matters: We computationally investigate Au–Pd/Pd(111) surface alloys in which surface Pd atoms are replaced by Au, generating representative low-energy surface atom arrangements between 4 and 72% Au, using a machine learning interatomic potential validated with DFT.
- Innovation: We computationally investigate Au–Pd/Pd(111) surface alloys in which surface Pd atoms are replaced by Au, generating representative low-energy surface atom arrangements between 4 and 72% Au, using a machine learning interatomic potential validated with DFT.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: MLIP route can transfer to MOFs if trained on flexible, guest-loaded, and charged configurations.

### 21. Electronic and spin-state origins of catalytic activity in single-atom-doped RuO 2 for Mg–CO 2 batteries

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

### 22. Ioc-Mldroid: a Hybrid Approach for Detection of Android Based Malicious Applications Using Indicators of Compromise (Iocs) and Machine Learning

- Date: `2027-06-15`
- Journal: i-manager's Journal on Computer Science
- Link: https://doi.org/10.26634/jcom.14.1.1372
- Tags: h2, ml, surrogate_model
- Authors: V VENKATESWARA RAO
- Why it matters: Android operating system has taken over the mobile ecosystem across the world and thus is a prime target of more advanced malware that uses its ability to obfuscate, dynamically load code, encrypted communications and even environment aware evasion behaviors.
- Innovation: Android operating system has taken over the mobile ecosystem across the world and thus is a prime target of more advanced malware that uses its ability to obfuscate, dynamically load code, encrypted communications and even environment aware evasion behaviors.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Potentially useful as a neighboring-method reference.

### 23. Composable physicochemical intelligence guides catalyst discovery for chemical synthesis

- Date: `2026-11-27`
- Journal: Research Square
- Link: https://doi.org/10.21203/rs.3.rs-11778774/v1
- Tags: active_learning, catalysis, high_throughput, polymer
- Authors: Xiaonan Wang, Wentao Li, Qilong Cai, Qi Lei, Jinxing Chen
- Why it matters: To overcome this challenge, we present Composable Catalytic Intelligence (CatAI), a physics-grounded modular AI framework that learns 1.8 million structure-property relations and organizes them into 30 physicochemical encoders.
- Innovation: To overcome this challenge, we present Composable Catalytic Intelligence (CatAI), a physics-grounded modular AI framework that learns 1.8 million structure-property relations and organizes them into 30 physicochemical encoders.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 24. Learning Physically Meaningful and Actionable Key Geometries via Multimodal Information Bottlenecks for Molecule--Surface System Discovery

- Date: `2026-11-26`
- Journal: arXiv
- Link: https://arxiv.org/abs/2611.35504
- Tags: catalysis, h2, high_throughput, ml, multimodal
- Authors: Zhenzhong Wang, Nianze Wu, Chenggong Huang, Lu Qiu, Min Jiang
- Why it matters: Specifically, Geomo formulates motif discovery as a multimodal information bottleneck problem, aiming to identify the motifs that maximally correlate with the target property while closely aligning with textual expert-crafted descriptors.
- Innovation: Specifically, Geomo formulates motif discovery as a multimodal information bottleneck problem, aiming to identify the motifs that maximally correlate with the target property while closely aligning with textual expert-crafted descriptors.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Add kinetics, explicit environment effects, and active-site reconstruction checks. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Potentially useful as a neighboring-method reference.

### 25. MultiCat-KG: An Intelligent System Integrating Knowledge Graph and Large Language Model for Recommendation of Tandem Reaction Pathways Across Electro-, Photo- and Thermocatalysis

- Date: `2026-11-23`
- Journal: ACS Applied Catalysis
- Link: https://doi.org/10.1021/acsappcat.6c00099
- Tags: catalysis, electrocatalysis, foundation_model, h2, ml, separation
- Authors: Fei Fu, Jie Hu, Tiantian Wang, Zhili Lin, Weifeng Chen
- Why it matters: Catalysis plays a central role in modern chemistry and chemical engineering, but it faces challenges, such as limited product selectivity, side reactions, greenhouse gas emissions, and high energy consumption.
- Innovation: Catalysis plays a central role in modern chemistry and chemical engineering, but it faces challenges, such as limited product selectivity, side reactions, greenhouse gas emissions, and high energy consumption.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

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

### 28. Machine learning approaches to predicting metal catalyst performance in olefin polymerization

- Date: `2026-07-01`
- Journal: Inorganic Chemistry Frontiers
- Link: https://doi.org/10.1039/d6qi00924g
- Tags: active_learning, catalysis, ml, polymer, review
- Authors: Yin-Pok Wong, Paula L. Diaconescu
- Why it matters: This review discusses recent efforts in applying supervised, unsupervised, and active learning methods to metal-catalyzed olefin polymerization.
- Innovation: This review discusses recent efforts in applying supervised, unsupervised, and active learning methods to metal-catalyzed olefin polymerization.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 29. Diatom‐Inspired Hierarchical Macro‐Mesoporous AuPd/ZnO with Topology‑Induced Metal‐Support Interactions for Ultrasensitive Monitoring of Bacterial Volatile Biomarkers

- Date: `2026-11-14`
- Journal: Advanced Functional Materials
- Link: https://doi.org/10.1002/adfm.79618
- Tags: alloy, crystal, dft, h2, porous_material, uncertainty
- Authors: Yongheng Zhu, Xingyu Wang, Keheng Zhu, Weihao Wu, Jingting Han
- Why it matters: Inspired by the hierarchical porous architecture of diatom frustules, we report a biomimetic hierarchically ordered macroporous mesoporous AuPd/ZnO composite as a high‐performance sensing platform for trace detection of 3 ‐hydroxy‐2‐butanone (3H2B), a critical volatile biomarker of Listeria monocytogenes.
- Innovation: Inspired by the hierarchical porous architecture of diatom frustules, we report a biomimetic hierarchically ordered macroporous mesoporous AuPd/ZnO composite as a high‐performance sensing platform for trace detection of 3 ‐hydroxy‐2‐butanone (3H2B), a critical volatile biomarker of Listeria monocytogenes.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
