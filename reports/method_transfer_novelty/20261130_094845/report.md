# Method Transfer Novelty Report

- Generated: `2026-11-30T09:48:45`
- Logic: non-MOF transfer scans provide candidate ideas; recent MOF literature checks current adoption; long-horizon MOF prior art checks older adoption.

## Source Runs

- Recent MOF literature: profile `mof_latest_custom`, since `2025-11-30`, papers `1`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/weekly_mof_latest/20261130_094845/report.md`
- Cross-material ML transfer: profile `materials_ml_transfer`, since `2023-12-01`, papers `30`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/materials_ml_transfer/20261130_094849/report.md`
- Reaction/catalyst ML transfer: profile `reaction_catalyst_ml_transfer`, since `2016-12-02`, papers `29`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/reaction_catalyst_ml_transfer/20261130_094859/report.md`
- Long-horizon MOF method prior art: profile `mof_ml_method_prior_art`, since `2016-12-02`, papers `11`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/mof_ml_method_prior_art/20261130_094911/report.md`

## Triage Summary

- Fresh MOF transfer candidates: `10`
- Older MOF prior art exists: `34`
- Already active in recent MOF literature: `14`

## Method-Class Baseline

| Method class | Candidate transfer scans | Recent MOF | Long-horizon MOF prior art |
|---|---:|---:|---:|
| active learning / Bayesian optimization | 12 | 0 | 1 |
| catalyst active-site descriptor | 8 | 0 | 1 |
| equivariant ML | 8 | 0 | 0 |
| foundation or pretrained model | 11 | 0 | 2 |
| generative / diffusion / inverse design | 14 | 1 | 2 |
| graph neural network | 5 | 0 | 0 |
| ML interatomic potential | 9 | 0 | 3 |
| multimodal or literature-mining model | 3 | 0 | 0 |
| physics-informed ML | 6 | 0 | 0 |
| reaction-specific dataset learning | 4 | 0 | 0 |
| self-supervised learning | 2 | 0 | 0 |
| surrogate or multi-fidelity model | 3 | 0 | 0 |
| symbolic regression / descriptor discovery | 3 | 0 | 0 |
| transfer learning / domain adaptation | 7 | 0 | 0 |
| uncertainty / OOD | 15 | 0 | 3 |

## Transfer Opportunities

### 1. [Fresh MOF transfer candidate] Generalizable machine learning framework for half-Heusler thermoelectrics

- Journal/date: Physical review. B./Physical review. B; `2026-11-20`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1103/2ffk-zqn8
- Method tags: physics-informed ML, reaction-specific dataset learning, symbolic regression / descriptor discovery
- Transfer distance: distant method analogy
- Candidate MOF route: Adapt catalyst-generality scoring to MOF catalytic reaction families, biased literature data, and targeted experimental or DFT validation.
- MOF transfer note: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.
- Suggested next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 2. [Fresh MOF transfer candidate] Defect-aware graph learning of unified vacancy thermodynamics and kinetics in Nb–Mo–Ta refractory alloys

- Journal/date: npj Computational Materials; `2026-11-26`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1038/s41524-026-02381-7
- Method tags: graph neural network
- Transfer distance: adjacent materials
- Candidate MOF route: Benchmark the representation on periodic MOF graphs with explicit node/linker chemistry and pore topology.
- MOF transfer note: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.
- Suggested next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 3. [Fresh MOF transfer candidate] Artificial Intelligence in Physics Research: Foundations, Applications and Challenges for Autonomous Scientific Discovery

- Journal/date: Nigerian Journal of Physics; `2026-11-24`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.62292/njp.v35(s).2026.781
- Method tags: physics-informed ML
- Transfer distance: adjacent materials
- Candidate MOF route: Keep only if the full paper exposes a reusable representation, validation loop, or data-efficiency strategy for a concrete MOF task.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 4. [Fresh MOF transfer candidate] Computational Discovery of Two-Dimensional Carbon Nitride-Supported Single-Atom Catalysts for Efficient Oxygen Evolution and Reduction

- Journal/date: ACS Catalysis; `2026-11-28`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1021/acscatal.6c07896
- Method tags: symbolic regression / descriptor discovery
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 5. [Fresh MOF transfer candidate] Physics-based molecular fingerprints from spectral graph theory provide efficient geometry-aware measures of chemical similarity

