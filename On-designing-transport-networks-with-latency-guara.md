# On designing transport networks with latency guarantees for next-generation services

**Website:** [https://doi.org/10.1002/ett.70220](https://doi.org/10.1002/ett.70220)

**Authors:** Koneva, Nataliia, Arpanaei, Farhad, Sánchez-Macián, Alfonso

**Status:** maintained

**Input formats:** -

**Used for:** finding complexity bounds

### Description
This article presents an open-source network simulator and digital twin focused&nbsp;on the analysis of latency in Metropolitan Area Networks (MAN). Our tool can estimate delay percentiles between pairs of nodes, aiming to see if the MAN can support emerging services and applications with strict latency requirements. We show that probability bounds like Vysochanskij&ndash;Petunin (VP) inequality can be used to&nbsp;accurately estimate latency percentiles between pairs of nodes with minimal computational effort. Theoretical results are validated with extensive simulations leveraging the simmer package, an open-source Discrete Event Simulator (DES) written in R,&nbsp;along with igraph for visualization of networks and shortest path calculations. Two&nbsp;versions of the simulator are provided as open-source in Github for the research community to use and build upon: one for local PC and a second one optimized to be&nbsp;executed in the cloud with multiple cores and massive memory.


---
*Last updated: 2025-08-15*