# Phase Diagrams for Human–AI Development: An Observational Theory of Finalization and Responsibility

**Website:** [https://doi.org/10.5281/zenodo.18265124](https://doi.org/10.5281/zenodo.18265124)

**Authors:** Shibuki, Katsuya

**Status:** maintained

**Input formats:** C

**Used for:** functional verification, program correctness

### Description
In human&ndash;AI collaborative development, the generation of change units (e.g., PRs, diffs, change requests) accelerates and the number of concurrent change processes increases. Meanwhile, exposure to irreversible loss (safety, legal, economic, reputational, etc.) and accountability ultimately collapse at a responsibility-fold point (RP) coupled to observable finalization events. As generation pressure (arrival rate &times; concurrency) grows, the RP fold point&rsquo;s effective service rates for finalization and for maintaining the correctness reference system (CRS) and verification recipes (VR) can become bottlenecks. The operational regime may then exhibit phase transitions&mdash;sudden shifts from stable to failure modes&mdash;regarding (a) controllability (whether unfinalized WIP remains bounded), (b) CP health (whether CRS/VR remain coherent rather than stale), and (c) reproducibility (whether the same verification recipe yields a unique finalized state). This paper separates the development system into a Data Plane (DP; object layer) and a Control Plane (CP; meta layer), and proposes an observational language that describes phase transitions using variables estimable from logs. Core variables include the finalization load ratio $\rho$, CRS staleness pressure $\Pi$, verification-recipe (VR) staleness pressure $\Psi$, a non-commutativity proxy $1-\hat p_\Delta$, a reproducibility-loss proxy $\hat\varepsilon$, proxies for verification-gate detector performance, exploration share $\hat s$, CRS resolution $\hat R$, and phase-diagram coordinates such as concurrency pressure $\kappa$ and the &ldquo;non-commutativity &times; strictness&rdquo; summary $\chi$. Phase transitions are defined observationally as structural changes in distributional shape, with heavy-tailed cycle-time distributions as a canonical example. This paper makes projection relations among phase diagrams explicit, provides two example class propositions (non-monotone boundaries; possible reproducibility loss under concurrent finalization with non-commutative updates), and enumerates falsifiability conditions. The goal is to avoid premature heuristic short-circuits from experience and instead describe diverse futures (centralized review, formalization and automated verification, exploration-heavy regimes, relaxed reproducibility requirements, institutional shifts in responsibility) as movements of phase boundaries.


---
*Last updated: 2026-01-16*