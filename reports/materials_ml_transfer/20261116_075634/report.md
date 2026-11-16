# Literature Update

- Generated: `2026-11-16T07:56:34`
- Profile: `materials_ml_transfer`
- Since: `2023-11-17`
- Papers retained: `30`

## Overview

Collected 30 deduplicated papers for profile `materials_ml_transfer`. This transfer profile keeps non-MOF ML papers when they carry a concrete method signal; 29 retained papers are outside direct MOF literature. 30 papers contain transferable method tags and 4 appear in priority journals or major venue families. 16 papers also carry explicit material-system tags, helping judge whether the chemistry is close enough to MOFs.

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

### 1. End-to-End Learning from Experimental Data: Integrating the PC-SAFT Equation of State into Neural Networks Training for Improved Polymer Parameter Estimation

- Date: `2026-11-10`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15011908/v2
- Tags: gnn, h2, ml, physics_informed, polymer, self_supervised, transfer_learning
- Authors: Hasan Ismaeel, Eleonora Ricci, Panagiotis Krokidas, Vassilis Gkatsis, George Giannakopoulos
- Why it matters: Accurate and computationally efficient thermodynamic models are essential for the design, optimization, and operation of many (bio)chemical processes involving polymer solutions, blends, and membranes.
- Innovation: Accurate and computationally efficient thermodynamic models are essential for the design, optimization, and operation of many (bio)chemical processes involving polymer solutions, blends, and membranes.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 2. Equivariant Interatomic Potentials without Tensor Products

- Date: `2026-11-10`
- Journal: Journal of Chemical Theory and Computation
- Link: https://doi.org/10.1021/acs.jctc.6c00712
- Tags: crystal, dft, equivariant_ml, h2, high_throughput, interatomic_potential, md
- Authors: Thiago Reschützegger, Sarp Aykent, Gabriel Jacob Perin, Bruno Henrique Nunes, Flaviu S. Cipcigan
- Why it matters: Here we introduce Geodite, an equivariant message-passing architecture that replaces tensor products while incorporating physical priors to ensure smooth, well-behaved potential energy surfaces.
- Innovation: Here we introduce Geodite, an equivariant message-passing architecture that replaces tensor products while incorporating physical priors to ensure smooth, well-behaved potential energy surfaces.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 3. Unveiling catalytic microenvironments: the convergence of conventional computations and machine learning paradigms

- Date: `2026-11-06`
- Journal: AI Agent
- Link: https://doi.org/10.20517/aiagent.2026.24
- Tags: adsorption, battery, catalysis, crystal, dft, electrocatalysis, electrolyte, foundation_model, h2, interatomic_potential, md, ml, review, symbolic_regression
- Authors: Xiansheng Yu, Letian Chen, Xu Hu, Fengjuan Chen, Xu Zhang
- Why it matters: Third, interpretable machine learning and symbolic regression are emerging as tools for identifying physically meaningful descriptors that connect local structural and electronic microenvironments with catalytic activity.
- Innovation: Third, interpretable machine learning and symbolic regression are emerging as tools for identifying physically meaningful descriptors that connect local structural and electronic microenvironments with catalytic activity.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 4. Generative inverse estimation of 3D atomic coordination from near-edge spectra via equivariant diffusion models

- Date: `2026-11-12`
- Journal: npj Computational Materials
- Link: https://doi.org/10.1038/s41524-026-02384-4
- Tags: crystal, equivariant_ml, generative_model, md, priority_journal
- Authors: Ren Okubo, Yu Fujikata, Izumi Takahara, Teruyasu Mizoguchi
- Why it matters: We present an equivariant diffusion model that generates the distribution of site-specific 3D structures directly from near-edge spectra (ELNES/XANES).
- Innovation: We present an equivariant diffusion model that generates the distribution of site-specific 3D structures directly from near-edge spectra (ELNES/XANES).
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 5. Toward Computationally Guided ATRP for Energy Materials: An Evidence-Graded Parameter–Structure–Function Framework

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

### 6. Modeling the inner electric double layer using short-range machine learning potentials: A critical assessment

