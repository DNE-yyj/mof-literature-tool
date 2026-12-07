# Literature Update

- Generated: `2026-12-07T09:46:13`
- Profile: `materials_ml_transfer`
- Since: `2023-12-08`
- Papers retained: `30`

## Overview

Collected 30 deduplicated papers for profile `materials_ml_transfer`. This transfer profile keeps non-MOF ML papers when they carry a concrete method signal; 27 retained papers are outside direct MOF literature. 30 papers contain transferable method tags and 8 appear in priority journals or major venue families. 19 papers also carry explicit material-system tags, helping judge whether the chemistry is close enough to MOFs.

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

### 2. A Survey of Generative Categories and Techniques in Multimodal Generative Models

- Date: `2027-01-01`
- Journal: Computers, materials & continua/Computers, materials & continua (Print)
- Link: https://doi.org/10.32604/cmc.2026.091637
- Tags: generative_model, h2, multimodal, review, self_supervised
- Authors: Longzhen Han, Awes Mubarak, Almas Baimagambetov, Nikolaos Polatidis, Thar Baker
- Why it matters: Multimodal generative models (MGMs) have rapidly expanded beyond text generation to encompass images, music, video, human motion, and 3D objects.
- Innovation: Multimodal generative models (MGMs) have rapidly expanded beyond text generation to encompass images, music, video, human motion, and 3D objects.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 3. Generative Discovery of 3D Lieb‐Lattice Fluorides and Highly Birefringent Crystals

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

### 4. Anharmonic Lattice Free Energies of Molecular Crystals from Normalizing Flows and Fine-Tuned Machine Learning Interatomic Potentials

- Date: `2026-12-03`
- Journal: arXiv
- Link: https://arxiv.org/abs/2612.05888
- Tags: crystal, dft, equivariant_ml, force_field, foundation_model, h2, interatomic_potential, md, ml
- Authors: Harveen Kaur, Edgar Olehnovics, Venkat Kapil, Matteo Salvalaglio
- Why it matters: Predicting thermodynamic stability of molecular crystals requires accurate free energy calculations where both the energetic and entropic contributions are estimated from first-principles-derived anharmonic potential energy surfaces.
- Innovation: Predicting thermodynamic stability of molecular crystals requires accurate free energy calculations where both the energetic and entropic contributions are estimated from first-principles-derived anharmonic potential energy surfaces.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 5. A general framework for modelling realistic protein evolution in time

- Date: `2026-12-02`
- Journal: Nature
- Link: https://doi.org/10.1038/s41586-026-11370-1
- Tags: generative_model, h2, md, ml, priority_journal
- Authors: Antoine Koehl, Sebastian Prillo, Yufan Cao, Matthew Liu, Junhao Xiong
- Why it matters: Here we introduce PEINT (protein evolution in time)-a flexible and generalizable deep learning framework for modelling how the entire protein sequence evolves over time while incorporating complex interactions between sites.
- Innovation: Here we introduce PEINT (protein evolution in time)-a flexible and generalizable deep learning framework for modelling how the entire protein sequence evolves over time while incorporating complex interactions between sites.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 6. A data-efficient machine-learning approach for modeling the photodynamics of all- trans hexatriene based on multireference configuration interaction calculations

- Date: `2027-01-01`
- Journal: Faraday Discussions
- Link: https://doi.org/10.1039/d6fd00061d
- Tags: active_learning, h2, interatomic_potential, md, ml, uncertainty
- Authors: Luan G. F. dos Santos, Julio C. V. Chagas, Mikołaj Martyka, Pavlo O. Dral, Mario Barbatti
- Why it matters: Accurate simulations of excited-state photodynamics of polyenes remain challenging due to the high computational cost of multireference electronic-structure methods required to describe the coexistence of ionic and covalent states.
- Innovation: Accurate simulations of excited-state photodynamics of polyenes remain challenging due to the high computational cost of multireference electronic-structure methods required to describe the coexistence of ionic and covalent states.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 7. Bridging Physics and AI: Data Science, Machine Learning, and Computational Modelling

