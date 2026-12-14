# Method Transfer Novelty Report

- Generated: `2026-12-14T15:34:11`
- Logic: non-MOF transfer scans provide candidate ideas; recent MOF literature checks current adoption; long-horizon MOF prior art checks older adoption.

## Source Runs

- Recent MOF literature: profile `mof_latest_custom`, since `2025-12-14`, papers `3`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/weekly_mof_latest/20261214_153411/report.md`
- Cross-material ML transfer: profile `materials_ml_transfer`, since `2023-12-15`, papers `30`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/materials_ml_transfer/20261214_153423/report.md`
- Reaction/catalyst ML transfer: profile `reaction_catalyst_ml_transfer`, since `2016-12-16`, papers `27`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/reaction_catalyst_ml_transfer/20261214_153448/report.md`
- Long-horizon MOF method prior art: profile `mof_ml_method_prior_art`, since `2016-12-16`, papers `15`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/mof_ml_method_prior_art/20261214_153518/report.md`

## Triage Summary

- Fresh MOF transfer candidates: `9`
- Older MOF prior art exists: `21`
- Already active in recent MOF literature: `22`

## Method-Class Baseline

| Method class | Candidate transfer scans | Recent MOF | Long-horizon MOF prior art |
|---|---:|---:|---:|
| active learning / Bayesian optimization | 9 | 1 | 1 |
| catalyst active-site descriptor | 2 | 0 | 0 |
| equivariant ML | 11 | 0 | 0 |
| foundation or pretrained model | 8 | 0 | 1 |
| generative / diffusion / inverse design | 7 | 0 | 2 |
| graph neural network | 9 | 0 | 3 |
| ML interatomic potential | 16 | 1 | 4 |
| multimodal or literature-mining model | 4 | 0 | 1 |
| physics-informed ML | 8 | 0 | 1 |
| reaction-specific dataset learning | 2 | 0 | 0 |
| self-supervised learning | 3 | 0 | 0 |
| surrogate or multi-fidelity model | 6 | 0 | 0 |
| symbolic regression / descriptor discovery | 3 | 0 | 1 |
| transfer learning / domain adaptation | 6 | 0 | 1 |
| uncertainty / OOD | 18 | 0 | 0 |

## Transfer Opportunities

### 1. [Fresh MOF transfer candidate] Strength of Interlayer Metal–Metal Coupling as Key Active Site Configuration and Atomic Descriptor for Single-Atom Catalysts

- Journal/date: Journal of the American Chemical Society; `2026-07-09`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1021/jacs.6c04989
- Method tags: catalyst active-site descriptor, uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt active-site model-selection and descriptor mining to MOF metal nodes, defects, bimetallic sites, or local-field catalytic motifs.
- MOF transfer note: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.
- Suggested next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 2. [Fresh MOF transfer candidate] Physics-based molecular fingerprints from spectral graph theory provide efficient geometry-aware measures of chemical similarity

- Journal/date: Chemical Science; `2026-12-09`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1039/d6sc06309h
- Method tags: equivariant ML
- Transfer distance: distant method analogy
- Candidate MOF route: Benchmark the representation on periodic MOF graphs with explicit node/linker chemistry and pore topology.
- MOF transfer note: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.
- Suggested next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 3. [Fresh MOF transfer candidate] Toward a Spin‐Magnetic Genome in Water Oxidation Catalysis: A Review

- Journal/date: Advanced Energy Materials; `2026-12-10`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/aenm.71922
- Method tags: uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
- Suggested next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 4. [Fresh MOF transfer candidate] Microscale high-throughput screening-assisted discovery of a photo/copper dual catalytic system for benzylic C(sp 2)–C(sp 3) Suzuki–Miyaura coupling: data mining and mechanistic insights

- Journal/date: Chemical Science; `2026-12-09`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1039/d6sc05841h
- Method tags: catalyst active-site descriptor
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt active-site model-selection and descriptor mining to MOF metal nodes, defects, bimetallic sites, or local-field catalytic motifs.
- MOF transfer note: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.
- Suggested next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 5. [Fresh MOF transfer candidate] Boundary Interphases in Solid‐State Batteries: From Structural Defects to Design Elements

