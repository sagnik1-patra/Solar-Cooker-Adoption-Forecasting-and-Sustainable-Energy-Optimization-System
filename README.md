
# PSO-Based Solar Cooker Adoption Forecasting and Sustainable Energy Optimization System

## 1. Project Overview

The **PSO-Based Solar Cooker Adoption Forecasting and Sustainable Energy Optimization System** is an Artificial Intelligence and Machine Learning-based predictive analytics project designed to analyze historical solar cooker adoption patterns, forecast future adoption trends, and support sustainable energy planning.

The system uses **Particle Swarm Optimization (PSO)** to optimize the hyperparameters of multiple Machine Learning and Deep Learning algorithms. It analyzes district-wise and year-wise solar cooker adoption data to identify trends, improve predictive performance, and generate future adoption forecasts.

The project also incorporates an illustrative resource allocation module to support district-level renewable energy planning.

## 2. Problem Statement

Solar cookers provide an environmentally friendly alternative to conventional cooking fuels. However, understanding their adoption patterns across different districts and predicting future adoption levels can be challenging.

Traditional forecasting techniques may not capture complex relationships in historical adoption data.

This project proposes a PSO-optimized Machine Learning framework to analyze historical solar cooker adoption, predict future trends, compare predictive algorithms, and support sustainable energy planning.

## 3. Project Objectives

- Analyze historical solar cooker adoption data.
- Identify district-wise and year-wise adoption patterns.
- Develop Machine Learning models for adoption forecasting.
- Optimize model hyperparameters using Particle Swarm Optimization.
- Implement a PSO-optimized Artificial Neural Network.
- Compare multiple predictive algorithms.
- Evaluate models using R2, MAE, MSE, RMSE, and SMAPE.
- Generate future solar cooker adoption forecasts.
- Perform district-wise adoption analysis.
- Generate illustrative sustainable energy resource allocation recommendations.
- Save trained models in H5 and PKL formats.
- Generate graphical visualizations and CSV reports.

## 4. Dataset Description

**Dataset Name:** `solarcooker.csv`

**Dataset Format:** CSV

The dataset contains historical solar cooker adoption information organized by district and year.

The preprocessing module converts the original wide-format dataset into a structured long-format dataset suitable for Machine Learning.

### Dataset Features

| Feature | Description |
|---|---|
| District | District name |
| Year | Historical observation year |
| Solar_Cooker_Count | Reported solar cooker count |
| Year_Index | Numerical year representation |
| Previous_Count | Previous observed count |
| Year_Gap | Difference between observation years |
| Historical_Mean | Historical average |
| Historical_Std | Historical standard deviation |
| Historical_Max | Maximum historical count |
| Rolling_Mean_3 | Rolling average |
| Lag_2 | Second previous observation |
| Historical_Change | Historical count difference |
| Historical_Growth_Rate | Historical relative change |
| Historical_Observation_Count | Number of previous observations |

**Target Variable:** `Solar_Cooker_Count`

## 5. Proposed Methodology

The project follows these major steps:

1. Dataset collection and loading.
2. Data cleaning and preprocessing.
3. Wide-to-long dataset transformation.
4. Historical feature engineering.
5. Chronological training, validation, and testing split.
6. Feature encoding and scaling.
7. PSO-based hyperparameter optimization.
8. Machine Learning and ANN model training.
9. Predictive performance evaluation.
10. Future adoption forecasting.
11. District-wise resource allocation analysis.
12. Visualization and result generation.

### Dataset Splitting

| Dataset | Purpose |
|---|---|
| Training | Model training |
| Validation | Hyperparameter optimization |
| Testing | Final performance evaluation |

Default year boundaries:

- Training: Up to 2017.
- Validation: 2018–2019.
- Testing: After 2019.

These boundaries can be modified according to dataset availability.

## 6. Particle Swarm Optimization (PSO)

Particle Swarm Optimization is a population-based optimization algorithm inspired by the collective movement of organisms.