- Date: `2026-11-11`
- Journal: The Journal of Chemical Physics
- Link: https://doi.org/10.1063/5.0359674
- Tags: battery, catalysis, dft, electrocatalysis, electrolyte, equivariant_ml, gnn, h2, interatomic_potential, md, ml, water
- Authors: Lucas B. T. de Kam, Jiaxin Zhu, Ankit Mathanker, Katharina Doblhoff-Dier, Nitish Govindarajan
- Why it matters: Atomistic simulations of electrochemical interfaces typically require large system sizes and long simulation times to obtain reliable thermodynamic properties.
- Innovation: Atomistic simulations of electrochemical interfaces typically require large system sizes and long simulation times to obtain reliable thermodynamic properties.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 7. Data-Driven Design and Optimization of TPMS Structures: A Critical Review of Deep Learning, Inverse Design, and Multiscale Engineering Applications

- Date: `2026-11-11`
- Journal: ACS Applied Engineering Materials
- Link: https://doi.org/10.1021/acsaenm.6c01418
- Tags: force_field, generative_model, h2, high_throughput, ml, physics_informed, review, uncertainty
- Authors: Suriya Babu, Gopalakrishnan Thangavel, Abhishek Agarwal
- Why it matters: Abstract Triply periodic minimal surface (TPMS) structures provide a compact geometric platform for tailoring mechanical, thermal−hydraulic, transport, and energy absorption behaviors, but their coupled design space makes repeated numerical evaluation expensive, particularly for functionally graded and multiscale structures.
- Innovation: Abstract Triply periodic minimal surface (TPMS) structures provide a compact geometric platform for tailoring mechanical, thermal−hydraulic, transport, and energy absorption behaviors, but their coupled design space makes repeated numerical evaluation expensive, particularly for functionally graded and multiscale structures.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 8. Governed Hybrid Agency: A Critical Evidence Map of Cognitive Architectures for Foundation-Model Agents

- Date: `2026-11-13`
- Journal: Journal of Artificial Intelligence Research
- Link: https://doi.org/10.1613/jair.1.23727
- Tags: foundation_model, generative_model, h2, multimodal, review, uncertainty
- Authors: Darius Sabaliauskas, Aistė Diržytė
- Why it matters: Background.
- Innovation: Background.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 9. Digital twins for intelligent intersections: A literature review

- Date: `2026-11-13`
- Journal: Transportation Research Interdisciplinary Perspectives
- Link: https://doi.org/10.1016/j.trip.2026.102352
- Tags: foundation_model, high_throughput, ml, multimodal, review, uncertainty
- Authors: Alben Rome Bagabaldo, Jürgen Hackl
- Why it matters: Digital twins (DTs) are increasingly proposed as a pathway toward safer, more adaptive, and more efficient intersection management, yet the literature remains conceptually uneven and methodologically fragmented.
- Innovation: Digital twins (DTs) are increasingly proposed as a pathway toward safer, more adaptive, and more efficient intersection management, yet the literature remains conceptually uneven and methodologically fragmented.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 10. MatBind: a shared embedding space for multimodal materials characterization

- Date: `2026-11-14`
- Journal: npj Computational Materials
- Link: https://doi.org/10.1038/s41524-026-02382-6
- Tags: crystal, h2, multimodal, priority_journal, self_supervised, separation
- Authors: L Yang, A Chandran, Jona Östreicher, Evgenii Sovetkin, Adrian Mirza
- Why it matters: We present MatBind , a contrastive learning framework that aligns four material modalities—crystal structure, powder X-ray diffraction (pXRD) simulated from structures, density of states (DOS), and text—into a unified embedding space using crystal structure as the central physical anchor.
- Innovation: We present MatBind , a contrastive learning framework that aligns four material modalities—crystal structure, powder X-ray diffraction (pXRD) simulated from structures, density of states (DOS), and text—into a unified embedding space using crystal structure as the central physical anchor.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 11. Out-of-the-Box Tabular Foundation Models for Bayesian Optimization in Materials Discovery

- Date: `2026-11-09`
- Journal: arXiv (Cornell University)
- Link: https://arxiv.org/abs/2611.12491
- Tags: active_learning, foundation_model, h2, high_throughput, ml, surrogate_model
- Authors: Klemens Flöge, Simon Bing, Léo Grinsztajn, Eliott Kalfon, Lennart Purucker
- Why it matters: Bayesian optimization is widely used in active learning loops for materials science.
- Innovation: Bayesian optimization is widely used in active learning loops for materials science.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 12. Next-generation process monitoring and control for metal additive manufacturing: toward a physics-informed digital twin framework