- Journal/date: Chemical Science; `2026-10-15`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1039/d6sc06309h
- Method tags: equivariant ML
- Transfer distance: distant method analogy
- Candidate MOF route: Benchmark the representation on periodic MOF graphs with explicit node/linker chemistry and pore topology.
- MOF transfer note: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.
- Suggested next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 6. [Fresh MOF transfer candidate] Underexplored Catalysts as General Structures: Application of Machine Learning Techniques for Reaction‐Specific Datasets

- Journal/date: Angewandte Chemie; `2026-07-10`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/ange.8169897
- Method tags: reaction-specific dataset learning
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt catalyst-generality scoring to MOF catalytic reaction families, biased literature data, and targeted experimental or DFT validation.
- MOF transfer note: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.
- Suggested next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 7. [Fresh MOF transfer candidate] Multimodal Machine Learning and AI‐Accelerated Electrocatalytic CO 2 Reduction Towards Self‐Interpretable Discovery Loops

- Journal/date: ChemSusChem; `2026-11-08`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/cssc.71200
- Method tags: multimodal or literature-mining model
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Add kinetics, explicit environment effects, and active-site reconstruction checks. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 8. [Fresh MOF transfer candidate] Unveiling Nonlinear Driving Mechanisms of the Popularity of Internet-Famous Spaces: An Empirical Study of Nanjing Based on Social Media Data and Explainable Machine Learning

- Journal/date: Journal of Urban Planning and Development; `2027-06-01`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1061/jupddm.upeng-7060
- Method tags: symbolic regression / descriptor discovery
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Add kinetics, explicit environment effects, and active-site reconstruction checks. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 9. [Fresh MOF transfer candidate] Ioc-Mldroid: a Hybrid Approach for Detection of Android Based Malicious Applications Using Indicators of Compromise (Iocs) and Machine Learning

- Journal/date: i-manager's Journal on Computer Science; `2027-06-15`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.26634/jcom.14.1.1372
- Method tags: surrogate or multi-fidelity model
- Transfer distance: distant method analogy
- Candidate MOF route: Keep only if the full paper exposes a reusable representation, validation loop, or data-efficiency strategy for a concrete MOF task.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 10. [Fresh MOF transfer candidate] Interpretable ensemble learning of adsorption energies on MXene water–gas shift catalysts and diagnosis of transfer failure on doped MXenes

- Journal/date: Materials Today Communications; `2026-11-26`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1016/j.mtcomm.2026.116762
- Method tags: transfer learning / domain adaptation
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 11. [Older MOF prior art exists] Strength of Interlayer Metal–Metal Coupling as Key Active Site Configuration and Atomic Descriptor for Single-Atom Catalysts

- Journal/date: Journal of the American Chemical Society; `2026-07-09`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1021/jacs.6c04989
- Method tags: catalyst active-site descriptor, uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt active-site model-selection and descriptor mining to MOF metal nodes, defects, bimetallic sites, or local-field catalytic motifs.
- MOF transfer note: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.
- Suggested next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - catalyst active-site descriptor: Toward computationally guided ATRP for energy materials: an evidence-graded parameter–structure–function framework (Progress in Polymer Science, 2026-11-13)
  - uncertainty / OOD: Quantifying force-field and partial-charge uncertainty in high-throughput grand canonical Monte Carlo screening of metal–organic frameworks for CO 2 capture (RSC Advances, 2026-11-25)
  - uncertainty / OOD: Predictive Synthesis of MOFs and COFs (arXiv, 2026-10-08)

### 12. [Older MOF prior art exists] LitMOF: An LLM Multi-Agent for Literature-Validated Metal-Organic Frameworks Database Correction and Expansion

- Journal/date: Nature Communications; `2026-11-23`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1038/s41467-026-79242-w
- Method tags: foundation or pretrained model
- Transfer distance: direct MOF
- Candidate MOF route: Use as direct MOF prior art or a benchmark for a more specific MOF task.
- MOF transfer note: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- Long-horizon MOF prior art:
  - foundation or pretrained model: Ligand Connectivity Control of Hubbard Interactions at Metal Sites in Frameworks and Oxides Revealed by Theory-Guided Agents (ChemRxiv, 2026-11-24)
  - foundation or pretrained model: LitMOF: An LLM Multi-Agent for Literature-Validated Metal-Organic Frameworks Database Correction and Expansion (Nature Communications, 2026-11-23)

