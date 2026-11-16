# Method Transfer Novelty Report

- Generated: `2026-11-16T07:56:23`
- Logic: non-MOF transfer scans provide candidate ideas; recent MOF literature checks current adoption; long-horizon MOF prior art checks older adoption.

## Source Runs

- Recent MOF literature: profile `mof_latest_custom`, since `2025-11-16`, papers `2`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/weekly_mof_latest/20261116_075623/report.md`
- Cross-material ML transfer: profile `materials_ml_transfer`, since `2023-11-17`, papers `30`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/materials_ml_transfer/20261116_075634/report.md`
- Reaction/catalyst ML transfer: profile `reaction_catalyst_ml_transfer`, since `2016-11-18`, papers `26`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/reaction_catalyst_ml_transfer/20261116_075659/report.md`
- Long-horizon MOF method prior art: profile `mof_ml_method_prior_art`, since `2016-11-18`, papers `16`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/mof_ml_method_prior_art/20261116_075729/report.md`

## Triage Summary

- Fresh MOF transfer candidates: `2`
- Older MOF prior art exists: `45`
- Already active in recent MOF literature: `8`

## Method-Class Baseline

| Method class | Candidate transfer scans | Recent MOF | Long-horizon MOF prior art |
|---|---:|---:|---:|
| active learning / Bayesian optimization | 10 | 0 | 3 |
| catalyst active-site descriptor | 9 | 0 | 3 |
| equivariant ML | 9 | 0 | 0 |
| foundation or pretrained model | 13 | 0 | 1 |
| generative / diffusion / inverse design | 7 | 0 | 1 |
| graph neural network | 7 | 0 | 1 |
| ML interatomic potential | 15 | 0 | 2 |
| multimodal or literature-mining model | 6 | 0 | 0 |
| physics-informed ML | 8 | 1 | 1 |
| self-supervised learning | 2 | 0 | 1 |
| surrogate or multi-fidelity model | 3 | 0 | 0 |
| symbolic regression / descriptor discovery | 6 | 0 | 1 |
| transfer learning / domain adaptation | 7 | 0 | 2 |
| uncertainty / OOD | 20 | 0 | 2 |

## Transfer Opportunities

### 1. [Fresh MOF transfer candidate] Multimodal Machine Learning and AI‐Accelerated Electrocatalytic CO 2 Reduction Towards Self‐Interpretable Discovery Loops

- Journal/date: ChemSusChem; `2026-11-08`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/cssc.71200
- Method tags: multimodal or literature-mining model
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Add kinetics, explicit environment effects, and active-site reconstruction checks. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 2. [Fresh MOF transfer candidate] Ioc-Mldroid: a Hybrid Approach for Detection of Android Based Malicious Applications Using Indicators of Compromise (Iocs) and Machine Learning

- Journal/date: i-manager's Journal on Computer Science; `2027-06-15`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.26634/jcom.14.1.1372
- Method tags: surrogate or multi-fidelity model
- Transfer distance: distant method analogy
- Candidate MOF route: Keep only if the full paper exposes a reusable representation, validation loop, or data-efficiency strategy for a concrete MOF task.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 3. [Older MOF prior art exists] Strength of Interlayer Metal–Metal Coupling as Key Active Site Configuration and Atomic Descriptor for Single-Atom Catalysts

- Journal/date: Journal of the American Chemical Society; `2026-07-09`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1021/jacs.6c04989
- Method tags: catalyst active-site descriptor, uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt active-site model-selection and descriptor mining to MOF metal nodes, defects, bimetallic sites, or local-field catalytic motifs.
- MOF transfer note: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.
- Suggested next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - catalyst active-site descriptor: Toward Computationally Guided ATRP for Energy Materials: An Evidence-Graded Parameter–Structure–Function Framework (Progress in Polymer Science, 2026-11-01)
  - catalyst active-site descriptor: Identifying Hidden Trends in Complex Data to Design Best Metal-Organic-Framework Catalysts for Oxygen Evolution Reaction (Research Square, 2026-09-01)
  - catalyst active-site descriptor: Discovering Physically Interpretable Mathematical Expression for Predicting CO2 Adsorption in Metal-Organic Frameworks via Machine Learning-Symbolic Regression (arXiv (Cornell University), 2026-08-15)

