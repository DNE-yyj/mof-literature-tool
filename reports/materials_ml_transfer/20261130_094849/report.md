# Literature Update

- Generated: `2026-11-30T09:48:49`
- Profile: `materials_ml_transfer`
- Since: `2023-12-01`
- Papers retained: `30`

## Overview

Collected 30 deduplicated papers for profile `materials_ml_transfer`. This transfer profile keeps non-MOF ML papers when they carry a concrete method signal; 27 retained papers are outside direct MOF literature. 30 papers contain transferable method tags and 9 appear in priority journals or major venue families. 17 papers also carry explicit material-system tags, helping judge whether the chemistry is close enough to MOFs.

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

### 1. LeMat-GenBench: a unified evaluation framework for crystal generative models

- Date: `2026-11-28`
- Journal: npj Computational Materials
- Link: https://doi.org/10.1038/s41524-026-02342-0
- Tags: crystal, generative_model, h2, high_throughput, ml, priority_journal
- Authors: Siddharth Betala, Samuel P. Gleason, Ali Ramlaoui, Andy Xu, Georgia Channing
- Why it matters: In this work, we introduce LeMat-GenBench, a unified benchmark for generative models of crystalline materials, supported by a set of evaluation metrics designed to better inform model development and downstream applications.
- Innovation: In this work, we introduce LeMat-GenBench, a unified benchmark for generative models of crystalline materials, supported by a set of evaluation metrics designed to better inform model development and downstream applications.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 2. Accelerating inverse materials design using generative diffusion models with reinforcement learning

- Date: `2026-11-26`
- Journal: Nature Machine Intelligence
- Link: https://doi.org/10.1038/s42256-026-01334-5
- Tags: crystal, equivariant_ml, generative_model, h2, md, priority_journal
- Authors: Junwu Chen, Jeff Guo, Edvin Fako, Philippe Schwaller
- Why it matters: Here we present MatInvent, a general and efficient reinforcement learning workflow that optimizes diffusion models for goal-directed crystal generation.
- Innovation: Here we present MatInvent, a general and efficient reinforcement learning workflow that optimizes diffusion models for goal-directed crystal generation.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 3. Generating proteins with computationally predicted functions and multiple states via multimodal diffusion

- Date: `2026-11-27`
- Journal: Nature Machine Intelligence
- Link: https://doi.org/10.1038/s42256-026-01329-2
- Tags: generative_model, h2, md, ml, multimodal, priority_journal
- Authors: Bowen Jing, Anna Sappington, Mihir Bafna, Ravi Shah, Adrina Tang
- Why it matters: Here we present protein diffusion transformer (ProDiT), a multimodal diffusion model that unifies sequence and structure modelling paradigms to enable the generation of proteins with computationally predicted functions at scale.
- Innovation: Here we present protein diffusion transformer (ProDiT), a multimodal diffusion model that unifies sequence and structure modelling paradigms to enable the generation of proteins with computationally predicted functions at scale.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 4. LitMOF: An LLM Multi-Agent for Literature-Validated Metal-Organic Frameworks Database Correction and Expansion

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

### 5. ARTIFICIAL INTELLIGENCE IN PHARMACEUTICAL FORMULATION DEVELOPMENT: FROM TRIAL-AND-ERROR TO PREDICTIVE AND AUTONOMOUS FORMULATION DESIGN

- Date: `2026-11-23`
- Journal: International Journal of Drug Delivery Technology
- Link: https://doi.org/10.25258/ijddt.16.88s.156
- Tags: active_learning, equivariant_ml, h2, ml, reaction_dataset, review, uncertainty
- Authors: YUSUF RAZA, SHEFALI ARORA, PRIYA ROY, MD. RABBAN ALAM, MANISH KUMAR
- Why it matters: These methods can bring together formulation composition, API descriptors, excipient characteristics, process variables, and analytical outcomes to predict CQAs such as dissolution, particle size, viscosity, stability, drug release, encapsulation efficiency, and manufacturability.
- Innovation: These methods can bring together formulation composition, API descriptors, excipient characteristics, process variables, and analytical outcomes to predict CQAs such as dissolution, particle size, viscosity, stability, drug release, encapsulation efficiency, and manufacturability.
- Likely limitations: Catalyst generality inferred from sparse historical reaction data can still reflect reporting bias and needs targeted validation. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.

### 6. A Survey of Generative Categories and Techniques in Multimodal Generative Models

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

### 7. A conceptual framework for evaluating neural networks as instruments of scientific discovery