### 13. [Older MOF prior art exists] ARTIFICIAL INTELLIGENCE IN PHARMACEUTICAL FORMULATION DEVELOPMENT: FROM TRIAL-AND-ERROR TO PREDICTIVE AND AUTONOMOUS FORMULATION DESIGN

- Journal/date: International Journal of Drug Delivery Technology; `2026-11-23`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.25258/ijddt.16.88s.156
- Method tags: active learning / Bayesian optimization, equivariant ML, reaction-specific dataset learning, uncertainty / OOD
- Transfer distance: distant method analogy
- Candidate MOF route: Adapt catalyst-generality scoring to MOF catalytic reaction families, biased literature data, and targeted experimental or DFT validation.
- MOF transfer note: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.
- Suggested next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - active learning / Bayesian optimization: Toward computationally guided ATRP for energy materials: an evidence-graded parameter–structure–function framework (Progress in Polymer Science, 2026-11-13)
  - uncertainty / OOD: Quantifying force-field and partial-charge uncertainty in high-throughput grand canonical Monte Carlo screening of metal–organic frameworks for CO 2 capture (RSC Advances, 2026-11-25)
  - uncertainty / OOD: Predictive Synthesis of MOFs and COFs (arXiv, 2026-10-08)

### 14. [Older MOF prior art exists] A conceptual framework for evaluating neural networks as instruments of scientific discovery

- Journal/date: Discover Informatics; `2026-11-17`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1007/s44564-026-00038-7
- Method tags: equivariant ML, foundation or pretrained model, physics-informed ML, uncertainty / OOD
- Transfer distance: distant method analogy
- Candidate MOF route: Fine-tune or adapt the representation on sparse MOF labels such as flexibility, defects, guest response, or adsorption regimes.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - foundation or pretrained model: Ligand Connectivity Control of Hubbard Interactions at Metal Sites in Frameworks and Oxides Revealed by Theory-Guided Agents (ChemRxiv, 2026-11-24)
  - foundation or pretrained model: LitMOF: An LLM Multi-Agent for Literature-Validated Metal-Organic Frameworks Database Correction and Expansion (Nature Communications, 2026-11-23)
  - uncertainty / OOD: Quantifying force-field and partial-charge uncertainty in high-throughput grand canonical Monte Carlo screening of metal–organic frameworks for CO 2 capture (RSC Advances, 2026-11-25)

### 15. [Older MOF prior art exists] SCO-Hyper-Meta-Double-GroupNN: A Double-Group SU(2) Hyper-/Meta-Graph Neural Network for Cooperative Spin-Crossover Potential Energy Surfaces

- Journal/date: arXiv; `2026-11-25`
- Candidate source: Cross-material ML transfer
- Link: https://arxiv.org/abs/2611.34547
- Method tags: equivariant ML, graph neural network, ML interatomic potential
- Transfer distance: adjacent materials
- Candidate MOF route: Benchmark the representation on periodic MOF graphs with explicit node/linker chemistry and pore topology.
- MOF transfer note: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.
- Suggested next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- Long-horizon MOF prior art:
  - ML interatomic potential: Machine learning potential simulations reveal coupled thermodynamic and kinetic control of C 2 H 6 /C 2 H 4 retention in a prototypical ultramicroporous MOF (Physical Chemistry Chemical Physics, 2026-11-25)
  - ML interatomic potential: Accelerating interatomic potential development through student-driven exploration and reliability-aware distillation (arXiv, 2026-11-23)
  - ML interatomic potential: Characterizing adsorption thermodynamics in carbon capture materials: an efficient first-principles approach (arXiv, 2026-11-18)

### 16. [Older MOF prior art exists] Toward computationally guided ATRP for energy materials: an evidence-graded parameter–structure–function framework

- Journal/date: Progress in Polymer Science; `2026-11-13`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1016/j.progpolymsci.2026.102206
- Method tags: active learning / Bayesian optimization, catalyst active-site descriptor, uncertainty / OOD
- Transfer distance: direct MOF
- Candidate MOF route: Use as direct MOF prior art or a benchmark for a more specific MOF task.
- MOF transfer note: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.
- Suggested next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - active learning / Bayesian optimization: Toward computationally guided ATRP for energy materials: an evidence-graded parameter–structure–function framework (Progress in Polymer Science, 2026-11-13)
  - uncertainty / OOD: Quantifying force-field and partial-charge uncertainty in high-throughput grand canonical Monte Carlo screening of metal–organic frameworks for CO 2 capture (RSC Advances, 2026-11-25)
  - uncertainty / OOD: Predictive Synthesis of MOFs and COFs (arXiv, 2026-10-08)

