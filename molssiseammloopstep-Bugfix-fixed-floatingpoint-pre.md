# molssi-seamm/loop_step: Bugfix: fixed floating-point precision issues in For loops

**Website:** [https://doi.org/10.5281/zenodo.17683450](https://doi.org/10.5281/zenodo.17683450)

**Authors:** Paul Saxe, seamm

**Status:** maintained

**Input formats:** -

**Used for:** proving (non-)termination

### Description
This fix addresses floating-point precision issues in For loops that caused early termination and generated malformed directory names (e.g., &quot;3.00000000002&quot; or &quot;2.999999999998&quot;). The fix calculates the number of decimal places from loop parameters and applies rounding to maintain precision throughout loop iterations.


---
*Last updated: 2025-11-22*