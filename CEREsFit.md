# CEREsFit

**Website:** [https://doi.org/10.5281/zenodo.18314627](https://doi.org/10.5281/zenodo.18314627)

**Authors:** Trappitsch, Reto

**Status:** maintained

**Input formats:** Python

**Used for:** functional verification, program correctness

### Description
Uncertainty band calculation when using  a fixed intercept contained a bug which prevented it from being correctly executed. This is corrected in this patch release. A test was added to ensure the correctness by comparing to the existing Excel Macro by Thomas Stephan. Upgrade the python version to officially support 3.14, drop testing for python version &lt; 3.10 (version that are EOL). What's Changed  Fix error calc fixpt, update to python 314 by @trappitsch in https://github.com/galactic-forensics/CEREsFit/pull/134  Full Changelog: https://github.com/galactic-forensics/CEREsFit/compare/v0.3.1...v0.3.2


---
*Last updated: 2026-01-20*