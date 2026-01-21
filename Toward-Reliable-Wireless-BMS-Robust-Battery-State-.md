# Toward Reliable Wireless BMS: Robust Battery State Estimation Under Noise and Uncertainty

**Website:** [https://doi.org/10.1109/TVT.2025.3638613](https://doi.org/10.1109/TVT.2025.3638613)

**Authors:** Naseri, Farshid

**Status:** maintained

**Input formats:** -

**Used for:** functional verification, program correctness, finding complexity bounds

### Description
&copy; IEEE. This is the author&rsquo;s accepted version of the article. The final published version is available at: https://ieeexplore.ieee.org/document/11271354 with DOI: 10.1109/TVT.2025.3638613 Wireless Battery Management Systems (wBMSs) are emerging as a promising solution for electric vehicles, offering benefits such as reduced wiring complexity, improved modularity, and scalability. However, wireless communication introduces new challenges, including susceptibility to noise, electromagnetic interference, and data loss, which can compromise battery state estimation accuracy. Robust algorithmic methods are thus essential for ensuring reliability and functional safety. In this paper, we first present data transmission analysis in an experimental wBMS setup developed in the European project HELIOS. Second, we propose a robust parameter estimation algorithm that identifies battery model parameters and noise characteristics. Lastly, we develop a noise-tolerant Adaptive Extended Kalman Filter (AEKF) for state-of-charge estimation. The AEKF is optimized using a genetic algorithm and incorporates a Bernoulli-based packet loss detector with an online-identified model to reconstruct missing data. The proposed methods are validated using experimental data under varying noise and packet loss scenarios. Results show estimation errors under 1% at 30 dB SNR and a twofold reduction in estimation drift over 20 driving cycles. Real-time feasibility is demonstrated on a BMS, with reported metrics on memory and computation overhead.


---
*Last updated: 2025-11-28*