In this project, each particle represents a candidate combination of Machine Learning hyperparameters.

The algorithm searches for optimal configurations using individual and global best solutions.

### Velocity Update Equation

\[
v_i^{t+1}=wv_i^t+c_1r_1(p_i-x_i^t)+c_2r_2(g-x_i^t)
\]

### Position Update Equation

\[
x_i^{t+1}=x_i^t+v_i^{t+1}
\]

Where:

- `v` = Particle velocity.
- `x` = Particle position.
- `w` = Inertia weight.
- `c1` = Cognitive coefficient.
- `c2` = Social coefficient.
- `r1, r2` = Random values.
- `p` = Personal best.
- `g` = Global best.

### Fitness Function

The optimization process minimizes validation Root Mean Squared Error.

\[
RMSE=\sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2}
\]

## 7. PSO Configuration

| Parameter | Value |
|---|---:|
| Swarm Size | 10 |
| Maximum Iterations | 8 |
| Initial Inertia Weight | 0.9 |
| Final Inertia Weight | 0.4 |
| Cognitive Coefficient | 1.5 |
| Social Coefficient | 1.5 |
| Velocity Limit | 0.20 |
| Fitness Function | Validation RMSE |
| Random Seed | 42 |
| ANN Swarm Size | 6 |
| ANN Iterations | 4 |
| ANN Maximum Epochs | 120 |

## 8. Machine Learning Algorithms

The project implements the following algorithms:

| S.No. | Algorithm |
|---:|---|
| 1 | Ridge Regression |
| 2 | Decision Tree |
| 3 | Random Forest |
| 4 | Extra Trees |
| 5 | Gradient Boosting |
| 6 | AdaBoost |
| 7 | Support Vector Regression |
| 8 | K-Nearest Neighbors |
| 9 | XGBoost |
| 10 | Artificial Neural Network |

A Previous Count Baseline is also implemented for comparison.

## 9. Artificial Neural Network

The project includes a PSO-optimized Artificial Neural Network.

### ANN Architecture

1. Input Layer
2. Dense Hidden Layer 1
3. Dropout Layer
4. Dense Hidden Layer 2
5. Dropout Layer
6. Dense Hidden Layer 3
7. Output Layer

### Optimized Parameters

- Number of neurons in hidden layers.
- Dropout rate.
- Learning rate.
- L2 regularization.
- Batch size.

The ANN uses logarithmic target transformation and Early Stopping to improve training stability.

## 10. Model Evaluation Metrics

### R2 Score

Measures how well the model explains the variation in the target variable.

\[
R^2=1-\frac{\sum(y_i-\hat y_i)^2}{\sum(y_i-\bar y)^2}
\]

### Mean Absolute Error (MAE)

\[
MAE=\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat y_i|
\]

### Mean Squared Error (MSE)

\[
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
\]

### Root Mean Squared Error (RMSE)

\[
RMSE=\sqrt{MSE}
\]

### Symmetric Mean Absolute Percentage Error (SMAPE)

\[
SMAPE=\frac{100}{n}\sum_{i=1}^{n}
\frac{2|y_i-\hat y_i|}{|y_i|+|\hat y_i|}
\]

Higher R2 and lower error metrics generally indicate better predictive performance.

**Note:** R2 multiplied by 100 is displayed in the accuracy graph. It is not classification accuracy.

## 11. System Visualizations

The project generates multiple visualizations to analyze model performance, optimization behavior, and adoption trends.

### 11.1 Accuracy Graph

The accuracy graph compares the testing R2 percentage of different predictive models.

It helps identify the model that explains the greatest proportion of variation in solar cooker adoption.

![PSO Accuracy Graph](pso_accuracy_graph.png)

### 11.2 Feature Correlation Heatmap

Displays correlations between numerical features and historical adoption variables.

**File:** `pso_heatmap.png`

### 11.3 Model Comparison Graph

