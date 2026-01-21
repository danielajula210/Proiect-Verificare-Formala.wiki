# Neural approaches to SAT solving: Design choices and interpretability

**Website:** [https://doi.org/10.1016/j.ijar.2025.109609](https://doi.org/10.1016/j.ijar.2025.109609)

**Authors:** Mojžíšek, David, Hůla, Jan, Ziwei, Li

**Status:** maintained

**Input formats:** NN Model

**Used for:** verification of neural networks

### Description
Publication type: Journal Article (J) This article was published in International Journal of Approximate Reasoning under a CC BY 4.0 license. In this contribution, we provide a comprehensive evaluation of graph neural networks applied to Boolean satisfiability problems, accompanied by an intuitive explanation of the mechanisms enabling the model to generalize to different instances. We introduce several training improvements, particularly a novel closest assignment supervision method that dynamically adapts to the model&rsquo;s current state, significantly enhancing performance on problems with larger solution spaces. Our experiments demonstrate the suitability of variable-clause graph representations with recurrent neural network updates, which achieve good accuracy on SAT assignment prediction while reducing computational demands. We extend the base graph neural network into a diffusion model that facilitates incremental sampling and can be effectively combined with classical techniques like unit propagation. Through analysis of embedding space patterns and optimization trajectories, we show how these networks implicitly perform a process very similar to continuous relaxations of MaxSAT, offering an interpretable view of their reasoning process. This understanding guides our design choices and explains the ability of recurrent architectures to scale effectively at inference time beyond their training distribution, which we demonstrate with test-time scaling experiments.


---
*Last updated: 2026-03-XX*