- Date: `2026-11-25`
- Journal: CRC Press eBooks
- Link: https://doi.org/10.1201/9781003671046
- Tags: generative_model, h2, md, ml, physics_informed, uncertainty
- Authors: Ijaz A. Rauf
- Why it matters: A unifying framework for understanding how physics and artificial intelligence converge to drive the future of scientific discovery.
- Innovation: A unifying framework for understanding how physics and artificial intelligence converge to drive the future of scientific discovery.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 8. Data-driven thermal and mechanical modeling of defective covalent organic frameworks

- Date: `2026-12-02`
- Journal: npj Computational Materials
- Link: https://doi.org/10.1038/s41524-026-02395-1
- Tags: cof, equivariant_ml, h2, high_throughput, interatomic_potential, ml, priority_journal, two_d_material
- Authors: Aleksander Szewczyk, Leonardo Medrano Sandonas, David Bodesheim, Bohayra Mortazavi, Gianaurelio Cuniberti
- Why it matters: To enable efficient large-scale simulations with quantum accuracy, we introduced the QCOF models ("Quantum COF"), machine learning interatomic potentials (MLIPs) developed by tuning the MACE architecture on non-equilibrium COF conformations generated from electronic structure calculations.
- Innovation: To enable efficient large-scale simulations with quantum accuracy, we introduced the QCOF models ("Quantum COF"), machine learning interatomic potentials (MLIPs) developed by tuning the MACE architecture on non-equilibrium COF conformations generated from electronic structure calculations.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Method is transferable to MOFs if metal-node electrostatics and coordination chemistry are added.

### 9. Data-Driven and Physics-Informed Tool Condition Monitoring Methods: A Comprehensive Review and Future Perspectives

- Date: `2026-12-01`
- Journal: Chinese Journal of Mechanical Engineering
- Link: https://doi.org/10.1016/j.cjme.2026.100453
- Tags: foundation_model, h2, ml, multimodal, physics_informed, review, uncertainty
- Authors: Yanping Zhang, Xiaozheng Li, Dongfeng Yuan, Dongyang Li
- Why it matters: Tool condition monitoring (TCM) is a key enabling technology for intelligent manufacturing and advanced machining, playing an essential role in ensuring machining quality, improving production efficiency, and maintaining operational safety.
- Innovation: Tool condition monitoring (TCM) is a key enabling technology for intelligent manufacturing and advanced machining, playing an essential role in ensuring machining quality, improving production efficiency, and maintaining operational safety.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 10. Fine-tuning-free diffusion model with adaptive constraint guidance for inorganic crystal structure generation

- Date: `2026-12-04`
- Journal: Computational Science and Engineering
- Link: https://doi.org/10.1007/s44207-026-00021-y
- Tags: crystal, generative_model, gnn, h2, high_throughput, md, ml, transfer_learning
- Authors: Auguste De Lambilly, Vladimir S. Baturin, David Portehault, G. Lambard, Nataliya Sokolovska
- Why it matters: We present a computational framework that integrates adaptive constraint guidance into a pre-trained crystal diffusion model, enabling the generation of candidate structures that satisfy targeted structural and chemical requirements without model retraining.
- Innovation: We present a computational framework that integrates adaptive constraint guidance into a pre-trained crystal diffusion model, enabling the generation of candidate structures that satisfy targeted structural and chemical requirements without model retraining.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 11. Collective Hot Spots in Plasmonic Nanoparticle Assemblies: Design Principles, Applications, and Inverse Design