Compares the MAE and RMSE values of different Machine Learning models.

**File:** `pso_comparison_graph.png`

### 11.4 Comprehensive Results Graph

Displays R2, MAE, MSE, and RMSE.

**File:** `pso_results_graph.png`

### 11.5 PSO Convergence Graph

Displays changes in global best validation RMSE across optimization iterations.

**File:** `pso_convergence_graph.png`

### 11.6 Best Model Convergence

Shows global best and average swarm RMSE for the selected model.

**File:** `pso_best_model_convergence.png`

### 11.7 Optimization Improvement Graph

Compares the initial best fitness and final best fitness.

**File:** `pso_optimization_improvement_graph.png`

### 11.8 Actual vs Predicted Graph

Compares actual solar cooker counts with predicted values.

**File:** `pso_predictions_graph.png`

### 11.9 Prediction Scatter Graph

Displays actual and predicted values against the perfect prediction reference line.

**File:** `pso_prediction_scatter_graph.png`

### 11.10 Residual Graph

Visualizes differences between actual and predicted values.

**File:** `pso_residual_graph.png`

### 11.11 Error Distribution Graph

Displays the distribution of prediction residuals.

**File:** `pso_error_distribution_graph.png`

### 11.12 District-wise Adoption Graph

Displays historical solar cooker counts across districts.

**File:** `pso_district_adoption_graph.png`

### 11.13 Year-wise Adoption Graph

Displays historical solar cooker adoption trends over time.

**File:** `pso_yearly_adoption_graph.png`

### 11.14 District-Year Heatmap

Displays adoption patterns across districts and years.

**File:** `pso_district_year_heatmap.png`

### 11.15 ANN Training Graphs

- `pso_training_loss_graph.png`
- `pso_training_mae_graph.png`
- `pso_ann_validation_rmse_graph.png`

### 11.16 Future Forecast Graph

Displays historical adoption trends and experimental future predictions.

**File:** `pso_forecast_graph.png`

### 11.17 Future Forecast Heatmap

Displays district-wise predicted adoption for future years.

**File:** `pso_future_forecast_heatmap.png`

### 11.18 Resource Allocation Graph

Displays illustrative district-wise solar cooker allocation recommendations.

**File:** `pso_resource_allocation_graph.png`

## 12. Future Adoption Forecasting

The system uses recursive forecasting to estimate future solar cooker adoption over five years.

For every forecast year:

1. Historical observations are collected.
2. Historical features are generated.
3. The trained PSO model generates a prediction.
4. The prediction is added to the historical series.
5. The updated series is used for the next forecast.

The forecasting module generates:

- District-wise future predictions.
- Year-wise predicted adoption totals.
- Future adoption trends.
- District-wise forecast heatmaps.

Forecasts are experimental estimates based on historical data and should not be interpreted as verified adoption targets.

## 13. Sustainable Energy Resource Allocation

The project incorporates an illustrative resource allocation module.

It combines normalized forecast values and historical adoption gaps.

### Priority Score

\[
Priority_i=0.6F_i+0.4G_i
\]

Where:

- F = Normalized forecast value.
- G = Historical adoption gap.

The priority scores are converted into allocation weights.

An illustrative budget of 1,000 solar cookers is distributed among districts using the largest-remainder method.

This is a heuristic resource allocation scenario, not a validated economic optimization model.

## 14. AIS vs PSO vs Original ML Comparison

The project supports comparison with previously generated Original ML and AIS results.

The comparative analysis includes:

- Original Machine Learning.
- Artificial Immune System (AIS).
- Particle Swarm Optimization (PSO).

### Comparative Metrics

| Metric | Preferred Direction |
|---|---|
| R2 Score | Higher |
| MAE | Lower |
| MSE | Lower |
| RMSE | Lower |
| SMAPE | Lower |

The comparison module generates CSV files and graphs when the corresponding original and AIS result files are available.

For rigorous comparison, all algorithms should use identical dataset splits and comparable computational budgets.