### 4. [Older MOF prior art exists] Accelerating Catalyst Materials Discovery With Large Artificial Intelligence Models

- Journal/date: Angewandte Chemie International Edition; `2026-02-17`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/anie.202526150
- Method tags: active learning / Bayesian optimization, foundation or pretrained model, ML interatomic potential, multimodal or literature-mining model
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - active learning / Bayesian optimization: RepMOBO: Representation-Guided Multi-Objective Bayesian Optimization for Pareto-Optimal MOF Discovery (Research Square, 2026-11-03)
  - active learning / Bayesian optimization: An auditable multi-agent forum for scientific workflows with a computational MOF case study (Materials Today Communications, 2026-11-03)
  - active learning / Bayesian optimization: Toward Computationally Guided ATRP for Energy Materials: An Evidence-Graded Parameter–Structure–Function Framework (Progress in Polymer Science, 2026-11-01)

### 5. [Older MOF prior art exists] Equivariant Interatomic Potentials without Tensor Products

- Journal/date: Journal of Chemical Theory and Computation; `2026-11-10`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1021/acs.jctc.6c00712
- Method tags: equivariant ML, ML interatomic potential
- Transfer distance: adjacent materials
- Candidate MOF route: Benchmark the representation on periodic MOF graphs with explicit node/linker chemistry and pore topology.
- MOF transfer note: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.
- Suggested next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- Long-horizon MOF prior art:
  - ML interatomic potential: Molecular dynamics simulation of gas diffusion in metal-organic frameworks based on a classical force field and machine-learned interatomic potential (Microporous and Mesoporous Materials, 2026-11-07)
  - ML interatomic potential: Achieving Accurate Prediction of Water Adsorption in Mildly Hydrophobic MOFs (ChemRxiv, 2026-11-04)

### 6. [Older MOF prior art exists] Unveiling catalytic microenvironments: the convergence of conventional computations and machine learning paradigms

- Journal/date: AI Agent; `2026-11-06`
- Candidate source: Cross-material ML transfer; Reaction/catalyst ML transfer
- Link: https://doi.org/10.20517/aiagent.2026.24
- Method tags: foundation or pretrained model, ML interatomic potential, symbolic regression / descriptor discovery
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- Long-horizon MOF prior art:
  - foundation or pretrained model: An auditable multi-agent forum for scientific workflows with a computational MOF case study (Materials Today Communications, 2026-11-03)
  - ML interatomic potential: Molecular dynamics simulation of gas diffusion in metal-organic frameworks based on a classical force field and machine-learned interatomic potential (Microporous and Mesoporous Materials, 2026-11-07)
  - ML interatomic potential: Achieving Accurate Prediction of Water Adsorption in Mildly Hydrophobic MOFs (ChemRxiv, 2026-11-04)

### 7. [Older MOF prior art exists] Generative inverse estimation of 3D atomic coordination from near-edge spectra via equivariant diffusion models

- Journal/date: npj Computational Materials; `2026-11-12`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1038/s41524-026-02384-4
- Method tags: equivariant ML, generative / diffusion / inverse design
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt the generator to MOF topology, linker-node compatibility, charge balance, and synthesizability constraints.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Reliable methane storage screening and inverse design of metal organic frameworks under distribution shift (Discover Artificial Intelligence, 2026-10-31)

### 8. [Older MOF prior art exists] Toward Computationally Guided ATRP for Energy Materials: An Evidence-Graded Parameter–Structure–Function Framework

- Journal/date: Progress in Polymer Science; `2026-11-01`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1016/j.progpolymsci.2026.102206
- Method tags: active learning / Bayesian optimization, catalyst active-site descriptor, uncertainty / OOD
- Transfer distance: direct MOF
- Candidate MOF route: Use as direct MOF prior art or a benchmark for a more specific MOF task.
- MOF transfer note: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.
- Suggested next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - active learning / Bayesian optimization: RepMOBO: Representation-Guided Multi-Objective Bayesian Optimization for Pareto-Optimal MOF Discovery (Research Square, 2026-11-03)
  - active learning / Bayesian optimization: An auditable multi-agent forum for scientific workflows with a computational MOF case study (Materials Today Communications, 2026-11-03)
  - active learning / Bayesian optimization: Toward Computationally Guided ATRP for Energy Materials: An Evidence-Graded Parameter–Structure–Function Framework (Progress in Polymer Science, 2026-11-01)

