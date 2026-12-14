# Literature Update

- Generated: `2026-12-14T15:34:23`
- Profile: `materials_ml_transfer`
- Since: `2023-12-15`
- Papers retained: `30`

## Overview

Collected 30 deduplicated papers for profile `materials_ml_transfer`. This transfer profile keeps non-MOF ML papers when they carry a concrete method signal; 28 retained papers are outside direct MOF literature. 30 papers contain transferable method tags and 8 appear in priority journals or major venue families. 19 papers also carry explicit material-system tags, helping judge whether the chemistry is close enough to MOFs.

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

### 1. Molecular dynamics simulations of MXenes: interatomic potentials, predictive reliability, and machine-learning opportunities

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

### 2. AI-Driven and Theory-Guided Design of Perovskite Solar Cell Materials

- Date: `2026-12-11`
- Journal: Materials Futures
- Link: https://doi.org/10.1088/2752-5724/aecd9b
- Tags: active_learning, dft, foundation_model, h2, high_throughput, interatomic_potential, ml, multimodal, perovskite, review
- Authors: Zhirui Zhang, Zixuan Ni, Enbo Wen, Peng Song, Yikang Wei
- Why it matters: This review systematically summarizes recent progress in the application of density functional theory (DFT), high-throughput computing (HTC), machine learning (ML), and large language models (LLMs) in perovskite solar cell research, highlighting their respective roles in elucidating defect mechanisms, accelerating materials discovery, enabling inverse materials design, and facilitating literature mining and knowledge integration.
- Innovation: This review systematically summarizes recent progress in the application of density functional theory (DFT), high-throughput computing (HTC), machine learning (ML), and large language models (LLMs) in perovskite solar cell research, highlighting their respective roles in elucidating defect mechanisms, accelerating materials discovery, enabling inverse materials design, and facilitating literature mining and knowledge integration.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 3. Physics-Informed Multiobjective Bayesian Optimization for Discovering High-Entropy Alloy Catalysts for CO2-to-CO Reduction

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

### 4. A Survey of Generative Categories and Techniques in Multimodal Generative Models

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

### 5. A data-efficient machine-learning approach for modeling the photodynamics of all- trans hexatriene based on multireference configuration interaction calculations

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

### 6. Small-Data-Driven Design of Compositionally Complex Low-Melting-Point Alloys

- Date: `2026-12-11`
- Journal: AI for Science
- Link: https://doi.org/10.1088/3050-287x/aecd9e
- Tags: active_learning, alloy, h2, md, ml, physics_informed, review, transfer_learning
- Authors: Jianxiang Zhao, Junlei Tao, Yong Gang Yang, Y.H. Shang
- Why it matters: Conventional low-melting-point alloys, such as Sn-, Bi-and In-based alloys widely used in electronics packaging and thermal management, face fundamental limitations including brittle intermetallic compound formation, rapid atomic diffusion, and limited property tunability.
- Innovation: Conventional low-melting-point alloys, such as Sn-, Bi-and In-based alloys widely used in electronics packaging and thermal management, face fundamental limitations including brittle intermetallic compound formation, rapid atomic diffusion, and limited property tunability.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 7. Lightweight Transformer Autoencoders Efficiently Compress 3D Molecular Structures

- Date: `2026-12-10`
- Journal: arXiv
- Link: https://arxiv.org/abs/2612.17576
- Tags: crystal, equivariant_ml, generative_model, gnn, md, ml
- Authors: Alex Souza Carvalho, Alessandro Silva Nascimento
- Why it matters: Diffusion models have emerged as central pillars in structural biology and computational chemistry, underpinning state-of-the-art pipelines for \emph{de novo} 3D molecular design and structure-based generative modeling.
- Innovation: Diffusion models have emerged as central pillars in structural biology and computational chemistry, underpinning state-of-the-art pipelines for \emph{de novo} 3D molecular design and structure-based generative modeling.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 8. Data-Driven and Physics-Informed Tool Condition Monitoring Methods: A Comprehensive Review and Future Perspectives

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

### 9. Dynamic Ensembles of Phosphine-Stabilized Gold Nanoclusters