- Date: `2026-11-06`
- Journal: Virtual and Physical Prototyping
- Link: https://doi.org/10.1080/17452759.2026.2751873
- Tags: active_learning, ml, physics_informed, review, surrogate_model
- Authors: Kunpeng Zhu, Yangkun Mao, Qi Zhou, Jiawei Yan, Jiangge Deng
- Why it matters: Metal additive manufacturing (MAM) enables fabrication of geometrically complex components but faces process-induced defects that undermine quality consistency.
- Innovation: Metal additive manufacturing (MAM) enables fabrication of geometrically complex components but faces process-induced defects that undermine quality consistency.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 13. Transferable Machine Learning of Electronic Hamiltonians with Superposition-of-Atomic-Potentials Features

- Date: `2026-11-11`
- Journal: Journal of Chemical Theory and Computation
- Link: https://doi.org/10.1021/acs.jctc.6c01477
- Tags: gnn, h2, high_throughput, ml, physics_informed, separation
- Authors: Chaoqun Zhang, Christian Venturella, Enzhi Chen, Tianyu Zhu
- Why it matters: We introduce a Hamiltonian learning framework built on electronic features derived from the superposition-of-atomic-potentials (SAP) approximation, an efficient self-consistent-field initial guess that captures essential electron–electron screening.
- Innovation: We introduce a Hamiltonian learning framework built on electronic features derived from the superposition-of-atomic-potentials (SAP) approximation, an efficient self-consistent-field initial guess that captures essential electron–electron screening.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 14. Agentic AI for intelligent battery management systems: From diagnosis to autonomous control

- Date: `2026-11-11`
- Journal: Journal of Power Sources
- Link: https://doi.org/10.1016/j.jpowsour.2026.241947
- Tags: active_learning, battery, h2, ml, multimodal, physics_informed, review, uncertainty
- Authors: Hamidreza Namazi, Neha Sharma, Michal Schmirler, Mohamad Fani Sulaima
- Why it matters: Battery management systems (BMSs) are evolving from threshold-based supervisory units and isolated predictive modules toward intelligent, closed-loop decision architectures capable of diagnosis, prognosis, optimization, and autonomous control.
- Innovation: Battery management systems (BMSs) are evolving from threshold-based supervisory units and isolated predictive modules toward intelligent, closed-loop decision architectures capable of diagnosis, prognosis, optimization, and autonomous control.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 15. Band gap predictions through transfer learning with hybrid crystal graph neural networks using Coulomb spectra and chemical statistics: a leave-one-out cross-validated assessment

- Date: `2026-11-11`
- Journal: Gümüşhane Üniversitesi Fen Bilimleri Enstitüsü Dergisi
- Link: https://doi.org/10.17714/gumusfenbil.1868489
- Tags: crystal, dft, gnn, h2, high_throughput, ml, oxide, perovskite, transfer_learning, uncertainty
- Authors: Aytac Celik
- Why it matters: Experimental band gaps are scarce, so most screening workflows fall back on Density Functional Theory (DFT), which is cheap enough to run at scale but systematically underestimates gaps.
- Innovation: Experimental band gaps are scarce, so most screening workflows fall back on Density Functional Theory (DFT), which is cheap enough to run at scale but systematically underestimates gaps.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 16. Reweighting Free Energy Profiles with Universal Machine Learning Interatomic Potentials for Fast Consensus Building

- Date: `2026-11-09`
- Journal: Journal of Chemical Theory and Computation
- Link: https://doi.org/10.1021/acs.jctc.6c02044
- Tags: dft, equivariant_ml, h2, high_throughput, interatomic_potential, md, ml, zeolite
- Authors: Sauradeep Majumdar, Miguel Steiner, Johannes C. B. Dietschreit, Swagata Roy, Daniel Willimetz
- Why it matters: To sidestep the collapse, we introduce a systematic, scalable reweighting framework spanning exponential reweighting, the Gaussian approximation, and the energy-only estimator.
- Innovation: To sidestep the collapse, we introduce a systematic, scalable reweighting framework spanning exponential reweighting, the Gaussian approximation, and the energy-only estimator.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 17. Predictive Modelling of Electronic Materials: A Review of Deep Learning Techniques in Computer Engineering

