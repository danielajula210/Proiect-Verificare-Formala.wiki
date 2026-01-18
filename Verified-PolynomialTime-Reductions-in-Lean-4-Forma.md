# Verified Polynomial-Time Reductions in Lean 4: Formalizing the Complexity of Decision-Relevant Information

**Website:** [https://doi.org/10.5281/zenodo.18273503](https://doi.org/10.5281/zenodo.18273503)

**Authors:** Simas, Tristan

**Status:** maintained

**Input formats:** -

**Used for:** functional verification, program correctness, finding complexity bounds

### Description
We present a Lean 4 formalization of polynomial-time reductions and computational complexity proofs, demonstrated through a comprehensive analysis of decision-relevant information: the problem of identifying which variables matter for optimal decision-making. We develop a reusable framework for expressing Karp reductions, oracle complexity classes, and parameterized hardness in Lean 4, integrated with Mathlib's computability library. As a case study, we formalize the complexity of the SUFFICIENT-SET problem, which asks which coordinates of a decision problem suffice for optimal action. We machine-verify: (1) coNP-completeness of sufficiency checking via reduction from TAUTOLOGY; (2) inapproximability within (1-&epsilon;)ln n via L-reduction from SET-COVER; (3) 2^&Omega;(n) lower bounds under ETH; (4) W[2]-hardness with kernelization lower bounds; and (5) a complexity dichotomy separating polynomial cases from exponential cases. The formalization comprises approximately 5,600 lines of Lean 4 with 230+ machine-verified theorems across 36 files, with zero sorries. We identify proof engineering patterns for complexity theory in dependent type systems and discuss challenges of formalizing computational hardness constructively. The case study formalizes a fundamental principle: determining what you need to know is harder than knowing everything. This explains why over-modeling is rational and why "simpler" tools often create more work.


---
*Last updated: 2026-01-16*