- Date: `2026-12-11`
- Journal: ACS Nano
- Link: https://doi.org/10.1021/acsnano.6c19834
- Tags: crystal, h2, interatomic_potential, md, priority_journal, separation
- Authors: Caitlin A. McCandler, Disha Sanwal, Jutta Rogal
- Why it matters: Atomically precise phosphine-stabilized gold nanoclusters are commonly characterized by single-crystal X-ray diffraction, yet the extent to which these static structures represent finite-temperature behavior remains unclear.
- Innovation: Atomically precise phosphine-stabilized gold nanoclusters are commonly characterized by single-crystal X-ray diffraction, yet the extent to which these static structures represent finite-temperature behavior remains unclear.
- Likely limitations: Abstract-level evidence is promising, but validation breadth is unclear without reading the full paper.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: MLIP route can transfer to MOFs if trained on flexible, guest-loaded, and charged configurations.

### 10. Toward property prediction of Mg-based alloys via MACETransformer model development

- Date: `2026-12-10`
- Journal: Modelling and Simulation in Materials Science and Engineering
- Link: https://doi.org/10.1088/1361-651x/aeccff
- Tags: alloy, dft, equivariant_ml, gnn, h2, high_throughput, ml, separation, transfer_learning
- Authors: Yuxin Cui, Tingpeng Tao, Xiguang Cai, Shuai Li, Minghua Chen
- Why it matters: High-throughput design of Mg-based alloys remains bottlenecked by existing machine-learning approaches, which struggle to simultaneously preserve elastic-tensor symmetry, capture long-range atomic interactions, and generalize across heterogeneous datasets.
- Innovation: High-throughput design of Mg-based alloys remains bottlenecked by existing machine-learning approaches, which struggle to simultaneously preserve elastic-tensor symmetry, capture long-range atomic interactions, and generalize across heterogeneous datasets.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 11. Generative-predictive models enable the discovery of topological materials

- Date: `2026-12-10`
- Journal: npj Computational Materials
- Link: https://doi.org/10.1038/s41524-026-02407-0
- Tags: crystal, dft, generative_model, md, priority_journal, self_supervised, transfer_learning
- Authors: Luis Brocai, Thomas D. Kühne, Andreas Knüpfer, Hossein Mirhosseini
- Why it matters: We present a unified generative-predictive framework for the discovery of topological materials, in which the same pretrained generative representation is reused for both topology-conditioned sampling and transfer-learned predictive filtering.
- Innovation: We present a unified generative-predictive framework for the discovery of topological materials, in which the same pretrained generative representation is reused for both topology-conditioned sampling and transfer-learned predictive filtering.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 12. High-order tensor neural network for iteration-free structure relaxation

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

### 13. Unlocking a ternary sulfide superionic conductor with liquid-like dynamics via machine learning interatomic potential enabled structure search and phase diagram construction

- Date: `2026-12-10`
- Journal: Chemical Science
- Link: https://doi.org/10.1039/d6sc07094a
- Tags: battery, crystal, dft, electrolyte, h2, interatomic_potential, md, ml, priority_journal
- Authors: Chaohong Guan, Yucheng Fu, Zhan Yu, Renyu Cai, Hong Zhu
- Why it matters: Discovering advanced solid-state electrolytes (SSEs) with high ionic conductivity is central to the development of safe and high-energy-density all-solid-state batteries.
- Innovation: Discovering advanced solid-state electrolytes (SSEs) with high ionic conductivity is central to the development of safe and high-energy-density all-solid-state batteries.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Extend training to guest-loaded, distorted, and diffusion-transition configurations. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: MLIP route can transfer to MOFs if trained on flexible, guest-loaded, and charged configurations.

### 14. Rational design and activity origin analysis of high-entropy perovskite oxides for the oxygen evolution reaction via an integrated strategy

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

### 15. Strain-dependent wetting of graphene

- Date: `2026-12-09`
- Journal: Chemical Science
- Link: https://doi.org/10.1039/d6sc05377g
- Tags: dft, h2, interatomic_potential, ml, priority_journal, two_d_material, water
- Authors: Darren Wayne Lim, Xavier R. Advincula, William C. Witt, Angelos Michaelides, Fabian L. Thiemann
- Why it matters: Here, we use a machine learning potential with ab initio accuracy to provide an atomistic first-principles prediction for this unsolved problem, finding a weakly hydrophilic contact angle of 72.1 ± 1.5°.
- Innovation: Here, we use a machine learning potential with ab initio accuracy to provide an atomistic first-principles prediction for this unsolved problem, finding a weakly hydrophilic contact angle of 72.1 ± 1.5°.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Extend training to guest-loaded, distorted, and diffusion-transition configurations. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: MLIP route can transfer to MOFs if trained on flexible, guest-loaded, and charged configurations.