- Date: `2026-11-17`
- Journal: Discover Informatics
- Link: https://doi.org/10.1007/s44564-026-00038-7
- Tags: equivariant_ml, foundation_model, h2, ml, physics_informed, review, uncertainty
- Authors: Igor Garcia-Atutxa, Francisca Villanueva‐Flores
- Why it matters: Its primary use is qualitative, claim-centered appraisal; optional ordinal descriptors summarize the reported evidence without producing an overall ranking.
- Innovation: Its primary use is qualitative, claim-centered appraisal; optional ordinal descriptors summarize the reported evidence without producing an overall ranking.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 8. SCO-Hyper-Meta-Double-GroupNN: A Double-Group SU(2) Hyper-/Meta-Graph Neural Network for Cooperative Spin-Crossover Potential Energy Surfaces

- Date: `2026-11-25`
- Journal: arXiv
- Link: https://arxiv.org/abs/2611.34547
- Tags: crystal, dft, equivariant_ml, gnn, h2, high_throughput, interatomic_potential, md, ml
- Authors: Rong Fu, Tianhao Su, Shunbo Hu, Musen Li
- Why it matters: We introduce SCO-Hyper-Meta-Double-GroupNN, a geometry-only architecture combining a pretrained O(3)-equivariant backbone with SU(2) spinor Hamiltonians and cooperative hyper-/meta-graph interactions.
- Innovation: We introduce SCO-Hyper-Meta-Double-GroupNN, a geometry-only architecture combining a pretrained O(3)-equivariant backbone with SU(2) spinor Hamiltonians and cooperative hyper-/meta-graph interactions.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 9. Toward computationally guided ATRP for energy materials: an evidence-graded parameter–structure–function framework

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

### 10. A data-efficient machine-learning approach for modeling the photodynamics of all- trans hexatriene based on multireference configuration interaction calculations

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

### 11. Bridging Physics and AI: Data Science, Machine Learning, and Computational Modelling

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

### 12. Autonomous Scanning Electrochemical Cell Microscopy Enables Rapid Exploration of Large Compositionally Complex Material Spaces

- Date: `2026-11-20`
- Journal: Angewandte Chemie
- Link: https://doi.org/10.1002/ange.6024376
- Tags: active_learning, alloy, catalysis, electrocatalysis, h2, high_throughput, priority_journal, transfer_learning
- Authors: Felix Thelen, Moonjoo Kim, Geovane Arruda de Oliveira, Jan Lukas Bürgel, Wolfgang W. Schuhmann
- Why it matters: We present an autonomous scanning electrochemical cell microscopy (SECCM) system for ultrahigh-throughput and large-scale CCSS activity screening.
- Innovation: We present an autonomous scanning electrochemical cell microscopy (SECCM) system for ultrahigh-throughput and large-scale CCSS activity screening.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 13. Machine Learning in Homogeneous and Heterogeneous Catalysis: Complementary Strengths across Scales

- Date: `2026-11-24`
- Journal: ACS Catalysis
- Link: https://doi.org/10.1021/acscatal.6c05831
- Tags: adsorption, catalysis, dft, foundation_model, h2, high_throughput, ml, physics_informed, review, separation
- Authors: Rafael Larraz, Avelino Corma
- Why it matters: We argue that homogeneous catalysis offers ML a more favorable setting for experimental optimization: discrete molecular catalysts, well-defined descriptors, precise measurables such as enantioselectivity and yield, and mature high-throughput experimentation (HTE) platforms.
- Innovation: We argue that homogeneous catalysis offers ML a more favorable setting for experimental optimization: discrete molecular catalysts, well-defined descriptors, precise measurables such as enantioselectivity and yield, and mature high-throughput experimentation (HTE) platforms.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 14. PolySea: A Multi-Agent Copilot for Polymer Property Prediction, Inverse Design, and Evidence-Grounded Assistance