- Journal/date: Advanced Energy Materials; `2026-11-29`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/aenm.71878
- Method tags: uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Use uncertainty or acquisition logic to choose which MOF DFT, MD, or GCMC labels to compute next.
- MOF transfer note: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
- Suggested next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 6. [Fresh MOF transfer candidate] Data-driven dimensionless analysis of CO 2 conversion and plasma non-equilibrium in plasma-catalytic systems

- Journal/date: Physica Scripta; `2026-12-10`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1088/1402-4896/aec9af
- Method tags: reaction-specific dataset learning, surrogate or multi-fidelity model, uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt catalyst-generality scoring to MOF catalytic reaction families, biased literature data, and targeted experimental or DFT validation.
- MOF transfer note: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.
- Suggested next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 7. [Fresh MOF transfer candidate] Machine learning and statistical models as decision-support tools in asymmetric catalysis: a perspective

- Journal/date: Asymmetry; `2026-12-08`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.55092/asymmetry20260009
- Method tags: uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
- Suggested next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 8. [Fresh MOF transfer candidate] Machine learning aided material design, A deterministic and bayesian algorithm fusion

- Journal/date: arXiv; `2026-12-04`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://arxiv.org/abs/2612.07096
- Method tags: uncertainty / OOD
- Transfer distance: distant method analogy
- Candidate MOF route: Use uncertainty or acquisition logic to choose which MOF DFT, MD, or GCMC labels to compute next.
- MOF transfer note: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
- Suggested next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 9. [Fresh MOF transfer candidate] Mechanistic and data-driven investigation of copper (II) removal from wastewater onto a cellulose nanocrystal–chitosan composite: DFT, soft computing, and Monte Carlo simulation

- Journal/date: Cleaner Water; `2026-12-03`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1016/j.clwat.2026.100359
- Method tags: uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Use uncertainty or acquisition logic to choose which MOF DFT, MD, or GCMC labels to compute next.
- MOF transfer note: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
- Suggested next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 10. [Older MOF prior art exists] Descriptors for High‐Entropy Electrocatalysis: Linking Mechanisms to Inverse Design

- Journal/date: Advanced Energy Materials; `2026-12-04`
- Candidate source: Cross-material ML transfer; Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/aenm.71867
- Method tags: generative / diffusion / inverse design
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials (The Chemical Record, 2026-11-25)
  - generative / diffusion / inverse design: Reliable methane storage screening and inverse design of metal organic frameworks under distribution shift (Discover Artificial Intelligence, 2026-10-31)

### 11. [Older MOF prior art exists] A Survey of Generative Categories and Techniques in Multimodal Generative Models

- Journal/date: Computers, materials & continua/Computers, materials & continua (Print); `2027-01-01`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.32604/cmc.2026.091637
- Method tags: generative / diffusion / inverse design, multimodal or literature-mining model, self-supervised learning
- Transfer distance: distant method analogy
- Candidate MOF route: Adapt the generator to MOF topology, linker-node compatibility, charge balance, and synthesizability constraints.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials (The Chemical Record, 2026-11-25)
  - generative / diffusion / inverse design: Reliable methane storage screening and inverse design of metal organic frameworks under distribution shift (Discover Artificial Intelligence, 2026-10-31)
  - multimodal or literature-mining model: Framework Charges Inform Deep Learning of Metal-Organic Framework Hydrophobicity through the Pore Electrostatic Potential (arXiv, 2026-12-04)

### 12. [Older MOF prior art exists] Lightweight Transformer Autoencoders Efficiently Compress 3D Molecular Structures