### 16. Descriptors for High‐Entropy Electrocatalysis: Linking Mechanisms to Inverse Design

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

### 17. Fabrication of hydrogen-bonded organic framework material-based luminescent devices for smart responsive sensing applications

- Date: `2027-01-01`
- Journal: Chemical Science
- Link: https://doi.org/10.1039/d6sc07271b
- Tags: crystal, h2, multimodal, polymer, porous_material, priority_journal, review, uncertainty, water
- Authors: Alituniguli Maimaiti, Bing Yan
- Why it matters: Hydrogen-bonded organic frameworks (HOFs) provide a distinctive platform for luminescent device development because their organic building blocks can combine molecular recognition, ordered porosity and photophysical activity within reversibly assembled crystalline networks.
- Innovation: Hydrogen-bonded organic frameworks (HOFs) provide a distinctive platform for luminescent device development because their organic building blocks can combine molecular recognition, ordered porosity and photophysical activity within reversibly assembled crystalline networks.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 18. Concerted, Facile CO2 Hydrogenation in Ni-MOF-74 Revealed by Machine Learning Interatomic Potential-Based Enhanced Sampling Simulations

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

### 19. Graph Neural Network Predictions of Carbon 1s Binding Energies with Near-Experimental Accuracy

- Date: `2026-12-10`
- Journal: The Journal of Physical Chemistry A
- Link: https://doi.org/10.1021/acs.jpca.6c05205
- Tags: dft, equivariant_ml, gnn, h2, high_throughput, ml
- Authors: Adam E. A. Fouda, Joshua Zhou, Rodrigo Ferreira, Patrick Phillips, Valay Agarawal
- Why it matters: Here, we present a graph neural network model for predicting carbon 1s core-electron binding energies in organic molecules.
- Innovation: Here, we present a graph neural network model for predicting carbon 1s core-electron binding energies in organic molecules.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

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

### 21. A critical review of neural network methods for aero-engine performance prediction

- Date: `2026-12-11`
- Journal: The Aeronautical Journal
- Link: https://doi.org/10.1017/aer.2026.10289
- Tags: h2, ml, review, transfer_learning, uncertainty
- Authors: Michail K. Psaropoulos, Charilaos C. Kakoulidis, Vasilis G. Gkoutzamanis, Panagiotis Giannakakis, Anestis I. Kalfas
- Why it matters: This work constitutes a critical review of recent neural network applications for predicting aero-engine performance variables under both steady-state and transient operating conditions.
- Innovation: This work constitutes a critical review of recent neural network applications for predicting aero-engine performance variables under both steady-state and transient operating conditions.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 22. Exploring Phenytoin Cocrystal Landscapes through Machine Learning-Assisted Crystal Structure Prediction

- Date: `2026-12-10`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15013717/v1
- Tags: crystal, equivariant_ml, h2, interatomic_potential, ml, review
- Authors: Faezeh Bahrami, N. M. Chtchelkatchev, Artem R. Oganov, Mehdi S. Vaez Allaei, Carlo Nervi
- Why it matters: Cocrystallization can improve the physicochemical properties of active pharmaceutical ingredients (APIs).
- Innovation: Cocrystallization can improve the physicochemical properties of active pharmaceutical ingredients (APIs).
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 23. From prediction to validated design: machine learning for metallic materials

- Date: `2026-12-07`
- Journal: Journal of Materials Informatics
- Link: https://doi.org/10.20517/jmi.2026.89
- Tags: force_field, generative_model, h2, ml, review, uncertainty
- Authors: Xiaobing Hu, Wen Wang, Kuaishe Wang, Jincheng Wang
- Why it matters: Descriptor-based models, deep-learning approaches, and language-model-supported workflows are assessed according to the questions they address, the physical context they preserve, and the evidence supporting their use.
- Innovation: Descriptor-based models, deep-learning approaches, and language-model-supported workflows are assessed according to the questions they address, the physical context they preserve, and the evidence supporting their use.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 24. Machine Learning Hamiltonians for Topological Surface State Prediction and Visualization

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

### 25. Artificial intelligence and machine learning for integrated modeling and uncertainty quantification for the Habitable Worlds Observatory