- Date: `2026-11-26`
- Journal: Polymer science & technology.
- Link: https://doi.org/10.1021/polymscitech.6c00148
- Tags: crystal, dft, generative_model, gnn, h2, ml, polymer, uncertainty
- Authors: Haoke Qiu, Jichun Zhao, Enzhe Jing, Weilong Hu, Yurun Lyu
- Why it matters: Here we present PolySea to resolve this trade-off through a multi-agent architecture: the three-tier file-as-bus (FAB3) memory system maintains coherent session state and stores transferable polymer-specific knowledge for reuse; the literature evidence chain (LEC) provides timely access to relevant polymer literature and grounds claims in retrieved literature with explicit citations; agent-based interactive reasoning (AIR) orchestrates these resources while disclosing uncertainty and limitations; and the PolyOpus specialist delivers accurate polymer-specific responses.
- Innovation: Here we present PolySea to resolve this trade-off through a multi-agent architecture: the three-tier file-as-bus (FAB3) memory system maintains coherent session state and stores transferable polymer-specific knowledge for reuse; the literature evidence chain (LEC) provides timely access to relevant polymer literature and grounds claims in retrieved literature with explicit citations; agent-based interactive reasoning (AIR) orchestrates these resources while disclosing uncertainty and limitations; and the PolyOpus specialist delivers accurate polymer-specific responses.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 15. Foundation models in weather forecasting and the emerging role of LLM-based decision support: a critical review

- Date: `2026-11-27`
- Journal: npj Climate and Atmospheric Science
- Link: https://doi.org/10.1038/s41612-026-01595-2
- Tags: foundation_model, generative_model, h2, high_throughput, ml, review, uncertainty
- Authors: Abdellah Ben Yahia, Iman Kadir, El Fadil El Harrak, Sharon Chisembe, Abdelaziz Abdallaoui
- Why it matters: Artificial intelligence is reshaping weather prediction, but numerical forecasting systems and large language models (LLMs) serve distinct functions and require different evaluation frameworks.
- Innovation: Artificial intelligence is reshaping weather prediction, but numerical forecasting systems and large language models (LLMs) serve distinct functions and require different evaluation frameworks.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 16. ILMlip: fast and universal machine-learning interatomic potentials

- Date: `2026-11-24`
- Journal: arXiv
- Link: https://arxiv.org/abs/2611.33538
- Tags: dft, equivariant_ml, h2, high_throughput, interatomic_potential, md, transfer_learning
- Authors: Jonas Hänseroth, Christian Dreßler
- Why it matters: They therefore suit high-throughput, large or long simulations, and, being transferable, they are strong starting points for fine-tuning.
- Innovation: They therefore suit high-throughput, large or long simulations, and, being transferable, they are strong starting points for fine-tuning.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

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

### 18. AI‐Based Generative Search for New Altermagnetic Candidates With Large Spin Splitting

- Date: `2026-11-27`
- Journal: Advanced Materials
- Link: https://doi.org/10.1002/adma.75804
- Tags: crystal, dft, generative_model, h2, high_throughput, md, priority_journal
- Authors: Jiwon Choi, Yuhyun Cha, Y. Kang, Ze-Feng Gao, Zhong-Yi Lu
- Why it matters: Herein, a high-throughput discovery workflow is presented that integrates diffusion-based crystal generation with targeted screening and first-principles validation to identify new altermagnet candidates beyond existing databases.
- Innovation: Herein, a high-throughput discovery workflow is presented that integrates diffusion-based crystal generation with targeted screening and first-principles validation to identify new altermagnet candidates beyond existing databases.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 19. A unified perspective on AI for secure, safe, and sustainable molecules and materials discovery

- Date: `2026-11-26`
- Journal: ChemRxiv
- Link: https://doi.org/10.26434/chemrxiv.15012861/v1
- Tags: active_learning, battery, catalysis, generative_model, h2, high_throughput, polymer, review, transfer_learning, uncertainty
- Authors: Manu Suvarna, Lya G. Soeteman‐Hernández, Saer Samanipour, Emily Moore, Basita Das
- Why it matters: Safety, security, and sustainability (S3) - encompassing risks to human health, ecosystems, and societal impacts are crucial dimensions in molecular and materials design.
- Innovation: Safety, security, and sustainability (S3) - encompassing risks to human health, ecosystems, and societal impacts are crucial dimensions in molecular and materials design.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 20. AI‐Driven Intelligent ECM‐Mimetic Hydrogel Scaffolds for Brain Organoid Engineering

- Date: `2026-11-24`
- Journal: Advanced Materials
- Link: https://doi.org/10.1002/adma.75826
- Tags: active_learning, h2, ml, priority_journal, review, surrogate_model
- Authors: Eun Saem Kang, Rian Kim, Sehun Lim, Mikyung Shin
- Why it matters: Brain organoids are increasingly used for scalable modeling of human neurodevelopment and disease, but their reproducibility and translational value remain limited by reliance on ill-defined matrices such as Matrigel.
- Innovation: Brain organoids are increasingly used for scalable modeling of human neurodevelopment and disease, but their reproducibility and translational value remain limited by reliance on ill-defined matrices such as Matrigel.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.