- Date: `2026-12-03`
- Journal: Advanced Materials
- Link: https://doi.org/10.1002/adma.75931
- Tags: catalysis, generative_model, h2, ml, photocatalysis, physics_informed, priority_journal, review
- Authors: Dong‐In Shin, Jeongwon Kim, Seong‐Gyun Im, Seok Joon Kwon
- Why it matters: Finally, we discuss how data-driven and physics-informed modeling may bridge structural descriptors, collective near fields, decay-pathway-specific energy partition, and experimental observables.
- Innovation: Finally, we discuss how data-driven and physics-informed modeling may bridge structural descriptors, collective near fields, decay-pathway-specific energy partition, and experimental observables.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 12. Machine Learning-Assisted Modeling of Two-Dimensional Semiconductor Devices

- Date: `2026-12-02`
- Journal: Journal of Electrical Engineering and Automation
- Link: https://doi.org/10.36548/jeea.2026.4.006
- Tags: dft, high_throughput, ml, physics_informed, review, surrogate_model, two_d_material, uncertainty
- Authors: Rahimunnisa K.
- Why it matters: Two-dimensional (2D) semiconductors such as MoS2 and WSe2 have received widespread research attention due to their potential applications in future electronic and optoelectronic devices.
- Innovation: Two-dimensional (2D) semiconductors such as MoS2 and WSe2 have received widespread research attention due to their potential applications in future electronic and optoelectronic devices.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 13. Physics-informed generative inverse design of stable vanadium oxide crystals with first-principles validation

- Date: `2026-12-01`
- Journal: Discover Materials
- Link: https://doi.org/10.1007/s43939-026-01117-0
- Tags: crystal, dft, electrocatalysis, generative_model, h2, high_throughput, oxide, physics_informed, uncertainty
- Authors: Danial Ebrahimzadeh, Safura Sharifi, Yaser Banad
- Why it matters: Vanadium oxides are a compositionally rich family of functional transition-metal oxides with diverse electronic, optical, thermochromic, electrochemical, and structural behaviors.
- Innovation: Vanadium oxides are a compositionally rich family of functional transition-metal oxides with diverse electronic, optical, thermochromic, electrochemical, and structural behaviors.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 14. Machine learning surrogate modeling and uncertainty quantification for the torsional capacity of RC beams strengthened with CFRP sheets

- Date: `2026-11-30`
- Journal: Frontiers in Built Environment
- Link: https://doi.org/10.3389/fbuil.2026.2012697
- Tags: active_learning, high_throughput, ml, polymer, separation, surrogate_model, uncertainty
- Authors: Nguyen-Vu Luat, Mai Suong T.-Nguyen, Vinh Sang Nguyen, Kihak Lee
- Why it matters: Evaluating the ultimate torsional capacity of reinforced concrete (RC) beams strengthened with externally bonded carbon fiber-reinforced polymer (CFRP) sheets via the modified softened membrane model for torsion (MSMMT-FRP) requires iterative root-finding of coupled equilibrium, strain-compatibility, and biaxial concrete softening equations.
- Innovation: Evaluating the ultimate torsional capacity of reinforced concrete (RC) beams strengthened with externally bonded carbon fiber-reinforced polymer (CFRP) sheets via the modified softened membrane model for torsion (MSMMT-FRP) requires iterative root-finding of coupled equilibrium, strain-compatibility, and biaxial concrete softening equations.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 15. Descriptors for High‐Entropy Electrocatalysis: Linking Mechanisms to Inverse Design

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

### 16. Predictive Modelling of Electronic Materials: A Review of Deep Learning Techniques in Computer Engineering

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

### 17. Closed-Loop Crystal Layer Writing of Atomically Thin Semiconductor

- Date: `2026-12-01`
- Journal: ACS Nano
- Link: https://doi.org/10.1021/acsnano.6c13090
- Tags: active_learning, catalysis, crystal, h2, md, physics_informed, priority_journal, two_d_material
- Authors: Jinfeng Yang, Ryo Mizuta, Ye Fan, Hao Yu, Greg Chu
- Why it matters: Here, we introduce a fundamentally different, deconstructed micro-CVD platform based on modular, robotically actuated capillary injectors (CIs).
- Innovation: Here, we introduce a fundamentally different, deconstructed micro-CVD platform based on modular, robotically actuated capillary injectors (CIs).
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 18. Scalable Prediction of Complex Surface Reconstructions under Reaction Conditions via Variable-Lattice Harmony-Search-Based Global Optimization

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