- Date: `2026-12-01`
- Journal: ASEAN Journal for Science and Engineering in Materials
- Link: https://ejournal.bumipublikasinusantara.id/index.php/ajsem/article/view/938
- Tags: generative_model, gnn, h2, high_throughput, ml, review, separation, two_d_material
- Authors: Agis Abhi Rafdhi, Hanhan Maulana, Senny Luckyardi, Eddy Soeryanto Soegoto, Dostnazar Ximmataliyev
- Why it matters: This review evaluates the application of deep learning (DL) for the predictive modeling of electronic materials in computer engineering.
- Innovation: This review evaluates the application of deep learning (DL) for the predictive modeling of electronic materials in computer engineering.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 18. Performance of two machine-learning interatomic potentials for studying hydrogen isotope diffusion in vanadium

- Date: `2026-11-12`
- Journal: Computational Materials Science
- Link: https://doi.org/10.1016/j.commatsci.2026.115194
- Tags: dft, foundation_model, h2, high_throughput, interatomic_potential, md, uncertainty
- Authors: Prashanth Srinivasan, Krishna Chaitanya Pitike, Wahyu Setyawan, Mark R. Gilbert, D. Nguyen-Manh
- Why it matters: In this work, we develop two machine-learning interatomic potentials (MLIPs) – an atomic cluster expansion (ACE) potential and a deep-learning neural network (DeepMD) potential – to study the behavior of hydrogen (H) isotopes in irradiated V.
- Innovation: In this work, we develop two machine-learning interatomic potentials (MLIPs) – an atomic cluster expansion (ACE) potential and a deep-learning neural network (DeepMD) potential – to study the behavior of hydrogen (H) isotopes in irradiated V.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 19. Elucidation of Mg-Ion Diffusion Factors in Mg–O-Based Materials Using Machine-Learning Interatomic Potentials and Causal Analysis

- Date: `2026-11-10`
- Journal: The Journal of Physical Chemistry C
- Link: https://doi.org/10.1021/acs.jpcc.6c04722
- Tags: battery, catalyst_descriptor, foundation_model, h2, high_throughput, interatomic_potential, md, oxide
- Authors: Keisuke Makino, Koichi Gocho, Haruka Okada, Naoto Tanibata, Hayami Takeda
- Why it matters: Representative materials were selected by clustering composition descriptors and structural descriptors derived from radial distribution functions (RDFs) and angular distribution functions (ADFs).
- Innovation: Representative materials were selected by clustering composition descriptors and structural descriptors derived from radial distribution functions (RDFs) and angular distribution functions (ADFs).
- Likely limitations: Descriptor transfer depends on whether the proposed active-site model remains physically faithful in MOF node or defect environments. Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures.
- Next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.

### 20. Physics-informed symbolic regression for predicting the glass transition temperature of alkali borate glasses

- Date: `2026-11-09`
- Journal: Journal of Non-Crystalline Solids
- Link: https://doi.org/10.1016/j.jnoncrysol.2026.124419
- Tags: dft, h2, physics_informed, symbolic_regression, uncertainty
- Authors: Leonardo dos Santos Vitoria, Márcio Luis Ferreira Nascimento, Susana de Souza Lalic, Daniel R. Cassar
- Why it matters: Here, we apply physics-informed symbolic regression (combining evolutionary search with physically meaningful descriptors) to derive an interpretable closed-form expression for T g for the x M 2 O ⋅ ( 100 − x ) B 2 O 3 glass family, with M = Li, Na and K, and x expressed in mol%, followed by extrapolation to M = Rb and Cs.
- Innovation: Here, we apply physics-informed symbolic regression (combining evolutionary search with physically meaningful descriptors) to derive an interpretable closed-form expression for T g for the x M 2 O ⋅ ( 100 − x ) B 2 O 3 glass family, with M = Li, Na and K, and x expressed in mol%, followed by extrapolation to M = Rb and Cs.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 21. Percolation and site energy distribution jointly control Li+ transport in disordered rocksalt positive electrodes