### 21. Unsupervised reward-driven image segmentation in automated scanning transmission electron microscopy experiments

- Date: `2026-11-24`
- Journal: Nanotechnology
- Link: https://doi.org/10.1088/1361-6528/aec26d
- Tags: h2, high_throughput, image_analysis, ml, uncertainty
- Authors: Kamyar Barakati, Utkarsh Pratiush, Austin Houston, Gerd J. Duscher, Sergei V. Kalinin
- Why it matters: We established the timing and effectiveness of this method and demonstrated its capability for real-time performance in high-throughput and dynamic automated STEM experiments.
- Innovation: We established the timing and effectiveness of this method and demonstrated its capability for real-time performance in high-throughput and dynamic automated STEM experiments.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Map the method onto MOF structure images, spectra, isotherm curves, or generated-structure consistency checks. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Distant-domain method can be useful if it maps to a concrete MOF object such as structure images, spectra, isotherms, pore maps, or multimodal consistency checks.

### 22. Generalizable machine learning framework for half-Heusler thermoelectrics

- Date: `2026-11-20`
- Journal: Physical review. B./Physical review. B
- Link: https://doi.org/10.1103/2ffk-zqn8
- Tags: dft, force_field, h2, high_throughput, ml, physics_informed, reaction_dataset, symbolic_regression
- Authors: Shoeb Athar, Adrien Mecibah, Philippe Jund
- Why it matters: Here we present a robust ML workflow for predicting the thermoelectric figure of merit (zT) in half-Heusler (hH) compounds, emphasizing generalizability to previously unseen compositions.
- Innovation: Here we present a robust ML workflow for predicting the thermoelectric figure of merit (zT) in half-Heusler (hH) compounds, emphasizing generalizability to previously unseen compositions.
- Likely limitations: Catalyst generality inferred from sparse historical reaction data can still reflect reporting bias and needs targeted validation. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.

### 23. Self-Organized Defect Clustering and Concentration-Dependent Vacancy Diffusion in MoS2

- Date: `2026-11-27`
- Journal: ACS Materials Letters
- Link: https://doi.org/10.1021/acsmaterialslett.6c00965
- Tags: generative_model, interatomic_potential, md, separation, two_d_material
- Authors: Aaron Flötotto, Benjamin Spetzler, Martin Ziegler, Erich Runge, Christian Dreßler
- Why it matters: Defect migration is crucial for the functional behavior of transition-metal dichalcogenide-based devices, such as MoS2 memristors and memtransistors.
- Innovation: Defect migration is crucial for the functional behavior of transition-metal dichalcogenide-based devices, such as MoS2 memristors and memtransistors.
- Likely limitations: Generative candidates may need explicit topology, charge-balance, and synthesizability constraints before MOF transfer.
- Next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.

### 24. Defect-aware graph learning of unified vacancy thermodynamics and kinetics in Nb–Mo–Ta refractory alloys

- Date: `2026-11-26`
- Journal: npj Computational Materials
- Link: https://doi.org/10.1038/s41524-026-02381-7
- Tags: alloy, gnn, h2, high_throughput, md, ml, priority_journal, separation
- Authors: Yuqing Huang, Yuhan Zhou, Qi S. Wang
- Why it matters: Here we develop DefectGNN, a defect-aware multi-task graph neural network (GNN), to jointly predict vacancy formation energy ( \({E}_{{\rm{f}}}\) ) and migration barrier ( \({E}_{{\rm{b}}}\) ) in Nb–Mo–Ta refractory alloys.
- Innovation: Here we develop DefectGNN, a defect-aware multi-task graph neural network (GNN), to jointly predict vacancy formation energy ( \({E}_{{\rm{f}}}\) ) and migration barrier ( \({E}_{{\rm{b}}}\) ) in Nb–Mo–Ta refractory alloys.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.

### 25. Mechanism of Alkene Skeletal Isomerization in Zeolites Revealed by Coupled‐Cluster Accurate Free‐Energy Simulations

