# Posto: Probabilistic Safety Verification Tool for Complex Autonomous Systems

**Website:** [https://doi.org/10.5281/zenodo.18233568](https://doi.org/10.5281/zenodo.18233568)

**Authors:** Bhattacharjee, Prachi, Ghosh, Bineet, André, Étienne

**Status:** maintained

**Input formats:** Python

**Used for:** functional verification, program correctness, finding complexity bounds, verification of neural networks

### Description
With the increasing autonomous capabilities of cyber-physical systems, the complexity of their models also increases significantly, thus continually posing challenges to existing formal methods for safety verification. In contrast to model checking, monitoring emerges as an effective lightweight, yet practical verification technique capable of delivering results of practical importance with better scalability. Monitoring involves analyzing logs from an actual system to determine whether a specification (such as a safety property) is violated. Although current monitoring techniques work well in some areas, it has largely been unable to cope with the growing complexity of the models. Monitoring techniques, such as those using reachability methods, may fail to produce results when dealing with complex models like Deep Neural Networks (DNNs). We propose here a novel statistical approach for monitoring that is able to generate results with high probabilistic guarantees. Posto is a Python-based prototype tool that implements the proposed statistical monitoring technique, enabling an effective monitoring of complex systems, including non-linear systems with DNN-based components, while providing results with high probabilistic guarantees. Posto provides three main command-line operations:  behavior &ndash; draw multiple random trajectories and visualise system evolution under uncertainty. generateLog &ndash; simulate one trajectory, probabilistically sample it, and save it as a .lg log for later analysis. checkSafety &ndash; verify whether logged trajectories satisfy user-defined safety constraints.


---
*Last updated: 2026-01-13*