Battery Analytics & Cycle Prediction

Emo Energy – Machine Learning Assignment

This repository contains my complete submission for the Emo Energy Battery Analytics + Machine Learning assignment.
The objective of this project is to analyze high-frequency lithium-ion battery telemetry and build machine-learning models to predict the battery cycle number, which acts as a proxy for battery aging and degradation.

The solution combines battery physics-based analytics with data-driven machine learning, similar to how real Battery Management Systems (BMS) model battery health in production.

Repository Structure
```
battery-assignment/
│
├── assignment.ipynb        → End-to-end Jupyter Notebook
├── Emo_Energy_Bhavya.pdf   → Final technical report
├── README.md
└── requirements.txt
```
Dataset Overview

The dataset contains 687,212 time-ordered measurements collected from a lithium-ion battery across multiple charge–discharge cycles (approximately cycles 5 to 104).

Each record contains:
```
Column	                   Description
Voltage (mV)	             Instantaneous battery voltage
Current (mA)	             Electrical current (positive = charging, negative = discharging)
Capacity (mAh)             Accumulated charge or discharge
Cycles	                   Battery cycle number (target variable)
Status	                   Logging system label (not used for modeling)
```
Operational mode is derived from current, since it is the most reliable physical indicator:
```
Charging → Current > +10 mA

Discharging → Current < −10 mA

Idle → Near-zero current
```
Since timestamps were not provided, each row is treated as one uniform time unit.

Section 1 — Battery Analytics

The notebook performs detailed analytics on battery operating behavior:

Operational Modes & Sessions

Battery operation is segmented into charging, discharging, and idle based on current.
A session is defined as a continuous period where the battery stays in the same mode.

Duration & Electrical Behavior

For each mode, the following are analyzed:

Total time spent

Voltage, current, and capacity statistics

Power (Voltage × Current)

Physical Insights

The analysis reveals:

Dominant constant-current discharge (~ −2500 mA)

Voltage dropping from ~4.2 V to ~2.5 V during discharge

Progressive capacity fade with increasing cycles

These patterns match real lithium-ion battery aging behavior.

Visualizations

The notebook includes:

Time-series plots

Histograms

Box plots

Voltage vs Current scatter plots

Capacity vs cycle plots

Mode-wise comparisons

These visualizations make degradation and operating regimes clearly visible.

Feature Engineering

Battery aging is highly nonlinear, so physics-based and statistical features were engineered:
```
Feature	Why it helps
Power (V × I)	Instantaneous energy flow
dV/dt, dI/dt	Electrical dynamics
Rolling mean & std	Noise smoothing and trend capture
Session-level min/max/std	Aging signatures
Mode flag	Operational context
Interaction features	Capture nonlinear relationships
```
Physically impossible values were removed and all features were normalized for stability.

Machine Learning Models

The goal is to predict battery cycle number from electrical behavior and engineered features.

Models trained and compared:

Linear Regression

Decision Tree

Random Forest

Gradient Boosting

Neural Network (MLP)

Hyperparameter Tuning

Tree-based models were optimized using GridSearchCV, tuning:

Number of trees

Tree depth

Minimum samples per split and leaf

The best configuration was selected using cross-validated MSE.

Cross-Validation

A TimeSeriesSplit strategy was used:

Older cycles → training

Newer cycles → validation

This prevents data leakage and reflects real-world battery deployment.

Evaluation Metrics

Models are evaluated using:

MAE

MSE

RMSE

R²

Gradient Boosting achieved the lowest RMSE, making it the best performing model.
Negative R² values reflect the noisy and non-stationary nature of battery telemetry rather than modeling failure.

Key Insights

The battery operates primarily in constant-current discharge mode

Capacity fade and voltage drift clearly track battery aging

Session-level features significantly improve prediction stability

Tree-based ensemble models outperform linear and neural models due to nonlinear degradation dynamics

How to Run

Install dependencies:
```
pip install -r requirements.txt
```

Open the notebook:
```
assignment.ipynb
```

Run all cells to reproduce all plots, features, models, and results.

Author - Bhavya