### 19. Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms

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

### 20. Foundational potentials for molecules and materials: a game changer in atomistic simulations?

- Date: `2026-12-01`
- Journal: AI for Science
- Link: https://doi.org/10.1088/3050-287x/aec468
- Tags: dft, foundation_model, interatomic_potential, ml, review
- Authors: Tsz Wai Ko, Varinia Bernales, Alan Aspuru-Guzik
- Why it matters: Machine learning interatomic potentials (MLIPs) have emerged as powerful tools for large-scale atomistic simulations, often reproducing their underlying ab initio references at a fraction of the computational cost within well-represented domains.
- Innovation: Machine learning interatomic potentials (MLIPs) have emerged as powerful tools for large-scale atomistic simulations, often reproducing their underlying ab initio references at a fraction of the computational cost within well-represented domains.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 21. Polymer innovation in the age of AI

- Date: `2026-12-02`
- Journal: MRS Bulletin
- Link: https://doi.org/10.1557/s43577-026-01221-9
- Tags: force_field, generative_model, ml, polymer, review, uncertainty
- Authors: Rampi Ramprasad, Ying Li
- Why it matters: AI and machine learning are increasingly enabling data-driven polymer discovery, design, and deployment.
- Innovation: AI and machine learning are increasingly enabling data-driven polymer discovery, design, and deployment.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 22. Machine Learning Hamiltonians for Topological Surface State Prediction and Visualization

- Date: `2026-12-27`
- Journal: International Journal of Advanced AI Applications
- Link: http://www.dawnclarity.press/index.php/ijaaa/article/view/215
- Tags: equivariant_ml, gnn, h2, interatomic_potential, ml, review
- Authors: Zhaoyu Zhu, Han Sun, Zean Wang
- Why it matters: Machine learning models of electronic Hamiltonians provide a route to accelerating the analysis of topological materials while retaining access to wavefunctions and boundary spectra.
- Innovation: Machine learning models of electronic Hamiltonians provide a route to accelerating the analysis of topological materials while retaining access to wavefunctions and boundary spectra.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 23. Autonomous epitaxial atomic-layer synthesis via real-time computer vision of electron diffraction

- Date: `2026-12-04`
- Journal: Science Advances
- Link: https://doi.org/10.1126/sciadv.aeh2935
- Tags: active_learning, crystal, h2, image_analysis, oxide, priority_journal
- Authors: Haotong Liang, Yunlong Sun, Ryan Paxson, Chih‐Yu Lee, Alex Thomas Hall
- Why it matters: Here, we demonstrate real-time closed-loop autonomous navigation of a multidimensional synthesis parameter space for fabricating phase-pure epitaxial films of a metastable functional oxide phase using pulsed laser deposition.
- Innovation: Here, we demonstrate real-time closed-loop autonomous navigation of a multidimensional synthesis parameter space for fabricating phase-pure epitaxial films of a metastable functional oxide phase using pulsed laser deposition.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Map the method onto MOF structure images, spectra, isotherm curves, or generated-structure consistency checks. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Distant-domain method can be useful if it maps to a concrete MOF object such as structure images, spectra, isotherms, pore maps, or multimodal consistency checks.

### 24. New insight to large deformation analysis of hyperelastic solids with a coupled ANN-SR method

