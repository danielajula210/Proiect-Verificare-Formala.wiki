# Development of drag, lift, and torque models for cylindrical biomass particles in suspension systems

**Website:** [https://doi.org/10.5281/zenodo.18246335](https://doi.org/10.5281/zenodo.18246335)

**Authors:** Wang, Jingliang, He, Chuang, Fang, Qingyan

**Status:** maintained

**Input formats:** -

**Used for:** finding complexity bounds, verification of neural networks

### Description
The motion of non-spherical particles is widely encountered in suspension systems on heat and mass transfer for energy, chemical, and environmental engineering. However, the existing force models apply the assumptions of spherical or simplified particle geometries, making them insufficient for accurately describing the&nbsp;hydrodynamic&nbsp;behaviors of typical biomass particles like cylindrical straws in industrial co-firing settings. To address this limitation, this study employs an immersed boundary method particle-resolved&nbsp;direct numerical simulation&nbsp;(IBM-PR-DNS) to investigate the&nbsp;hydrodynamic forces&nbsp;acting on cylindrical particles with an aspect ratio of 2.5. A comprehensive analysis is conducted over a range of&nbsp;Reynolds numbers&nbsp;(10&nbsp;&le;&nbsp;Re&nbsp;&le;&nbsp;2000), solid volume fractions (0.05&nbsp;&le;&nbsp;&phi;&nbsp;&le;&nbsp;0.2), and particle incidence angles (0&deg;&nbsp;&le;&nbsp;&theta;&nbsp;&le;&nbsp;90&deg;). The results reveal that increasing Reynolds number and solid volume fraction greately enhance the complexity and heterogeneity of local flow structures, resulting in pronounced non-uniformity in particle scale forces. The drag shows a strong dependence on the incident angle, particularly at&nbsp;high Reynolds numbers, with a reduction of up to 46.33&nbsp;% as&nbsp;&theta;&nbsp;increases from 5&deg; to 85&deg;. The lift and torque exhibit peak values near&nbsp;&theta;&nbsp;=&nbsp;45&deg;, and their magnitude increases with&nbsp;Re&nbsp;and&nbsp;&phi;&nbsp;due to intensified wake asymmetry and flow disturbances. Based on extensive data, the correlations for the drag, lift, and torque are developed using a&nbsp;genetic algorithm&nbsp;optimization framework. These models explicitly incorporate the effects of Reynolds number, solid volume fraction, and incident angle, and well indicate agreement with the IBM-PR-DNS results, with&nbsp;root mean square errors&nbsp;below 0.5. Compared to the existing correlations for ellipsoids; disks; and cubes, the proposed models demonstrate better accuracy and robustness for randomly oriented cylindrical biomass particles in the dense suspensions. This work might provide reliable generalized force models for cylindrical particles in&nbsp;multiphase flows, and offer a high-fidelity reference for numerical simulations of biomass co-firing,&nbsp;fluidized bed combustion, and related gas-solid flow systems.


---
*Last updated: 2025-07-04*