## 15. Model Saving and Configuration Files

### H5 Model

`pso_solar_cooker_model.h5`

Stores the trained PSO-optimized Artificial Neural Network.

### PKL Model

`pso_solar_cooker_model.pkl`

Stores:

- Trained Machine Learning models.
- Best model information.
- Optimized hyperparameters.
- Preprocessing pipeline.
- ANN preprocessing information.
- Evaluation results.
- Historical data.
- Prediction information.
- Optimization history.

### YAML Configuration

`pso_config.yaml`

Stores dataset information, PSO parameters, model configurations, and evaluation results.

### JSON Configuration

`pso_config.json`

Stores machine-readable model metadata and project configuration.

## 16. Project Directory Structure

```text
Solar Cooker Adoption Forecasting and Sustainable Energy Optimization System/
│
├── solarcooker.csv
│
├── pso_solar_cooker_model.h5
├── pso_solar_cooker_model.pkl
├── pso_config.yaml
├── pso_config.json
│
├── pso_processed_dataset.csv
├── pso_results.csv
├── pso_predictions.csv
├── pso_best_model_summary.csv
│
├── pso_optimization_results.csv
├── pso_convergence_history.csv
├── pso_best_parameters.csv
├── pso_optimization_improvement.csv
│
├── pso_accuracy_graph.png
├── pso_heatmap.png
├── pso_comparison_graph.png
├── pso_results_graph.png
├── pso_convergence_graph.png
├── pso_best_model_convergence.png
├── pso_optimization_improvement_graph.png
├── pso_predictions_graph.png
├── pso_prediction_scatter_graph.png
├── pso_residual_graph.png
├── pso_error_distribution_graph.png
│
├── pso_district_adoption_graph.png
├── pso_yearly_adoption_graph.png
├── pso_district_year_heatmap.png
│
├── pso_training_loss_graph.png
├── pso_training_mae_graph.png
├── pso_ann_validation_rmse_graph.png
│
├── pso_future_forecast.csv
├── pso_forecast_graph.png
├── pso_future_forecast_heatmap.png
│
├── pso_resource_allocation.csv
├── pso_resource_allocation_graph.png
│
├── pso_district_rankings.csv
├── pso_yearly_adoption.csv
├── pso_yearly_predictions.csv
├── pso_district_predictions.csv
│
└── pso_ann_training_history.csv
```

Additional comparison files are generated when original ML and AIS results are available.

## 17. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Scikit-learn | Machine Learning |
| XGBoost | Gradient boosting |
| TensorFlow | Deep Learning |
| Keras | Neural Network development |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Pickle | Model serialization |
| HDF5 | ANN model storage |
| YAML | Configuration management |
| JSON | Structured metadata |

## 18. Installation Requirements

Install Python 3.10 or later.

Install the required libraries:

```bash
pip install pandas numpy scikit-learn tensorflow xgboost matplotlib seaborn pyyaml h5py
```

The PSO algorithm is implemented from scratch, so a separate PSO library is not required.

## 19. How to Execute the Project

### Step 1: Download the Dataset

Place `solarcooker.csv` inside the project directory.

### Step 2: Configure Dataset Path

```python
DATASET_PATH = r"C:\Users\sagni\Downloads\Solar Cooker Adoption Forecasting and Sustainable Energy Optimization System\solarcooker.csv"
```

### Step 3: Install Dependencies

```bash
pip install pandas numpy scikit-learn tensorflow xgboost matplotlib seaborn pyyaml h5py
```

### Step 4: Run the Python Program

Open Jupyter Notebook and execute the complete PSO implementation.

### Step 5: Monitor Optimization

The system displays:

- PSO iteration progress.
- Best validation RMSE.
- Optimized hyperparameters.
- Model evaluation results.

### Step 6: Access Generated Files

All generated models, configuration files, graphs, and CSV reports are saved in the project directory using the `pso_` prefix.