- Date: `2026-11-13`
- Journal: Nature Communications
- Link: https://doi.org/10.1038/s41467-026-79420-w
- Tags: battery, h2, interatomic_potential, md, ml, priority_journal
- Authors: Junhong Liao, Zihui Li, Hao Chen, Yaoshu Xie, Ziyi Man
- Why it matters: To reconcile these conflicting factors, we construct a design map spanning the full Li–Mn–Ti–O composition space, establishing a Li-site energy rectified percolation metric that transforms their interaction into a quantifiable descriptor.
- Innovation: To reconcile these conflicting factors, we construct a design map spanning the full Li–Mn–Ti–O composition space, establishing a Li-site energy rectified percolation metric that transforms their interaction into a quantifiable descriptor.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Extend training to guest-loaded, distorted, and diffusion-transition configurations. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: MLIP route can transfer to MOFs if trained on flexible, guest-loaded, and charged configurations.

### 22. Orchestr.AI: A Unified Workflow for Training and Benchmarking of Machine-Learned Interatomic Potentials

- Date: `2026-11-10`
- Journal: arXiv (Cornell University)
- Link: https://arxiv.org/abs/2611.13898
- Tags: equivariant_ml, force_field, h2, high_throughput, interatomic_potential, transfer_learning, uncertainty
- Authors: Zain Ul Abideen, Mario Fernández-Pendás, Muhammad Usman, Camilo Rodríguez Quintero, Masuma Suleymanova
- Why it matters: Machine-learning force fields enable atomistic simulations at near-reference accuracy and substantially reduced computational cost, but their development remains fragmented across software frameworks with incompatible data formats, configuration schemes, dependencies, and execution procedures.
- Innovation: Machine-learning force fields enable atomistic simulations at near-reference accuracy and substantially reduced computational cost, but their development remains fragmented across software frameworks with incompatible data formats, configuration schemes, dependencies, and execution procedures.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 23. In the age of big data and AI: do we still need chemical bonds?

- Date: `2026-10-30`
- Journal: arXiv (Cornell University)
- Link: https://arxiv.org/abs/2611.00228
- Tags: equivariant_ml, gnn, h2, ml, review, separation, symbolic_regression, uncertainty
- Authors: Mohammed Al-Fahdi, Aakash Naik, Katharina Ueltzen, Luc Walterbos, Tom Demeyere
- Why it matters: We show that, through linear probing, Allegro and MACE embeddings recover bonding descriptors with (R^2 > 0.95), indicating that bonding emerges naturally from Allegro's and MACE's latent spaces.
- Innovation: We show that, through linear probing, Allegro and MACE embeddings recover bonding descriptors with (R^2 > 0.95), indicating that bonding emerges naturally from Allegro's and MACE's latent spaces.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 24. Capabilities and limitations of MACE interatomic potentials for Fe-Ni alloys: a systematic benchmark

- Date: `2026-11-12`
- Journal: Modelling and Simulation in Materials Science and Engineering
- Link: https://doi.org/10.1088/1361-651x/aec186
- Tags: alloy, dft, equivariant_ml, foundation_model, h2, high_throughput, interatomic_potential
- Authors: Kushal Ramakrishna, Mani Lokamani, Attila Cangi
- Why it matters: Abstract We present a systematic benchmark of MACE interatomic potentials for iron–nickel alloys, focusing on structural, elastic, and finite-temperature properties of chemically disordered body-centered-cubic (bcc) and face-centered-cubic (fcc) phases.
- Innovation: Abstract We present a systematic benchmark of MACE interatomic potentials for iron–nickel alloys, focusing on structural, elastic, and finite-temperature properties of chemically disordered body-centered-cubic (bcc) and face-centered-cubic (fcc) phases.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 25. A Charge-Consistent Long-Range Machine-Learned Interatomic Potential Compatible with Quantum Linear System Algorithms

- Date: `2026-11-12`
- Journal: Journal of Chemical Theory and Computation
- Link: https://doi.org/10.1021/acs.jctc.6c01621
- Tags: adsorption, dft, equivariant_ml, force_field, high_throughput, interatomic_potential, physics_informed, separation
- Authors: Da Bean Han, Hyun Woo Kim
- Why it matters: Abstract Charge equilibration in machine-learned interatomic potentials (MLIPs) requires repeatedly solving linear systems, providing a promising target for quantum linear-system algorithms (QLSAs).
- Innovation: Abstract Charge equilibration in machine-learned interatomic potentials (MLIPs) requires repeatedly solving linear systems, providing a promising target for quantum linear-system algorithms (QLSAs).
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 26. A Physically Consistent AI Framework for Predictive Design of Microfluidic Double Emulsions Toward Precision Liposome Fabrication