### 9. [Older MOF prior art exists] Modeling the inner electric double layer using short-range machine learning potentials: A critical assessment

- Journal/date: The Journal of Chemical Physics; `2026-11-11`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1063/5.0359674
- Method tags: equivariant ML, graph neural network, ML interatomic potential
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.
- Suggested next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- Long-horizon MOF prior art:
  - graph neural network: ChemSPAR: An auditable, chemistry-constrained framework for sparsifying periodic graphs of metal–organic frameworks (Computational Materials Science, 2026-11-07)
  - ML interatomic potential: Molecular dynamics simulation of gas diffusion in metal-organic frameworks based on a classical force field and machine-learned interatomic potential (Microporous and Mesoporous Materials, 2026-11-07)
  - ML interatomic potential: Achieving Accurate Prediction of Water Adsorption in Mildly Hydrophobic MOFs (ChemRxiv, 2026-11-04)

### 10. [Older MOF prior art exists] Governed Hybrid Agency: A Critical Evidence Map of Cognitive Architectures for Foundation-Model Agents

- Journal/date: Journal of Artificial Intelligence Research; `2026-11-13`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1613/jair.1.23727
- Method tags: foundation or pretrained model, generative / diffusion / inverse design, multimodal or literature-mining model, uncertainty / OOD
- Transfer distance: distant method analogy
- Candidate MOF route: Adapt the generator to MOF topology, linker-node compatibility, charge balance, and synthesizability constraints.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- Long-horizon MOF prior art:
  - foundation or pretrained model: An auditable multi-agent forum for scientific workflows with a computational MOF case study (Materials Today Communications, 2026-11-03)
  - generative / diffusion / inverse design: Reliable methane storage screening and inverse design of metal organic frameworks under distribution shift (Discover Artificial Intelligence, 2026-10-31)
  - uncertainty / OOD: Toward Computationally Guided ATRP for Energy Materials: An Evidence-Graded Parameter–Structure–Function Framework (Progress in Polymer Science, 2026-11-01)

### 11. [Older MOF prior art exists] Digital twins for intelligent intersections: A literature review

- Journal/date: Transportation Research Interdisciplinary Perspectives; `2026-11-13`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1016/j.trip.2026.102352
- Method tags: foundation or pretrained model, multimodal or literature-mining model, uncertainty / OOD
- Transfer distance: distant method analogy
- Candidate MOF route: Fine-tune or adapt the representation on sparse MOF labels such as flexibility, defects, guest response, or adsorption regimes.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - foundation or pretrained model: An auditable multi-agent forum for scientific workflows with a computational MOF case study (Materials Today Communications, 2026-11-03)
  - uncertainty / OOD: Toward Computationally Guided ATRP for Energy Materials: An Evidence-Graded Parameter–Structure–Function Framework (Progress in Polymer Science, 2026-11-01)
  - uncertainty / OOD: Predictive Synthesis of MOFs and COFs (arXiv (Cornell University), 2026-10-08)

### 12. [Older MOF prior art exists] Boosting Computational Catalysis and Chemical Reactivity with Artificial Intelligence

- Journal/date: Journal of the American Chemical Society; `2026-02-20`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1021/jacs.5c17786
- Method tags: foundation or pretrained model, generative / diffusion / inverse design, ML interatomic potential
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- Long-horizon MOF prior art:
  - foundation or pretrained model: An auditable multi-agent forum for scientific workflows with a computational MOF case study (Materials Today Communications, 2026-11-03)
  - generative / diffusion / inverse design: Reliable methane storage screening and inverse design of metal organic frameworks under distribution shift (Discover Artificial Intelligence, 2026-10-31)
  - ML interatomic potential: Molecular dynamics simulation of gas diffusion in metal-organic frameworks based on a classical force field and machine-learned interatomic potential (Microporous and Mesoporous Materials, 2026-11-07)