- Journal/date: arXiv; `2026-12-10`
- Candidate source: Cross-material ML transfer
- Link: https://arxiv.org/abs/2612.17576
- Method tags: equivariant ML, generative / diffusion / inverse design, graph neural network
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt the generator to MOF topology, linker-node compatibility, charge balance, and synthesizability constraints.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials (The Chemical Record, 2026-11-25)
  - generative / diffusion / inverse design: Reliable methane storage screening and inverse design of metal organic frameworks under distribution shift (Discover Artificial Intelligence, 2026-10-31)
  - graph neural network: Stability‐Aware Structural Cleaning of Metal–Organic Frameworks for Reliable Molecular Simulation and High‐Throughput Screening (Advanced Functional Materials, 2026-12-09)

### 13. [Older MOF prior art exists] Data-Driven and Physics-Informed Tool Condition Monitoring Methods: A Comprehensive Review and Future Perspectives

- Journal/date: Chinese Journal of Mechanical Engineering; `2026-12-01`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1016/j.cjme.2026.100453
- Method tags: foundation or pretrained model, multimodal or literature-mining model, physics-informed ML, uncertainty / OOD
- Transfer distance: distant method analogy
- Candidate MOF route: Fine-tune or adapt the representation on sparse MOF labels such as flexibility, defects, guest response, or adsorption regimes.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - foundation or pretrained model: Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms (arXiv, 2026-12-03)
  - multimodal or literature-mining model: Framework Charges Inform Deep Learning of Metal-Organic Framework Hydrophobicity through the Pore Electrostatic Potential (arXiv, 2026-12-04)

### 14. [Older MOF prior art exists] Generative-predictive models enable the discovery of topological materials

- Journal/date: npj Computational Materials; `2026-12-10`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1038/s41524-026-02407-0
- Method tags: generative / diffusion / inverse design, self-supervised learning, transfer learning / domain adaptation
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt the generator to MOF topology, linker-node compatibility, charge balance, and synthesizability constraints.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials (The Chemical Record, 2026-11-25)
  - generative / diffusion / inverse design: Reliable methane storage screening and inverse design of metal organic frameworks under distribution shift (Discover Artificial Intelligence, 2026-10-31)
  - transfer learning / domain adaptation: Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms (arXiv, 2026-12-03)

### 15. [Older MOF prior art exists] Toward property prediction of Mg-based alloys via MACETransformer model development

- Journal/date: Modelling and Simulation in Materials Science and Engineering; `2026-12-10`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1088/1361-651x/aeccff
- Method tags: equivariant ML, graph neural network, transfer learning / domain adaptation
- Transfer distance: adjacent materials
- Candidate MOF route: Fine-tune or adapt the representation on sparse MOF labels such as flexibility, defects, guest response, or adsorption regimes.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- Long-horizon MOF prior art:
  - graph neural network: Stability‐Aware Structural Cleaning of Metal–Organic Frameworks for Reliable Molecular Simulation and High‐Throughput Screening (Advanced Functional Materials, 2026-12-09)
  - graph neural network: Framework Charges Inform Deep Learning of Metal-Organic Framework Hydrophobicity through the Pore Electrostatic Potential (arXiv, 2026-12-04)
  - graph neural network: Adsorption-based Hydrogen Storage with Metal-Organic Frameworks using Deep Learning and Monte Carlo Simulation (Curtin University Research Data Collection, 2026-12-03)

### 16. [Older MOF prior art exists] Rational design and activity origin analysis of high-entropy perovskite oxides for the oxygen evolution reaction via an integrated strategy

- Journal/date: Chemical Science; `2027-01-01`
- Candidate source: Cross-material ML transfer; Reaction/catalyst ML transfer
- Link: https://doi.org/10.1039/d6sc07314j
- Method tags: equivariant ML, graph neural network
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.
- Suggested next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- Long-horizon MOF prior art:
  - graph neural network: Stability‐Aware Structural Cleaning of Metal–Organic Frameworks for Reliable Molecular Simulation and High‐Throughput Screening (Advanced Functional Materials, 2026-12-09)
  - graph neural network: Framework Charges Inform Deep Learning of Metal-Organic Framework Hydrophobicity through the Pore Electrostatic Potential (arXiv, 2026-12-04)
  - graph neural network: Adsorption-based Hydrogen Storage with Metal-Organic Frameworks using Deep Learning and Monte Carlo Simulation (Curtin University Research Data Collection, 2026-12-03)

