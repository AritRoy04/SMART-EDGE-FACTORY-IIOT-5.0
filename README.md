# Smart Edge Factory: An AI-Driven Industrial IoT Ecosystem for Industry 5.0

An AI-driven Industrial Internet of Things (IIoT) research project
exploring predictive maintenance through sensor-data analysis and
**Mamba State Space Model (SSM)**-based Remaining Useful Life (RUL)
prediction.

The experimental work uses the **NASA C-MAPSS FD001** turbofan engine
dataset. The broader Smart Edge Factory concept proposes an Edge--Cloud
architecture for intelligent industrial monitoring.

> **Scope clarification:** The reported experiments validate the
> dataset-based RUL prediction pipeline on NASA C-MAPSS FD001. Physical
> factory deployment and deployment on edge hardware have not been
> experimentally validated.

## Overview

Industrial equipment produces multivariate sensor data during operation.
Analysing these measurements over time can help estimate equipment
degradation and support predictive maintenance.

This project investigates a data-driven RUL prediction pipeline and
presents it within a proposed Industry 5.0-oriented IIoT architecture.

## Dataset

-   **Dataset:** NASA C-MAPSS FD001
-   **Domain:** Simulated turbofan engine degradation
-   **Data:** Multiple operating cycles, 3 operational settings, and 21
    sensor measurements
-   **Task:** Estimate Remaining Useful Life (RUL)

The dataset may need to be obtained separately. Refer to its official
documentation for access terms and attribution requirements.

## Implemented Methodology

1.  **Data acquisition** -- use the NASA C-MAPSS FD001 dataset.
2.  **Preprocessing** -- organize the data and identify/remove constant
    sensor features.
3.  **Feature scaling** -- apply Min-Max normalization to selected
    features.
4.  **Exploratory Data Analysis (EDA)** -- examine sensor correlations,
    distributions, and trends.
5.  **PCA** -- use Principal Component Analysis for exploratory analysis
    and visualization.
6.  **Clustering analysis** -- use K-Means and DBSCAN to explore
    sensor-data groupings and density-based noise points.
7.  **Sequence modelling** -- use Mamba SSM to model temporal patterns
    in sensor sequences and estimate RUL.
8.  **Optimization and evaluation** -- train the model using AdamW and
    evaluate predictions with regression metrics.

### Min-Max Normalization

Selected sensor features are transformed using:

`X' = (X - X_min) / (X_max - X_min)`

Constant features are removed during preprocessing so they do not create
a zero denominator during scaling.

### Role of the Main Techniques

  -----------------------------------------------------------------------
  Technique                           Role in this project
  ----------------------------------- -----------------------------------
  Min-Max normalization               Scales selected sensor features to
                                      a common range

  PCA                                 Supports exploratory analysis and
                                      visualization

  K-Means                             Explores centroid-based groupings
                                      in sensor data

  DBSCAN                              Explores density-based clusters and
                                      noise observations

  Mamba SSM                           Models sensor sequences for RUL
                                      prediction

  AdamW                               Optimizes the trainable parameters
                                      of the Mamba model
  -----------------------------------------------------------------------

**Important:** PCA, K-Means, and DBSCAN are supporting analysis
techniques. They are not claimed as direct inputs to the Mamba
prediction model.

## Experimental Results

The reported evaluation results on the FD001 setup are:

  Metric                                Result
  ----------------------------------- --------
  Mean Squared Error (MSE)               98.79
  Root Mean Squared Error (RMSE)          9.94
  Mean Absolute Error (MAE)               7.39
  R² (coefficient of determination)     0.9742

-   **MSE** measures the average squared difference between predicted
    and actual RUL values.
-   **RMSE** expresses the root mean squared prediction error in the
    target's original unit.
-   **MAE** measures the average absolute prediction error.
-   **R²** measures the proportion of variance in the evaluated target
    values explained by the model.

**R² = 0.9742 is not 97.42% accuracy.** It is the coefficient of
determination for a regression task.

## Proposed Architecture

The broader Smart Edge Factory concept places industrial machines and
sensor nodes within an IIoT network, with an edge node for local data
handling and an Edge--Cloud architecture for industrial analytics.

In a potential deployment, edge processing could support local analysis
and timely alerts, while cloud infrastructure could support storage and
broader analysis.

The architecture is a proposed framework. The current reported
experiment does not establish real-world edge-device performance or
measured improvements in latency, bandwidth, or energy consumption.

## Limitations

-   Experimental evaluation is based on NASA C-MAPSS FD001.
-   The complete framework has not been deployed in a physical factory.
-   Edge-hardware deployment and real-time latency, bandwidth, and
    energy measurements have not been reported.
-   Direct comparative results against LSTM, GRU, or other regression
    baselines have not been reported.
-   Digital Twin, Federated Learning, Incremental Learning, and
    Reinforcement Learning are possible future extensions, not
    implemented components of the reported pipeline.

## Future Work

-   Evaluate the approach on additional C-MAPSS subsets and real
    industrial sensor datasets.
-   Compare Mamba with LSTM, GRU, and regression baselines under
    consistent experimental conditions.
-   Deploy and test the pipeline on suitable edge hardware.
-   Measure latency, bandwidth use, energy consumption, and robustness
    under practical operating conditions.
-   Investigate Digital Twin and advanced learning approaches as future
    extensions.

## Repository Contents

The exact scripts, notebooks, model checkpoints, and data files depend
on the contents of this repository. Consult the repository file tree for
the available implementation. Do not assume the NASA C-MAPSS dataset is
included.

## Research Context

**Research title:** "Smart Edge Factory: An AI-Driven Industrial IoT
Ecosystem for Industry 5.0."

The work was presented at the **IEEE 2nd International Conference on
Advances in Signal Processing, Power, Communication and Computing
(ASPCC-2026)**.

For formal citation, use the final published conference-paper details
when available.

## Acknowledgements

The project uses the NASA C-MAPSS FD001 benchmark dataset for
experimental RUL prediction research. Consult the dataset's official
documentation for the appropriate dataset citation and usage conditions.

## Disclaimer

This repository describes a research prototype and its reported
experimental evaluation. The results should not be interpreted as
evidence of validated real-time operation in a production factory or on
edge hardware.
