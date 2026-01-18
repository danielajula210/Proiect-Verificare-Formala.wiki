# Data for: Tidally Torn (2025)

**Website:** [https://doi.org/10.5281/zenodo.17632658](https://doi.org/10.5281/zenodo.17632658)

**Authors:** Quarles, Billy, Patel, Shaan, Weinberg, Nevin

**Status:** maintained

**Input formats:** -

**Used for:** proving (non-)termination

### Description
This dataset contains simulation outputs supporting the results presented in Patel, Quarles, Weinberg &amp; Cuntz (2025), which investigates the long-term tidal evolution and survivability of large moons orbiting Earth-mass planets in the habitable zones of M-dwarf stars. All simulations were performed using the REBOUND N-body integrator (with tides enabled) and explore the outcomes for systems around M0, M2, and M4-type host stars across a range of planetary masses and semimajor axes. 📁 Archive Structure The dataset is divided into three compressed .tar files, one per stellar type:    &nbsp;   M0.tar M2.tar M4.tar   Each archive unpacks into a hierarchical directory structure:    &nbsp;   &lt;Mstar_type&gt;/  &nbsp;  └── Mass[&lt;planet_mass&gt;]/  &nbsp; &nbsp; &nbsp;└── ap[&lt;planet_semimajor_axis&gt;]/  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                 ├── sa[&lt;planet_mass&gt;,&lt;semimajor_axis&gt;]_698.bin         &nbsp;# REBOUND simulation archive  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                 ├── reb_tide[&lt;planet_mass&gt;,&lt;semimajor_axis&gt;]_698.txt&nbsp; # System evolution parameters  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                 └── sim_params[&lt;planet_mass&gt;,&lt;semimajor_axis&gt;]_698.txt&nbsp; # Integration metadata   Directory level meaning:      Level Example Meaning     1 M0/ Stellar spectral type used in simulation   2 Mass[1.00]/ Assumed planetary mass in Earth masses   3 ap[0.520]/ Initial planetary semimajor axis in AU   Files listed below Output products for that simulation configuration      📦 File Contents and Interpretation      File Format Description     sa[&lt;planet_mass&gt;,&lt;semimajor_axis&gt;]_698.bin REBOUND binary archive Complete simulator snapshot history, readable via rebound.Simulationarchive()   reb_tide[&lt;planet_mass&gt;,&lt;semimajor_axis&gt;]_698 ASCII Time evolution of orbital + tidal parameters   sim_params[&lt;planet_mass&gt;,&lt;semimajor_axis&gt;]_698 ASCII Simulation runtime settings, step sizes, error metrics      Important keyword flag:Both reb_tide and sim_params may contain the value Roche, indicating that the moon either entered the Roche limit or exceeded the dynamical stability limit, which classifies the simulation as unstable / moon lost. 🧩 Data Usage Guidance   Users may extract orbital histories directly using REBOUND&rsquo;s Simulationarchive() function.   reb_tide is appropriate for statistical post-processing (e.g., survival time distributions, tidal migration rates).   Combined interpretation of reb_tide + sim_params flags is recommended when evaluating numerical convergence or physical termination conditions.   📚 Citation Please cite both the paper and the Zenodo DOI:  Patel, S.D., Quarles, B., Weinberg N.N., &amp; Cuntz, M. (2026), Tidally Torn: Why the Most Common Stars May Lack Large, Habitable-Zone Moons. AJ 171 11


---
*Last updated: 2025*