### 13. [Older MOF prior art exists] MatBind: a shared embedding space for multimodal materials characterization

- Journal/date: npj Computational Materials; `2026-11-14`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1038/s41524-026-02382-6
- Method tags: multimodal or literature-mining model, self-supervised learning
- Transfer distance: adjacent materials
- Candidate MOF route: Fine-tune or adapt the representation on sparse MOF labels such as flexibility, defects, guest response, or adsorption regimes.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- Long-horizon MOF prior art:
  - self-supervised learning: ZeoBench: A Benchmark for Self-Supervised Learning on 3D Zeolite Representations (arXiv (Cornell University), 2026-11-06)

### 14. [Older MOF prior art exists] Out-of-the-Box Tabular Foundation Models for Bayesian Optimization in Materials Discovery

- Journal/date: arXiv (Cornell University); `2026-11-09`
- Candidate source: Cross-material ML transfer
- Link: https://arxiv.org/abs/2611.12491
- Method tags: active learning / Bayesian optimization, foundation or pretrained model, surrogate or multi-fidelity model
- Transfer distance: distant method analogy
- Candidate MOF route: Fine-tune or adapt the representation on sparse MOF labels such as flexibility, defects, guest response, or adsorption regimes.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - active learning / Bayesian optimization: RepMOBO: Representation-Guided Multi-Objective Bayesian Optimization for Pareto-Optimal MOF Discovery (Research Square, 2026-11-03)
  - active learning / Bayesian optimization: An auditable multi-agent forum for scientific workflows with a computational MOF case study (Materials Today Communications, 2026-11-03)
  - active learning / Bayesian optimization: Toward Computationally Guided ATRP for Energy Materials: An Evidence-Graded Parameter–Structure–Function Framework (Progress in Polymer Science, 2026-11-01)

### 15. [Older MOF prior art exists] Machine Learning for Synthetic Organic Chemistry: Methods, Applications, and Best Practices

- Journal/date: Angewandte Chemie Novit; `2026-08-28`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/anov.70032
- Method tags: foundation or pretrained model
- Transfer distance: distant method analogy
- Candidate MOF route: Fine-tune or adapt the representation on sparse MOF labels such as flexibility, defects, guest response, or adsorption regimes.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- Long-horizon MOF prior art:
  - foundation or pretrained model: An auditable multi-agent forum for scientific workflows with a computational MOF case study (Materials Today Communications, 2026-11-03)

### 16. [Older MOF prior art exists] Band gap predictions through transfer learning with hybrid crystal graph neural networks using Coulomb spectra and chemical statistics: a leave-one-out cross-validated assessment

- Journal/date: Gümüşhane Üniversitesi Fen Bilimleri Enstitüsü Dergisi; `2026-11-11`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.17714/gumusfenbil.1868489
- Method tags: graph neural network, transfer learning / domain adaptation, uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Fine-tune or adapt the representation on sparse MOF labels such as flexibility, defects, guest response, or adsorption regimes.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - graph neural network: ChemSPAR: An auditable, chemistry-constrained framework for sparsifying periodic graphs of metal–organic frameworks (Computational Materials Science, 2026-11-07)
  - transfer learning / domain adaptation: ZeoBench: A Benchmark for Self-Supervised Learning on 3D Zeolite Representations (arXiv (Cornell University), 2026-11-06)
  - transfer learning / domain adaptation: Discovering Physically Interpretable Mathematical Expression for Predicting CO2 Adsorption in Metal-Organic Frameworks via Machine Learning-Symbolic Regression (arXiv (Cornell University), 2026-08-15)

### 17. [Older MOF prior art exists] Reweighting Free Energy Profiles with Universal Machine Learning Interatomic Potentials for Fast Consensus Building