### 17. [Older MOF prior art exists] A data-efficient machine-learning approach for modeling the photodynamics of all- trans hexatriene based on multireference configuration interaction calculations

- Journal/date: Faraday Discussions; `2027-01-01`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1039/d6fd00061d
- Method tags: active learning / Bayesian optimization, ML interatomic potential, uncertainty / OOD
- Transfer distance: distant method analogy
- Candidate MOF route: Use uncertainty or acquisition logic to choose which MOF DFT, MD, or GCMC labels to compute next.
- MOF transfer note: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
- Suggested next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Extend training to guest-loaded, distorted, and diffusion-transition configurations.
- Long-horizon MOF prior art:
  - active learning / Bayesian optimization: Toward computationally guided ATRP for energy materials: an evidence-graded parameter–structure–function framework (Progress in Polymer Science, 2026-11-13)
  - ML interatomic potential: Machine learning potential simulations reveal coupled thermodynamic and kinetic control of C 2 H 6 /C 2 H 4 retention in a prototypical ultramicroporous MOF (Physical Chemistry Chemical Physics, 2026-11-25)
  - ML interatomic potential: Accelerating interatomic potential development through student-driven exploration and reliability-aware distillation (arXiv, 2026-11-23)

### 18. [Older MOF prior art exists] Autonomous Scanning Electrochemical Cell Microscopy Enables Rapid Exploration of Large Compositionally Complex Material Spaces

- Journal/date: Angewandte Chemie; `2026-11-20`
- Candidate source: Cross-material ML transfer; Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/ange.6024376
- Method tags: active learning / Bayesian optimization, transfer learning / domain adaptation
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - active learning / Bayesian optimization: Toward computationally guided ATRP for energy materials: an evidence-graded parameter–structure–function framework (Progress in Polymer Science, 2026-11-13)

### 19. [Older MOF prior art exists] Machine Learning in Homogeneous and Heterogeneous Catalysis: Complementary Strengths across Scales

- Journal/date: ACS Catalysis; `2026-11-24`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1021/acscatal.6c05831
- Method tags: foundation or pretrained model, physics-informed ML
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- Long-horizon MOF prior art:
  - foundation or pretrained model: Ligand Connectivity Control of Hubbard Interactions at Metal Sites in Frameworks and Oxides Revealed by Theory-Guided Agents (ChemRxiv, 2026-11-24)
  - foundation or pretrained model: LitMOF: An LLM Multi-Agent for Literature-Validated Metal-Organic Frameworks Database Correction and Expansion (Nature Communications, 2026-11-23)

### 20. [Older MOF prior art exists] ILMlip: fast and universal machine-learning interatomic potentials

- Journal/date: arXiv; `2026-11-24`
- Candidate source: Cross-material ML transfer
- Link: https://arxiv.org/abs/2611.33538
- Method tags: equivariant ML, ML interatomic potential, transfer learning / domain adaptation
- Transfer distance: distant method analogy
- Candidate MOF route: Fine-tune or adapt the representation on sparse MOF labels such as flexibility, defects, guest response, or adsorption regimes.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- Long-horizon MOF prior art:
  - ML interatomic potential: Machine learning potential simulations reveal coupled thermodynamic and kinetic control of C 2 H 6 /C 2 H 4 retention in a prototypical ultramicroporous MOF (Physical Chemistry Chemical Physics, 2026-11-25)
  - ML interatomic potential: Accelerating interatomic potential development through student-driven exploration and reliability-aware distillation (arXiv, 2026-11-23)
  - ML interatomic potential: Characterizing adsorption thermodynamics in carbon capture materials: an efficient first-principles approach (arXiv, 2026-11-18)

## Reading Rules

- Fresh means no same method-class tag was found in the recent or long-horizon MOF baselines. It still needs full-paper confirmation.
- Distant cross-domain methods are allowed when the method can be mapped to a concrete MOF object, such as structure images, spectra, isotherms, pore maps, generated CIF checks, or multimodal literature-structure consistency.
- Older prior art means the idea is not new to MOFs, but it may still be worth pursuing if the cross-material paper adds a new representation, label space, uncertainty loop, active-learning strategy, or validation regime.
- Recent MOF activity means lower novelty unless the new method opens a clearly different MOF task or implementation path.
