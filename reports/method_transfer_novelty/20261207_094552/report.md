# Method Transfer Novelty Report

- Generated: `2026-12-07T09:45:52`
- Logic: non-MOF transfer scans provide candidate ideas; recent MOF literature checks current adoption; long-horizon MOF prior art checks older adoption.

## Source Runs

- Recent MOF literature: profile `mof_latest_custom`, since `2025-12-07`, papers `4`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/weekly_mof_latest/20261207_094552/report.md`
- Cross-material ML transfer: profile `materials_ml_transfer`, since `2023-12-08`, papers `30`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/materials_ml_transfer/20261207_094613/report.md`
- Reaction/catalyst ML transfer: profile `reaction_catalyst_ml_transfer`, since `2016-12-09`, papers `29`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/reaction_catalyst_ml_transfer/20261207_094651/report.md`
- Long-horizon MOF method prior art: profile `mof_ml_method_prior_art`, since `2016-12-09`, papers `16`
  - Report: `/home/runner/work/mof-literature-tool/mof-literature-tool/reports/mof_ml_method_prior_art/20261207_094725/report.md`

## Triage Summary

- Fresh MOF transfer candidates: `9`
- Older MOF prior art exists: `21`
- Already active in recent MOF literature: `27`

## Method-Class Baseline

| Method class | Candidate transfer scans | Recent MOF | Long-horizon MOF prior art |
|---|---:|---:|---:|
| active learning / Bayesian optimization | 11 | 0 | 1 |
| catalyst active-site descriptor | 2 | 0 | 0 |
| equivariant ML | 5 | 0 | 1 |
| foundation or pretrained model | 10 | 1 | 2 |
| generative / diffusion / inverse design | 14 | 0 | 4 |
| graph neural network | 8 | 1 | 2 |
| ML interatomic potential | 11 | 2 | 4 |
| multimodal or literature-mining model | 3 | 0 | 0 |
| physics-informed ML | 8 | 0 | 0 |
| reaction-specific dataset learning | 4 | 0 | 0 |
| self-supervised learning | 3 | 0 | 0 |
| surrogate or multi-fidelity model | 5 | 0 | 0 |
| symbolic regression / descriptor discovery | 5 | 0 | 0 |
| transfer learning / domain adaptation | 7 | 1 | 2 |
| uncertainty / OOD | 18 | 0 | 2 |

## Transfer Opportunities

### 1. [Fresh MOF transfer candidate] New insight to large deformation analysis of hyperelastic solids with a coupled ANN-SR method

- Journal/date: Journal of Engineering Research; `2026-12-01`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1016/j.jer.2026.11.061
- Method tags: physics-informed ML, surrogate or multi-fidelity model, symbolic regression / descriptor discovery
- Transfer distance: distant method analogy
- Candidate MOF route: Keep only if the full paper exposes a reusable representation, validation loop, or data-efficiency strategy for a concrete MOF task.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 2. [Fresh MOF transfer candidate] Computational Discovery of Two-Dimensional Carbon Nitride-Supported Single-Atom Catalysts for Efficient Oxygen Evolution and Reduction

- Journal/date: ACS Catalysis; `2026-11-28`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1021/acscatal.6c07896
- Method tags: symbolic regression / descriptor discovery
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 3. [Fresh MOF transfer candidate] Microscale high-throughput screening-assisted discovery of a photo/copper dual catalytic system for benzylic C(sp 2)–C(sp 3) Suzuki–Miyaura coupling: data mining and mechanistic insights

- Journal/date: Chemical Science; `2026-10-22`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1039/d6sc05841h
- Method tags: catalyst active-site descriptor
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt active-site model-selection and descriptor mining to MOF metal nodes, defects, bimetallic sites, or local-field catalytic motifs.
- MOF transfer note: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.
- Suggested next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 4. [Fresh MOF transfer candidate] Underexplored Catalysts as General Structures: Application of Machine Learning Techniques for Reaction‐Specific Datasets

- Journal/date: Angewandte Chemie; `2026-07-10`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/ange.8169897
- Method tags: reaction-specific dataset learning
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt catalyst-generality scoring to MOF catalytic reaction families, biased literature data, and targeted experimental or DFT validation.
- MOF transfer note: Reaction-specific small-data workflow is useful for MOF catalysis if catalyst generality, literature bias, and scaffold validation are made explicit.
- Suggested next step: Rebuild the workflow on MOF catalytic reaction families with explicit scaffold generality, reporting-bias, and validation splits. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 5. [Fresh MOF transfer candidate] Machine learning-guided tuning of coordination environment in tungsten single-atom catalysts for enhanced polysulfide conversion in Li–S batteries

- Journal/date: Digital Discovery; `2027-01-01`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1039/d6dd00509h
- Method tags: symbolic regression / descriptor discovery
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Add kinetics, explicit environment effects, and active-site reconstruction checks. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 6. [Fresh MOF transfer candidate] Unveiling Nonlinear Driving Mechanisms of the Popularity of Internet-Famous Spaces: An Empirical Study of Nanjing Based on Social Media Data and Explainable Machine Learning

- Journal/date: Journal of Urban Planning and Development; `2027-06-01`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1061/jupddm.upeng-7060
- Method tags: symbolic regression / descriptor discovery
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Add kinetics, explicit environment effects, and active-site reconstruction checks. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 7. [Fresh MOF transfer candidate] Electronic and spin-state origins of catalytic activity in single-atom-doped RuO 2 for Mg–CO 2 batteries

- Journal/date: Industrial Chemistry and Materials; `2027-01-01`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1039/d6im00401f
- Method tags: symbolic regression / descriptor discovery
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Add kinetics, explicit environment effects, and active-site reconstruction checks.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 8. [Fresh MOF transfer candidate] Ioc-Mldroid: a Hybrid Approach for Detection of Android Based Malicious Applications Using Indicators of Compromise (Iocs) and Machine Learning

- Journal/date: i-manager's Journal on Computer Science; `2027-06-15`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.26634/jcom.14.1.1372
- Method tags: surrogate or multi-fidelity model
- Transfer distance: distant method analogy
- Candidate MOF route: Keep only if the full paper exposes a reusable representation, validation loop, or data-efficiency strategy for a concrete MOF task.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 9. [Fresh MOF transfer candidate] Learning Physically Meaningful and Actionable Key Geometries via Multimodal Information Bottlenecks for Molecule--Surface System Discovery

- Journal/date: arXiv; `2026-11-26`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://arxiv.org/abs/2611.35504
- Method tags: multimodal or literature-mining model
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Potentially useful as a neighboring-method reference.
- Suggested next step: Add kinetics, explicit environment effects, and active-site reconstruction checks. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF baseline evidence: no same method-class match found in the two MOF scans.

### 10. [Older MOF prior art exists] Strength of Interlayer Metal–Metal Coupling as Key Active Site Configuration and Atomic Descriptor for Single-Atom Catalysts

- Journal/date: Journal of the American Chemical Society; `2026-07-09`
- Candidate source: Reaction/catalyst ML transfer
- Link: https://doi.org/10.1021/jacs.6c04989
- Method tags: catalyst active-site descriptor, uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt active-site model-selection and descriptor mining to MOF metal nodes, defects, bimetallic sites, or local-field catalytic motifs.
- MOF transfer note: Active-site descriptor or model-selection idea can transfer to MOF catalysis through metal-node, defect, bimetallic, or local-field descriptors.
- Suggested next step: Test whether active-site descriptors transfer to MOF nodes, defects, bimetallic sites, or local-field-controlled catalytic regimes. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - uncertainty / OOD: Machine-learning interatomic potential-based enhanced sampling simulations reveal dynamic conformations and small molecule activation on a Au 9 nanocluster confined in a UiO-66-NH 2 MOF (Physical Chemistry Chemical Physics, 2026-12-02)
  - uncertainty / OOD: Predictive Synthesis of MOFs and COFs (arXiv, 2026-10-08)

### 11. [Older MOF prior art exists] Descriptors for High‐Entropy Electrocatalysis: Linking Mechanisms to Inverse Design

- Journal/date: Advanced Energy Materials; `2026-12-04`
- Candidate source: Cross-material ML transfer; Reaction/catalyst ML transfer
- Link: https://doi.org/10.1002/aenm.71867
- Method tags: generative / diffusion / inverse design
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Generative Discovery of 3D Lieb‐Lattice Fluorides and Highly Birefringent Crystals (Advanced Materials, 2026-12-04)
  - generative / diffusion / inverse design: EGMOF: efficient generation of metal-organic frameworks using a hybrid diffusion-transformer architecture (Nature Communications, 2026-11-28)
  - generative / diffusion / inverse design: Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials (The Chemical Record, 2026-11-25)

### 12. [Older MOF prior art exists] A Survey of Generative Categories and Techniques in Multimodal Generative Models

- Journal/date: Computers, materials & continua/Computers, materials & continua (Print); `2027-01-01`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.32604/cmc.2026.091637
- Method tags: generative / diffusion / inverse design, multimodal or literature-mining model, self-supervised learning
- Transfer distance: distant method analogy
- Candidate MOF route: Adapt the generator to MOF topology, linker-node compatibility, charge balance, and synthesizability constraints.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Fine-tune on MOF datasets and test whether transfer helps scarce labels such as flexibility, defects, or guest response.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Generative Discovery of 3D Lieb‐Lattice Fluorides and Highly Birefringent Crystals (Advanced Materials, 2026-12-04)
  - generative / diffusion / inverse design: EGMOF: efficient generation of metal-organic frameworks using a hybrid diffusion-transformer architecture (Nature Communications, 2026-11-28)
  - generative / diffusion / inverse design: Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials (The Chemical Record, 2026-11-25)

### 13. [Older MOF prior art exists] A general framework for modelling realistic protein evolution in time

- Journal/date: Nature; `2026-12-02`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1038/s41586-026-11370-1
- Method tags: generative / diffusion / inverse design
- Transfer distance: distant method analogy
- Candidate MOF route: Adapt the generator to MOF topology, linker-node compatibility, charge balance, and synthesizability constraints.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Generative Discovery of 3D Lieb‐Lattice Fluorides and Highly Birefringent Crystals (Advanced Materials, 2026-12-04)
  - generative / diffusion / inverse design: EGMOF: efficient generation of metal-organic frameworks using a hybrid diffusion-transformer architecture (Nature Communications, 2026-11-28)
  - generative / diffusion / inverse design: Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials (The Chemical Record, 2026-11-25)

### 14. [Older MOF prior art exists] Bridging Physics and AI: Data Science, Machine Learning, and Computational Modelling

- Journal/date: CRC Press eBooks; `2026-11-25`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1201/9781003671046
- Method tags: generative / diffusion / inverse design, physics-informed ML, uncertainty / OOD
- Transfer distance: distant method analogy
- Candidate MOF route: Adapt the generator to MOF topology, linker-node compatibility, charge balance, and synthesizability constraints.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Generative Discovery of 3D Lieb‐Lattice Fluorides and Highly Birefringent Crystals (Advanced Materials, 2026-12-04)
  - generative / diffusion / inverse design: EGMOF: efficient generation of metal-organic frameworks using a hybrid diffusion-transformer architecture (Nature Communications, 2026-11-28)
  - generative / diffusion / inverse design: Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials (The Chemical Record, 2026-11-25)

### 15. [Older MOF prior art exists] Collective Hot Spots in Plasmonic Nanoparticle Assemblies: Design Principles, Applications, and Inverse Design

- Journal/date: Advanced Materials; `2026-12-03`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1002/adma.75931
- Method tags: generative / diffusion / inverse design, physics-informed ML
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Generative Discovery of 3D Lieb‐Lattice Fluorides and Highly Birefringent Crystals (Advanced Materials, 2026-12-04)
  - generative / diffusion / inverse design: EGMOF: efficient generation of metal-organic frameworks using a hybrid diffusion-transformer architecture (Nature Communications, 2026-11-28)
  - generative / diffusion / inverse design: Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials (The Chemical Record, 2026-11-25)

### 16. [Older MOF prior art exists] Machine Learning-Assisted Modeling of Two-Dimensional Semiconductor Devices

- Journal/date: Journal of Electrical Engineering and Automation; `2026-12-02`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.36548/jeea.2026.4.006
- Method tags: physics-informed ML, surrogate or multi-fidelity model, uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Use uncertainty or acquisition logic to choose which MOF DFT, MD, or GCMC labels to compute next.
- MOF transfer note: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
- Suggested next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- Long-horizon MOF prior art:
  - uncertainty / OOD: Machine-learning interatomic potential-based enhanced sampling simulations reveal dynamic conformations and small molecule activation on a Au 9 nanocluster confined in a UiO-66-NH 2 MOF (Physical Chemistry Chemical Physics, 2026-12-02)
  - uncertainty / OOD: Predictive Synthesis of MOFs and COFs (arXiv, 2026-10-08)

### 17. [Older MOF prior art exists] Physics-informed generative inverse design of stable vanadium oxide crystals with first-principles validation

- Journal/date: Discover Materials; `2026-12-01`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1007/s43939-026-01117-0
- Method tags: generative / diffusion / inverse design, physics-informed ML, uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt the generator to MOF topology, linker-node compatibility, charge balance, and synthesizability constraints.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Generative Discovery of 3D Lieb‐Lattice Fluorides and Highly Birefringent Crystals (Advanced Materials, 2026-12-04)
  - generative / diffusion / inverse design: EGMOF: efficient generation of metal-organic frameworks using a hybrid diffusion-transformer architecture (Nature Communications, 2026-11-28)
  - generative / diffusion / inverse design: Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials (The Chemical Record, 2026-11-25)

### 18. [Older MOF prior art exists] Machine learning surrogate modeling and uncertainty quantification for the torsional capacity of RC beams strengthened with CFRP sheets

- Journal/date: Frontiers in Built Environment; `2026-11-30`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.3389/fbuil.2026.2012697
- Method tags: active learning / Bayesian optimization, surrogate or multi-fidelity model, uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Use uncertainty or acquisition logic to choose which MOF DFT, MD, or GCMC labels to compute next.
- MOF transfer note: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
- Suggested next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- Long-horizon MOF prior art:
  - active learning / Bayesian optimization: Generative Discovery of 3D Lieb‐Lattice Fluorides and Highly Birefringent Crystals (Advanced Materials, 2026-12-04)
  - uncertainty / OOD: Machine-learning interatomic potential-based enhanced sampling simulations reveal dynamic conformations and small molecule activation on a Au 9 nanocluster confined in a UiO-66-NH 2 MOF (Physical Chemistry Chemical Physics, 2026-12-02)
  - uncertainty / OOD: Predictive Synthesis of MOFs and COFs (arXiv, 2026-10-08)

### 19. [Older MOF prior art exists] Closed-Loop Crystal Layer Writing of Atomically Thin Semiconductor

- Journal/date: ACS Nano; `2026-12-01`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1021/acsnano.6c13090
- Method tags: active learning / Bayesian optimization, physics-informed ML
- Transfer distance: adjacent materials
- Candidate MOF route: Use reaction-specific small-data learning as a template for MOF catalytic active-site or reaction-family datasets.
- MOF transfer note: Active-learning or uncertainty workflow could help decide which MOF DFT/MD/GCMC labels are worth generating next.
- Suggested next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Add kinetics, explicit environment effects, and active-site reconstruction checks.
- Long-horizon MOF prior art:
  - active learning / Bayesian optimization: Generative Discovery of 3D Lieb‐Lattice Fluorides and Highly Birefringent Crystals (Advanced Materials, 2026-12-04)

### 20. [Older MOF prior art exists] Polymer innovation in the age of AI

- Journal/date: MRS Bulletin; `2026-12-02`
- Candidate source: Cross-material ML transfer
- Link: https://doi.org/10.1557/s43577-026-01221-9
- Method tags: generative / diffusion / inverse design, uncertainty / OOD
- Transfer distance: adjacent materials
- Candidate MOF route: Adapt the generator to MOF topology, linker-node compatibility, charge balance, and synthesizability constraints.
- MOF transfer note: Generative or inverse-design idea may transfer to MOFs if topology, charge, and synthesizability constraints are made explicit.
- Suggested next step: Recast the generator with MOF topology, linker-node compatibility, charge, and synthetic-accessibility constraints. Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states.
- Long-horizon MOF prior art:
  - generative / diffusion / inverse design: Generative Discovery of 3D Lieb‐Lattice Fluorides and Highly Birefringent Crystals (Advanced Materials, 2026-12-04)
  - generative / diffusion / inverse design: EGMOF: efficient generation of metal-organic frameworks using a hybrid diffusion-transformer architecture (Nature Communications, 2026-11-28)
  - generative / diffusion / inverse design: Data Infrastructure and Inverse Design in Metal‐Organic Framework‑Based Energy Storage Materials (The Chemical Record, 2026-11-25)

## Reading Rules

- Fresh means no same method-class tag was found in the recent or long-horizon MOF baselines. It still needs full-paper confirmation.
- Distant cross-domain methods are allowed when the method can be mapped to a concrete MOF object, such as structure images, spectra, isotherms, pore maps, generated CIF checks, or multimodal literature-structure consistency.
- Older prior art means the idea is not new to MOFs, but it may still be worth pursuing if the cross-material paper adds a new representation, label space, uncertainty loop, active-learning strategy, or validation regime.
- Recent MOF activity means lower novelty unless the new method opens a clearly different MOF task or implementation path.