## 20. Applications

1. Renewable Energy Adoption Analysis.
2. Solar Cooker Distribution Planning.
3. Sustainable Energy Research.
4. District-wise Adoption Forecasting.
5. Renewable Energy Policy Analysis.
6. Historical Energy Utilization Analysis.
7. Solar Cooking Technology Promotion.
8. Sustainable Development Planning.
9. District-level Resource Allocation Studies.
10. Predictive Analytics for Renewable Energy Programs.

## 21. Advantages

- Automated hyperparameter optimization using PSO.
- Supports multiple Machine Learning algorithms.
- Includes an optimized Artificial Neural Network.
- Uses chronological dataset splitting.
- Generates district-wise adoption predictions.
- Supports historical and future trend analysis.
- Provides comprehensive performance visualizations.
- Saves reusable models in H5 and PKL formats.
- Generates YAML and JSON configuration files.
- Supports comparison with AIS and Original ML.
- Includes an illustrative resource allocation framework.

## 22. Limitations

- Performance depends on historical data quality.
- Limited historical observations may affect generalization.
- External factors such as income, solar irradiation, fuel prices, and government incentives are not included.
- Recursive forecasting may accumulate errors.
- Resource allocation uses illustrative assumptions.
- Optimization results can vary with random initialization.
- Further validation is required before real-world deployment.

## 23. Future Enhancements

- Integration of solar irradiation data.
- Incorporation of population and household statistics.
- Integration of socioeconomic indicators.
- Comparison with Genetic Algorithms.
- Development of hybrid PSO-AIS optimization.
- Implementation of advanced time-series forecasting.
- Uncertainty estimation for future predictions.
- Interactive analytical dashboards.
- GIS-based district visualization.
- Web-based renewable energy decision-support platform.
- Multi-objective optimization of adoption, cost, and environmental impact.

## 24. Expected Outcomes

The project aims to generate:

- PSO-based predictive analytics framework.
- Optimized Machine Learning models.
- PSO-optimized Artificial Neural Network.
- Comparative model evaluation reports.
- Historical adoption analysis.
- District-wise and year-wise predictions.
- Experimental five-year adoption forecasts.
- Illustrative resource allocation results.
- Reusable H5 and PKL models.
- YAML and JSON configuration files.
- Comprehensive graphical and CSV reports.

Actual model performance and forecast reliability must be established through experiments on the supplied dataset.

## 25. Conclusion

The **PSO-Based Solar Cooker Adoption Forecasting and Sustainable Energy Optimization System** provides an integrated framework for analyzing historical solar cooker adoption and forecasting future trends using Machine Learning and Deep Learning.

By incorporating Particle Swarm Optimization, the system automates hyperparameter selection and enables comparative evaluation of multiple predictive algorithms.

The integration of adoption analysis, district-wise forecasting, performance visualization, and illustrative resource allocation provides a foundation for data-driven renewable energy research and sustainable energy planning.

## 26. Project Information

| Field | Details |
|---|---|
| Project Name | PSO-Based Solar Cooker Adoption Forecasting and Sustainable Energy Optimization System |
| Domain | Artificial Intelligence and Renewable Energy |
| Subdomain | Machine Learning and Predictive Analytics |
| Optimization Algorithm | Particle Swarm Optimization |
| Learning Approach | Supervised Learning |
| Problem Type | Regression and Forecasting |
| Dataset | solarcooker.csv |
| Target Variable | Solar_Cooker_Count |
| Deep Learning Model | Artificial Neural Network |
| Model Formats | H5 and PKL |
| Configuration Formats | YAML and JSON |
| Programming Language | Python |

### Keywords

Solar Cooker Adoption, Renewable Energy, Sustainable Energy, Particle Swarm Optimization, PSO, Machine Learning, Deep Learning, Artificial Neural Network, Adoption Forecasting, Hyperparameter Optimization, Resource Allocation, Predictive Analytics.