- Date: `2026-11-23`
- Journal: Angewandte Chemie
- Link: https://doi.org/10.1002/ange.5971003
- Tags: catalysis, dft, h2, interatomic_potential, md, priority_journal, zeolite
- Authors: Chintu Das, Merlin Haaf, GiovanniMaria Piccini
- Why it matters: Here, we combine a cluster-based QM/QM Δ -learning strategy with a machine-learning interatomic potential (MLIP) to enable molecular dynamics (MD) simulations with near-CCSD(T) accuracy.
- Innovation: Here, we combine a cluster-based QM/QM Δ -learning strategy with a machine-learning interatomic potential (MLIP) to enable molecular dynamics (MD) simulations with near-CCSD(T) accuracy.
- Likely limitations: Abstract-level evidence is promising, but validation breadth is unclear without reading the full paper.
- Next step: Add kinetics, explicit environment effects, and active-site reconstruction checks. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: MLIP route can transfer to MOFs if trained on flexible, guest-loaded, and charged configurations.

### 26. Foundational Potentials for Molecules and Materials: A Game Changer in Atomistic Simulations?

- Date: `2026-11-19`
- Journal: AI for Science
- Link: https://doi.org/10.1088/3050-287x/aec468
- Tags: dft, foundation_model, interatomic_potential, ml, review
- Authors: Tsz Wai Ko, Varinia Bernales, Alan Aspuru-Guzik
- Why it matters: Machine learning interatomic potentials (MLIPs) have emerged as powerful tools for large-scale atomistic simulations, often reproducing their underlying ab initio references at a fraction of the computational cost within well-represented domains.
- Innovation: Machine learning interatomic potentials (MLIPs) have emerged as powerful tools for large-scale atomistic simulations, often reproducing their underlying ab initio references at a fraction of the computational cost within well-represented domains.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Likely sensitive to training-set coverage and transferability across chemistries.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 27. Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials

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

### 28. Artificial Intelligence in Physics Research: Foundations, Applications and Challenges for Autonomous Scientific Discovery

- Date: `2026-11-24`
- Journal: Nigerian Journal of Physics
- Link: https://doi.org/10.62292/njp.v35(s).2026.781
- Tags: crystal, h2, high_throughput, ml, physics_informed, review
- Authors: Chijioke Onyia, Chukwujekwu Ofodum, Emeka Madike, James Chibuike Ike, Augustina Obiageli Chukwudi
- Why it matters: Artificial intelligence (AI) is increasingly used across physics research, but claims that it now produces autonomous scientific discovery require careful scrutiny.
- Innovation: Artificial intelligence (AI) is increasingly used across physics research, but claims that it now produces autonomous scientific discovery require careful scrutiny.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Potentially useful as a neighboring-method reference.

### 29. Chemia: An LLM-Powered Automated Machine Learning Framework for Chemistry and Materials Discovery

- Date: `2026-11-26`
- Journal: Research Square
- Link: https://doi.org/10.21203/rs.3.rs-11345178/v1
- Tags: electrocatalysis, foundation_model, h2, high_throughput, ml, separation, uncertainty
- Authors: Ben Gao, Penghui Li, Jiaqing Xie, Haiyuan Wan, Dongzhan Zhou
- Why it matters: We present Chemia, an open-source, configuration-driven automated ML framework in which a complete modeling workflow—from data loading, splitting and featurization to model competition, Bayesian hyperparameter optimization and result export—is declared in a single YAML file.
- Innovation: We present Chemia, an open-source, configuration-driven automated ML framework in which a complete modeling workflow—from data loading, splitting and featurization to model competition, Bayesian hyperparameter optimization and result export—is declared in a single YAML file.
- Likely limitations: Pretraining benefits may fade for underrepresented MOF metal nodes, defects, or guest-loaded structures. Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain.
- Next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF relevance: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.

### 30. Accelerating Equivariant Interatomic Potentials for Molecular Dynamics through Radial tabulation and Kernel Fusion

- Date: `2026-11-24`
- Journal: arXiv
- Link: https://arxiv.org/abs/2611.31865
- Tags: battery, electrolyte, equivariant_ml, h2, interatomic_potential, md
- Authors: Jaekyun Yoo, Suyeon Ju
- Why it matters: We introduce JET-MLIPs (Joint-Kernel Equivariant Convolution with Tabulated Radial Weights for MLIP simulation), a GPU backend applicable to pretrained NequIP-family potentials without retraining.
- Innovation: We introduce JET-MLIPs (Joint-Kernel Equivariant Convolution with Tabulated Radial Weights for MLIP simulation), a GPU backend applicable to pretrained NequIP-family potentials without retraining.
- Likely limitations: Representation gains depend on whether periodicity, long-range electrostatics, and porous-framework topology are handled.
- Next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- MOF relevance: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.
