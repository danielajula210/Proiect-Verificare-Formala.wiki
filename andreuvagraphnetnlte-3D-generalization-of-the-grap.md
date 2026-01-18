# andreuva/graphnet_nlte: 3D generalization of the graph neural network

**Website:** [https://doi.org/10.5281/zenodo.18275056](https://doi.org/10.5281/zenodo.18275056)

**Authors:** Andres Vicente

**Status:** maintained

**Input formats:** NN Model (Unknown fmt)

**Used for:** verification of neural networks

### Description
🧠 Architecture: From 1D to 3D The core architecture follows the &quot;Encode-Process-Decode&quot; paradigm described in Battaglia et al. (2018) and applied to solar physics by Vicente Arévalo et al. (2022) . 1D Implementation (Paper)  Nodes: Physical properties at a specific depth.  Edges: Connected vertical neighbors in the optical depth scale.  Limitation: Ignores horizontal interactions.   3D Implementation (This Code)  Nodes: Same physical properties, but representing a voxel.  Edges: Connections are defined by a 3D stencil (e.g., k-nearest neighbors or a N-point stencil). Encodes the 3D geometric distance between voxels.  Message Passing: Information propagates primarily vertically (due to stratification) but also horizontally, mimicking 3D radiative transfer effects, and only to the center column, neibourgs are only used for context and not actually predicted.   ✨ Key Features  3D Spatial Awareness: unlike 1D column-by-column approaches, this code treats the atmosphere as a 3D connected graph, accounting for horizontal radiative transfer effects indirectly through learned spatial correlations.  Arbitrary Grids: The Graph Network architecture () allows for variable grids. Nodes can be separated different horizontal distances, better generalizing to different resolution datasets.  Differentiable: The network is fully differentiable, allowing seamless integration into inversion codes for calculation of Response Functions via backpropagation.  Speed: Predicts departure coefficients in milliseconds, offering a speedup factor of  over traditional solvers.   Full Changelog: https://github.com/andreuva/graphnet_nlte/commits/3D_generalization &lt;img width=&quot;1483&quot; height=&quot;1902&quot; alt=&quot;inference_scatter&quot; src=&quot;https://github.com/user-attachments/assets/5f3e620b-6930-4176-a451-5158fcbcb2a3&quot; /&gt; &lt;img width=&quot;1085&quot; height=&quot;1540&quot; alt=&quot;inference_maps&quot; src=&quot;https://github.com/user-attachments/assets/b9c1c038-258d-4d06-b81c-700f35817ded&quot; /&gt; &lt;img width=&quot;1600&quot; height=&quot;2354&quot; alt=&quot;inference_errors&quot; src=&quot;https://github.com/user-attachments/assets/090db088-2954-4825-b8c5-3179eec0197e&quot; /&gt; &lt;img width=&quot;6000&quot; height=&quot;3600&quot; alt=&quot;synthesis_comparison&quot; src=&quot;https://github.com/user-attachments/assets/0b97c6de-0ecc-4180-932f-50fed1b03ce5&quot; /&gt; &lt;img width=&quot;3600&quot; height=&quot;2400&quot; alt=&quot;error_distribution_analysis&quot; src=&quot;https://github.com/user-attachments/assets/46ae7f84-6b3d-4867-b5db-cabd45d61e5f&quot; /&gt;


---
*Last updated: 2026-01-16*