- Date: `2026-11-13`
- Journal: Small Methods
- Link: https://doi.org/10.1002/smtd.71198
- Tags: generative_model, h2, md, ml, priority_journal
- Authors: S. Morteza Mousavi, Milad Razbin, Robert A. Taylor, Ming Li
- Why it matters: Here, we present a physics-consistent, data-driven framework that combines artificial neural networks (ANNs) with genetic algorithms (GAs) to enable predictive inverse design and target-driven optimization of double-emulsion generation.
- Innovation: Here, we present a physics-consistent, data-driven framework that combines artificial neural networks (ANNs) with genetic algorithms (GAs) to enable predictive inverse design and target-driven optimization of double-emulsion generation.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 27. PaddleMaterials: An End-to-End Deep Learning Toolkit for Materials Science

- Date: `2026-11-02`
- Journal: arXiv (Cornell University)
- Link: https://arxiv.org/abs/2611.03154
- Tags: dft, interatomic_potential, ml
- Authors: Xuwei Liu, Zhimin Zhang, Xiaoguang Hu, Zhongwei Liu, Yuanhui Sun
- Why it matters: We present PaddleMaterials, an open-source framework integrating heterogeneous materials-learning tasks while preserving task-specific representations and scientific semantics.
- Innovation: We present PaddleMaterials, an open-source framework integrating heterogeneous materials-learning tasks while preserving task-specific representations and scientific semantics.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Extend training to guest-loaded, distorted, and diffusion-transition configurations. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: MLIP route can transfer to MOFs if trained on flexible, guest-loaded, and charged configurations.

### 28. Interpretable and transferable machine learning for solute segregation in γ-Fe grain boundaries

- Date: `2026-11-01`
- Journal: Materials & Design
- Link: https://doi.org/10.1016/j.matdes.2026.117423
- Tags: alloy, catalyst_descriptor, dft, high_throughput, ml, symbolic_regression
- Authors: Ho Lee, Kwang Hee Lee, Liang Qi, Sangtae Kim
- Why it matters: The model predicts broad, often bimodal solute-dependent spectra for 22 additional ab initio-relaxed grain boundaries and retains qualitative trends when applied to 39,695 sites in 11 classically generated structures within the sampled descriptor domain.
- Innovation: The model predicts broad, often bimodal solute-dependent spectra for 22 additional ab initio-relaxed grain boundaries and retains qualitative trends when applied to 39,695 sites in 11 classically generated structures within the sampled descriptor domain.
- Likely limitations: Descriptor transfer depends on whether the proposed active-site model remains physically faithful in MOF node or defect environments. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.

### 29. Defect‐Conditioned Machine Learning for Molecular Passivator Design in Stable Perovskite Solar Cells

- Date: `2026-11-13`
- Journal: Advanced Functional Materials
- Link: https://doi.org/10.1002/adfm.79647
- Tags: adsorption, h2, ml, perovskite, review, uncertainty
- Authors: Chengzhi Ruan, Haotian Luo, Zhengpei Cai, Lingchuang Liu, Abuzar Abduhappar
- Why it matters: ABSTRACT Dynamic defects, mobile ions, and evolving interfaces remain major obstacles to efficient and stable perovskite photovoltaics.
- Innovation: ABSTRACT Dynamic defects, mobile ions, and evolving interfaces remain major obstacles to efficient and stable perovskite photovoltaics.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 30. Lubricant Oil Degradation, Condition Monitoring, and Service Life Estimation: A Review

- Date: `2026-11-13`
- Journal: Journal of the American Oil Chemists Society
- Link: https://doi.org/10.1002/aocs.70179
- Tags: h2, high_throughput, ml, review, separation, uncertainty, water
- Authors: Laith Shatnawi, Niels Ockert, Sebastian Lenz, Patrick Harfmann, Markus Kley
- Why it matters: ABSTRACT Lubricant oil is often changed on fixed time schedules, even though its real condition depends on load, temperature, and contamination, so good oil is discarded in some cases and degraded oil stays in service in others, which adds cost and waste and raises the risk of gearbox and hydraulic system failures.
- Innovation: ABSTRACT Lubricant oil is often changed on fixed time schedules, even though its real condition depends on load, temperature, and contamination, so good oil is discarded in some cases and degraded oil stays in service in others, which adds cost and waste and raises the risk of gearbox and hydraulic system failures.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
