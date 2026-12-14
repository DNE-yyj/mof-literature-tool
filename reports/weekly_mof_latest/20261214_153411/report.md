# Literature Update

- Generated: `2026-12-14T15:34:11`
- Profile: `mof_latest_custom`
- Since: `2025-12-14`
- Papers retained: `3`

## Overview

Collected 3 deduplicated papers for profile `mof_latest_custom`. `ML` appears in 2 papers and `DFT` in 1. `Adsorption/separation` themes appear more often (2) than `catalysis` themes (1). `Interatomic-potential` or MLIP-style work appears in 1 papers and is a notable transfer path from COF-side methods to MOFs.

## Innovation Patterns

- Data-driven screening is increasingly paired with physically grounded descriptors rather than pure geometry-only filters.
- Machine-learning models are commonly used as surrogates for expensive adsorption, electronic-structure, or catalytic calculations.
- DFT remains the main source of labels, descriptors, or mechanistic interpretation even in ML-heavy studies.

## Common Gaps

- Many screening papers still rely on idealized, defect-free structures and do not fully capture flexibility, humidity, or multicomponent conditions.
- ML papers often leave transferability and uncertainty outside the training distribution only partially resolved.
- Catalysis papers frequently identify thermodynamic trends without equally strong kinetic or explicit-environment treatment.

## Next Opportunities

- Connect adsorption descriptors to humid, multicomponent, and process-level targets instead of reporting only uptake/selectivity.
- For catalysis, combine DFT, microkinetics, and uncertainty-aware ML rather than stopping at static intermediate energetics.
- For transferable COF-side methods, port them to MOFs by adding node-aware descriptors, charge treatment, and local cluster corrections around metal sites.

## Paper Briefs

### 1. Concerted, Facile CO2 Hydrogenation in Ni-MOF-74 Revealed by Machine Learning Interatomic Potential-Based Enhanced Sampling Simulations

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

### 2. The representation defines the evidence: a descriptor grammar for chemically auditable MOF adsorption machine learning

- Date: `2027-01-01`
- Journal: Journal of Materials Chemistry A
- Link: https://doi.org/10.1039/d6ta06884g
- Tags: adsorption, high_throughput, ml, mof
- Authors: Hosein Alimardani, Shayan Abaei, Fatemeh Masoudi, Mehrdad Asgari
- Why it matters: A descriptor grammar for MOF adsorption machine learning reveals how structural representation influences prediction accuracy, ranking stability and candidate selection, enabling more chemically auditable screening.
- Innovation: A descriptor grammar for MOF adsorption machine learning reveals how structural representation influences prediction accuracy, ranking stability and candidate selection, enabling more chemically auditable screening.
- Likely limitations: Likely sensitive to training-set coverage and transferability across chemistries. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Test humid or multicomponent conditions and connect material metrics to process-level targets. Benchmark uncertainty and out-of-domain behavior before broad screening claims.
- MOF relevance: Directly relevant to MOF work, but likely less novel for this transfer-focused profile.

### 3. Gaussian Process Transfer Active Learning for Data-Efficient Gas Mixtures Adsorption Predictions in Metal Organic Frameworks (MOFs)

- Date: `2027-01-01`
- Journal: Digital Discovery
- Link: https://doi.org/10.1039/d6dd00631k
- Tags: active_learning, adsorption, high_throughput, mof
- Authors: Ashiat Bakare, Etinosa Osaro, Krishnendu Mukherjee, Zhongyu Cheng, Alexander William Dowling
- Why it matters: Metal-organic frameworks (MOFs) are strong candidates for adsorption-based processes that are important for achieving global sustainable energy demands.
- Innovation: Metal-organic frameworks (MOFs) are strong candidates for adsorption-based processes that are important for achieving global sustainable energy demands.
- Likely limitations: Acquisition functions and uncertainty estimates may be poorly calibrated outside the original chemistry domain. Screening conclusions may depend on idealized structures, force fields, and missing defects/flexibility.
- Next step: Use uncertainty-aware active learning to choose MOF calculations that probe new nodes, linkers, and guest-loaded states. Test humid or multicomponent conditions and connect material metrics to process-level targets.
- MOF relevance: Already in the MOF literature; keep it only if the method adds a new representation, label space, or uncertainty/active-learning angle.
