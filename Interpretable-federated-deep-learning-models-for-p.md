# Interpretable federated deep learning models for predicting gait dynamics in biomechanics

**Website:** [https://doi.org/10.11591/ijeecs.v40.i2.pp1087-1099](https://doi.org/10.11591/ijeecs.v40.i2.pp1087-1099)

**Authors:** Shaik, Sayeed Ahamed, Akram, Pasha, Syed, Ziaur Rahman

**Status:** maintained

**Input formats:** NN Model

**Used for:** verification of neural networks

### Description
Accurate prediction of human joint angle dynamics and reliable gait classification are essential for applications in rehabilitation, biomechanics, and clinical monitoring. Traditional machine learning (ML) models trained on centralized data raise concerns about privacy, scalability, and transparency. This study proposes a federated deep learning (DL) framework that integrates privacypreserving model training with interpretable predictions. Specifically, a gated recurrent unit - deep neural network (GRU-DNN) hybrid model is developed for regression of joint angles, while a Long short-term memory - convolutional neural network (LSTM-CNN) hybrid model is designed for binary and multiclass gait classification. The framework is deployed using the federated averaging (FedAvg) algorithm across simulated clients, with each client training locally on its data. To enhance interpretability, the local interpretable modelagnostic explanations (LIME) algorithm is integrated at the client level to generate human-understandable explanations for model predictions. The experimental results demonstrate significant improvements, including a reduction in global mean squared error (GMSE) from 56.16 to 3.31 and an increase in R-squared score from 0.80 to 0.99 for regression, along with classification accuracies of 0.97 (binary) and 0.94 (multi-class). This scalable, privacy-preserving framework bridges the gap between accuracy and transparency, offering impactful applications in biomechanics, healthcare, and personalized medicine.


---
*Last updated: 2025-11-01*