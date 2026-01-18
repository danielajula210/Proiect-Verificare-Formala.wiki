# Towards the first European Autonomous Flight Safety System – Software and Hardware Design

**Website:** [https://doi.org/10.5281/zenodo.17200586](https://doi.org/10.5281/zenodo.17200586)

**Authors:** Diez, Eduard, GTD System & Software Engineering (Spain)

**Status:** maintained

**Input formats:** -

**Used for:** functional verification, program correctness, proving (non-)termination

### Description
Business models for new launch vehicle and launch base operators place aggressive requirements of cost, launch rate and campaign agility. In this scenario, the reduction of ground infrastructure and operations becomes a necessity in the roadmaps of New Space players. A flight safety system has the responsibility to neutralise the launch vehicle i.e. terminates the mission, based on the launcher and mission diagnostics, to prevent undue risks. To ensure the safety of orbital launch operations and mitigate risks to third parties in the event of a non-nominal and critical flight conditions, the implementation of a robust Flight Termination System (FTS) is required for all orbital launch vehicles. Conventional FSS rely on launcher telemetry data, ground-based radar tracking systems distributed around the globe, and an uplink to the on-board FTS for the termination command. The radar and telemetry data are processed by ground systems and displayed to the FSOs, who are responsible for issuing the termination command based on the violation of a set of flight safety rules defined by the spaceport flight safety regulatory authority. The termination command is then sent to the on-board FTS using the spaceport telecommand system. Such approach is obsolete when seeking to contribute to match New Space requirements of cost, flexibility and launch rate. First of all because FTS systems impose limitations on the range of trajectories available at a spaceport, due to the necessity for tracking and telecommand systems to be in line-of-sight of the launch vehicle. But mainly and above all, the reusable stage strategy, which contributes to campaign agility and recurrent costs, requires the mission safety assessment of multiple objects in real-time, while the current telecommand systems are limited to the transmission of a single signal, making an absolute necessity the autonomous safety assessment and neutralisation of each flying stage to enable the reusable launch vehicle concept.


---
*Last updated: 2025-09-25*