### 17. [Older MOF prior art exists] AI-enabled reasoning bridges the realization gap for computationally designed electrocatalysts

- Journal/date: Nature Communications; `2026-12-07`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1038/s41467-026-79906-7
- Method tags: foundation or pretrained model, graph neural network
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties.
- Long-horizon MOF prior art:
  - foundation or pretrained model: Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms (arXiv, 2026-12-03)
  - graph neural network: Stability‐Aware Structural Cleaning of Metal–Organic Frameworks for Reliable Molecular Simulation and High‐Throughput Screening (Advanced Functional Materials, 2026-12-09)
  - graph neural network: Framework Charges Inform Deep Learning of Metal-Organic Framework Hydrophobicity through the Pore Electrostatic Potential (arXiv, 2026-12-04)

### 18. [Older MOF prior art exists] Fabrication of hydrogen-bonded organic framework material-based luminescent devices for smart responsive sensing applications

- Journal/date: Chemical Science; `2027-01-01`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1039/d6sc07271b
- Method tags: multimodal or literature-mining model, uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Use uncertainty or acquisition logic to choose which MOF DFT, MD, or GCMC labels to compute next.
- MOF transfer note: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
- Suggested next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - multimodal or literature-mining model: Framework Charges Inform Deep Learning of Metal-Organic Framework Hydrophobicity through the Pore Electrostatic Potential (arXiv, 2026-12-04)

### 19. [Older MOF prior art exists] Machine Learning for Synthetic Organic Chemistry: Methods, Applications, and Best Practices

- Journal/date: Angewandte Chemie Novit; `2026-08-28`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/anov.70032
- Method tags: foundation or pretrained model
- Transfer distance: distant method analogy
- Candidate MOF route: Fine-tune or adapt the representation on sparse MOF labels such as flexibility, defects, guest response, or adsorption regimes.
- MOF transfer note: Pretraining or transfer-learning route is promising for MOF tasks with sparse labels or many related properties.
- Suggested next step: Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- Long-horizon MOF prior art:
  - foundation or pretrained model: Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms (arXiv, 2026-12-03)

### 20. [Older MOF prior art exists] Graph Neural Network Predictions of Carbon 1s Binding Energies with Near-Experimental Accuracy

- Journal/date: The Journal of Physical Chemistry A; `2026-12-10`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1021/acs.jpca.6c05205
- Method tags: equivariant ML, graph neural network
- Transfer distance: distant method analogy
- Candidate MOF route: Benchmark the representation on periodic MOF graphs with explicit node/linker chemistry and pore topology.
- MOF transfer note: Representation-learning advance may transfer to MOFs after adding porous-crystal topology and metal-node chemistry.
- Suggested next step: Benchmark node/linker-aware periodic graphs against generic crystal representations on MOF properties. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- Long-horizon MOF prior art:
  - graph neural network: Stability‐Aware Structural Cleaning of Metal–Organic Frameworks for Reliable Molecular Simulation and High‐Throughput Screening (Advanced Functional Materials, 2026-12-09)
  - graph neural network: Framework Charges Inform Deep Learning of Metal-Organic Framework Hydrophobicity through the Pore Electrostatic Potential (arXiv, 2026-12-04)
  - graph neural network: Adsorption-based Hydrogen Storage with Metal-Organic Frameworks using Deep Learning and Monte Carlo Simulation (Curtin University Research Data Collection, 2026-12-03)

## Reading Rules

- Fresh means no same method-class tag was found in the recent or long-horizon MOF baselines. It still needs full-paper confirmation.
- Distant cross-domain methods are allowed when the method can be mapped to a concrete MOF object, such as structure images, spectra, isotherms, pore maps, generated CIF checks, or multimodal literature-structure consistency.
- Older prior art means the idea is not new to MOFs, but it may still be worth pursuing if the cross-material paper adds a new representation, label space, uncertainty loop, active-learning strategy, or validation regime.
- Recent MOF activity means lower novelty unless the new method opens a clearly different MOF task or implementation path.