- Journal/date: Journal of Chemical Theory and Computation; `2026-11-09`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1021/acs.jctc.6c02044
- Method tags: equivariant ML, ML interatomic potential
- Transfer distance: adjacent materials
- Candidate MOF route: Benchmark the representation on periodic MOF graphs with explicit node/linker chemistry and pore topology.
- MOF transfer note: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.
- Suggested next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- Long-horizon MOF prior art:
  - ML interatomic potential: Molecular dynamics simulation of gas diffusion in metal-organic frameworks based on a classical force field and machine-learned interatomic potential (Microporous and Mesoporous Materials, 2026-11-07)
  - ML interatomic potential: Achieving Accurate Prediction of Water Adsorption in Mildly Hydrophobic MOFs (ChemRxiv, 2026-11-04)

### 18. [Older MOF prior art exists] Predictive Modelling of Electronic Materials: A Review of Deep Learning Techniques in Computer Engineering

- Journal/date: ASEAN Journal for Science and Engineering in Materials; `2026-12-01`
- Candidate source: Cross-material ML transfer
- Link: https://ejournal.bumipublikasinusantara.id/index.php/ajsem/article/view/938
- Method tags: generative / diffusion / inverse design, graph neural network
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt the generator to MOF topology, linker-node compatibility, charge balance, and synthesizability constraints.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Reliable methane storage screening and inverse design of metal organic frameworks under distribution shift (Discover Artificial Intelligence, 2026-10-31)
  - graph neural network: ChemSPAR: An auditable, chemistry-constrained framework for sparsifying periodic graphs of metal–organic frameworks (Computational Materials Science, 2026-11-07)

### 19. [Older MOF prior art exists] Performance of two machine-learning interatomic potentials for studying hydrogen isotope diffusion in vanadium

- Journal/date: Computational Materials Science; `2026-11-12`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1016/j.commatsci.2026.115194
- Method tags: foundation or pretrained model, ML interatomic potential, uncertainty / OOD
- Transfer distance: distant method analogy
- Candidate MOF route: Fine-tune or adapt the representation on sparse MOF labels such as flexibility, defects, guest response, or adsorption regimes.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - foundation or pretrained model: An auditable multi-agent forum for scientific workflows with a computational MOF case study (Materials Today Communications, 2026-11-03)
  - ML interatomic potential: Molecular dynamics simulation of gas diffusion in metal-organic frameworks based on a classical force field and machine-learned interatomic potential (Microporous and Mesoporous Materials, 2026-11-07)
  - ML interatomic potential: Achieving Accurate Prediction of Water Adsorption in Mildly Hydrophobic MOFs (ChemRxiv, 2026-11-04)

### 20. [Older MOF prior art exists] Elucidation of Mg-Ion Diffusion Factors in Mg–O-Based Materials Using Machine-Learning Interatomic Potentials and Causal Analysis

- Journal/date: The Journal of Physical Chemistry C; `2026-11-10`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1021/acs.jpcc.6c04722
- Method tags: catalyst active-site descriptor, foundation or pretrained model, ML interatomic potential
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt active-site model-selection and descriptor mining to MOF metal nodes, defects, bimetallic sites, or local-field catalytic motifs.
- MOF transfer note: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.
- Suggested next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- Long-horizon MOF prior art:
  - catalyst active-site descriptor: Toward Computationally Guided ATRP for Energy Materials: An Evidence-Graded Parameter–Structure–Function Framework (Progress in Polymer Science, 2026-11-01)
  - catalyst active-site descriptor: Identifying Hidden Trends in Complex Data to Design Best Metal-Organic-Framework Catalysts for Oxygen Evolution Reaction (Research Square, 2026-09-01)
  - catalyst active-site descriptor: Discovering Physically Interpretable Mathematical Expression for Predicting CO2 Adsorption in Metal-Organic Frameworks via Machine Learning-Symbolic Regression (arXiv (Cornell University), 2026-08-15)

## Reading Rules

- Fresh means no same method-class tag was found in the recent or long-horizon MOF baselines. It still needs full-paper confirmation.
- Distant cross-domain methods are allowed when the method can be mapped to a concrete MOF object, such as structure images, spectra, isotherms, pore maps, generated CIF checks, or multimodal literature-structure consistency.
- Older prior art means the idea is not new to MOFs, but it may still be worth pursuing if the cross-material paper adds a new representation, label space, uncertainty loop, active-learning strategy, or validation regime.
- Recent MOF activity means lower novelty unless the new method opens a clearly different MOF task or implementation path.