- Date: `2026-12-12`
- Journal: RAS Techniques and Instruments
- Link: https://doi.org/10.1093/rasti/rzag105
- Tags: h2, ml, physics_informed, surrogate_model, uncertainty
- Authors: Giuseppe Cataldo, Abigail Azari, Bruce Dean, Aquib Moin, Umaa Rebbapragada
- Why it matters: The design and development of large-scale space telescopes, such as the envisioned Habitable Worlds Observatory, face significant challenges related to computational cost and model complexity, which make effective integrated modeling and uncertainty quantification particularly difficult.
- Innovation: The design and development of large-scale space telescopes, such as the envisioned Habitable Worlds Observatory, face significant challenges related to computational cost and model complexity, which make effective integrated modeling and uncertainty quantification particularly difficult.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 26. Unified Anharmonic Thermal Transport and Electronic Band-Gap Screening Across Inorganic Semiconductors

- Date: `2026-12-10`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15013733/v1
- Tags: crystal, dft, equivariant_ml, h2, high_throughput, interatomic_potential, surrogate_model
- Authors: Joseph Corey
- Why it matters: Here we unify multi-fidelity band gaps (experimental, HSE06, TB-mBJ), Voigt elasticity, epitaxial strain engineering, quantum x-ray atomic displacement parameters (Biso), and exact two-channel Wigner thermal transport (κL = κP + κC) within a single equivariant interatomic potential.
- Innovation: Here we unify multi-fidelity band gaps (experimental, HSE06, TB-mBJ), Voigt elasticity, epitaxial strain engineering, quantum x-ray atomic displacement parameters (Biso), and exact two-channel Wigner thermal transport (κL = κP + κC) within a single equivariant interatomic potential.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Electronic-structure trends may be stronger than finite-temperature dynamics, solvent, or kinetics.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 27. New insight to large deformation analysis of hyperelastic solids with a coupled ANN-SR method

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

### 28. False Metallization in Short-Ranged Machine Learned Interatomic Potentials

- Date: `2026-12-09`
- Journal: PRX Intelligence
- Link: https://doi.org/10.1103/1k6f-cltn
- Tags: h2, interatomic_potential, physics_informed, separation, water
- Authors: Isaac J. Parker, Mandy Hoffmann, William J. Baldwin, Shuang Han, Srishti Gupta
- Why it matters: Machine learned interatomic potentials (MLIPs) have enabled atomistic simulations with accuracy for a fraction of the computational cost.
- Innovation: Machine learned interatomic potentials (MLIPs) have enabled atomistic simulations with accuracy for a fraction of the computational cost.
- Likely limitations: Abstract-level evidence is promising, but validation breadth is unclear without reading the full paper.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: MLIP route can transfer to MOFs if trained on flexible, guest-loaded, and charged configurations.

### 29. Evaluating foundational machine learning interatomic potentials on solid-state surface thermodynamics

- Date: `2026-12-10`
- Journal: arXiv
- Link: https://arxiv.org/abs/2612.17754
- Tags: dft, equivariant_ml, h2, high_throughput, interatomic_potential, md, ml, oxide
- Authors: Kyle Noordhoek, Christopher Akiki, Armand J. Lannerd, Christopher J. Bartel
- Why it matters: The development of foundation potentials (FPs) has accelerated high-throughput materials design and discovery by providing near-DFT accuracy at orders of magnitude lower computational cost.
- Innovation: The development of foundation potentials (FPs) has accelerated high-throughput materials design and discovery by providing near-DFT accuracy at orders of magnitude lower computational cost.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 30. Metal–organic framework–cellulose nanocrystal hybrids for photocatalytic CO 2 reduction: prospects for multiscale design, AI-driven optimization, reactor integration, and sustainability

- Date: `2027-01-01`
- Journal: RSC Advances
- Link: https://doi.org/10.1039/d6ra10573d
- Tags: catalysis, co2, crystal, h2, high_throughput, mof, photocatalysis, physics_informed, review, separation
- Authors: Rakibul Hasan Rafi, Neshat Jahan Prova, Md Ibrahim Shekh, Musfekur Rahman Dihan, Faruk Mozumder Mahin
- Why it matters: Metal-organic frameworks (MOFs) are promising photocatalysts for CO2 reduction, but their powders agglomerate and are hard to recover in liquid-phase photoreactors, and cause high pressure drops in gas-flow reactors.
- Innovation: Metal-organic frameworks (MOFs) are promising photocatalysts for CO2 reduction, but their powders agglomerate and are hard to recover in liquid-phase photoreactors, and cause high pressure drops in gas-flow reactors.
- Likely limitations: Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility. Catalytic conclusions are likely thermodynamics-heavy unless kinetics or explicit environment are included.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.
