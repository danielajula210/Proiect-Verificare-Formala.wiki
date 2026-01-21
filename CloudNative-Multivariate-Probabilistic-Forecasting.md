# Cloud-Native Multivariate Probabilistic Forecasting for Next-Generation Resource Allocation in O-RAN

**Website:** [https://doi.org/10.1109/ACCESS.2025.3648065](https://doi.org/10.1109/ACCESS.2025.3648065)

**Authors:** Kasuluru, Vaishnavi, Blanco Botana, Luis, Vaca Rubio, Cristian Jesús

**Status:** maintained

**Input formats:** -

**Used for:** finding complexity bounds

### Description
Effective resource allocation in telecommunication networks can benefit from accuratedemand forecasting to optimize performance and prevent inefficiencies such as resource over-provisioningor shortages. Traditional forecasting approaches often fail to capture uncertainty and multivariateinterdependencies. This frequently results in suboptimal decision-making, particularly in dynamic, multi-tenant environments such as Open Radio Access Networks (O-RAN). To mitigate this issue, multivariateprobabilistic forecasting provides a more robust approach by capturing the interdependencies among multipleresource time series, including but not limited to PRB, and by providing confidence intervals for predictions,enabling more adaptive and reliable resource management in O-RAN. This paper proposes a cloud-nativeresource allocation framework for O-RAN, integrating advanced probabilistic forecasting models withinRAN Intelligent Controllers (RICs). We implement and evaluate Gaussian Process Vector Autoregression(GPVAR) and Temporal Fusion Transformer (TFT), comparing their performances against multivariateLong Short-Term Memory (LSTM) networks. The proposed solutions are deployed as a containerizedradio application (rApp) and integrated with Swagger&rsquo;s REST API to facilitate network exposure &amp;seamless deployment within the O-RAN framework. Through extensive experiments, we demonstrate thatfor longer time series, TFT provides accurate and reliable forecasts, particularly in dynamic multi-tenantscenarios. In contrast, GPVAR offers better performance and a strong balance between accuracy andcomputational efficiency for shorter time series. Additionally, we investigate low-rank approximations inGPVAR, showing that mid-range rank configurations optimize computational complexity while maintainingpredictive performance. We also analyze the computational trade-offs, showing that TFT incurs highertraining costs but offers faster inference and lower resource overhead compared to GPVAR and LSTM.By bridging theoretical research with practical O-RAN deployment, this work provides a robust foundationfor AI-driven resource management in next-generation networks


---
*Last updated: 2025-12*