- Date: `2026-12-01`
- Journal: Journal of Engineering Research
- Link: https://doi.org/10.1016/j.jer.2026.11.061
- Tags: h2, ml, physics_informed, separation, surrogate_model, symbolic_regression
- Authors: Nasser Firouzi, Karen C. Chou, M. Iqbal Khan
- Why it matters: In this work, a hybrid approach of artificially augmenting data using an Artificial Neural Networks (ANN) combined with physics-informed symbolic regression (SR) is applied to solve for the identification of hyperelastic material constitutive models.
- Innovation: In this work, a hybrid approach of artificially augmenting data using an Artificial Neural Networks (ANN) combined with physics-informed symbolic regression (SR) is applied to solve for the identification of hyperelastic material constitutive models.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Potentially useful as a neighboring-method reference.

### 25. Molecular Knowledge Representations in the Era of Artificial Intelligence

- Date: `2026-11-29`
- Journal: Chemical Reviews
- Link: https://doi.org/10.1021/acs.chemrev.6c00450
- Tags: foundation_model, review, uncertainty
- Authors: Zijian Zhang, Jiaru Bai, Yuma Nakamura, Andrew Wang, Shi Xuan Leong
- Why it matters: Molecules are quantum-mechanical objects, whose exact description is intractable.
- Innovation: Molecules are quantum-mechanical objects, whose exact description is intractable.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 26. Strain-dependent ionic transport in Li 3 YCl 6 solid electrolytes

- Date: `2026-12-01`
- Journal: Physical Review Materials
- Link: https://doi.org/10.1103/zdtx-fvdl
- Tags: battery, dft, electrocatalysis, electrolyte, h2, interatomic_potential, md, ml, uncertainty
- Authors: Wei-Fan Huang, Jin Dai, Jiahui Pan, Mingjian Wen
- Why it matters: Solid-state batteries require electrolytes that sustain high ionic conductivity under the mechanical environment of a functioning cell.
- Innovation: Solid-state batteries require electrolytes that sustain high ionic conductivity under the mechanical environment of a functioning cell.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 27. Accelerated prediction of dielectric functions for solar cell materials with graph neural networks

- Date: `2026-12-02`
- Journal: Scientific Reports
- Link: https://doi.org/10.1038/s41598-026-82190-6
- Tags: crystal, dft, gnn, h2, high_throughput, ml, perovskite
- Authors: Caden Ginter, Kamal Kumar Choudhary, Subhasish Mandal
- Why it matters: Here, we develop Atomistic Line Graph Neural Network models that predict frequency-dependent dielectric functions, as well as direct and indirect band gaps, directly from crystal structures.
- Innovation: Here, we develop Atomistic Line Graph Neural Network models that predict frequency-dependent dielectric functions, as well as direct and indirect band gaps, directly from crystal structures.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 28. Adaptive sensing beyond nonadaptive information limits: End-to-end codesign of geometry, policy, and inference

- Date: `2026-12-04`
- Journal: Physical Review Research
- Link: https://doi.org/10.1103/89c7-61d3
- Tags: foundation_model, generative_model, h2, high_throughput, separation, uncertainty
- Authors: Alireza Keshvari, William Tuxbury, Zin Lin
- Why it matters: Inverse design has transformed vast physical parameter spaces into a substrate for emergent functionality, raising the tantalizing prospect of migrating intelligence from the digital domain into the physical world itself.
- Innovation: Inverse design has transformed vast physical parameter spaces into a substrate for emergent functionality, raising the tantalizing prospect of migrating intelligence from the digital domain into the physical world itself.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 29. Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials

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

### 30. ChemEGAT: A Graph Attention Network for Molecular Property Prediction

- Date: `2026-12-04`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15013329/v1
- Tags: gnn, h2, high_throughput, ml, uncertainty
- Authors: Sai Mahit Vaddadi, Bryan V. Piguave, Aakarsh Misra, Brett M. Savoie
- Why it matters: Graph neural networks (GNNs) have emerged as powerful tools for molecular property prediction, yet their performance depends heavily on dataset size, architecture, and training strategy.
- Innovation: Graph neural networks (GNNs) have emerged as powerful tools for molecular property prediction, yet their performance depends heavily on dataset size, architecture, and training strategy.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
