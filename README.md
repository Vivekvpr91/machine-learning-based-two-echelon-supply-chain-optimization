[![Open In Colab](https://colab.research.google.com/drive/1REasXWT4s6coTwRKQHd7n__rZP8rVZsr?usp=sharing)
ML-Integrated Two-Echelon Supply Chain Network Design and Optimization

1. Project Overview

This project integrates Machine Learning (ML) and Mathematical Optimization to support supply chain network design decisions.

A Random Forest Regression model forecasts customer demand, and the predicted demand is used as an input to a Mixed-Integer Linear Programming (MILP) model developed using Pyomo.

2. Project Objectives

Forecast customer demand using historical demand data.

Identify suitable distribution centres.

Allocate customers to distribution centres.

Minimize total supply chain costs.

Consider facility opening, handling, transportation, and capacity constraints.

3. Methodology

Machine Learning: Random Forest Regression

Optimization: Mixed-Integer Linear Programming (MILP)

Python Libraries: NumPy, Pandas, Scikit-learn, Matplotlib, Pyomo, HiGHS

4. Network Structure

5 potential distribution centres

20 customers

36 months of synthetic historical demand data

5. Model Components

Synthetic data generation

Feature engineering and demand forecasting

Forecast evaluation

Demand prediction for the planning period

Supply chain network optimization

Facility selection and customer allocation

Cost and optimization result analysis

6. Data Disclaimer

This project uses synthetically generated data for academic and demonstration purposes. The results should not be interpreted as findings from an actual company's supply chain.

7. How to Run

Open the Jupyter notebook using Google Colab.

Install the required Python libraries.

Run the notebook cells sequentially.

Review the demand forecasting and optimization results.

8. Future Scope

Multi-objective supply chain optimization

Carbon emission minimization

Stochastic demand modelling

Closed-loop supply chain network design

Integration of real-world supply chain datasets

9. Author

Academic project on ML-integrated supply chain network design and optimization

## Optimized Two-Echelon Distribution Network

![Optimized Two-Echelon Distribution Network](images/optimized_two_echelon_network.png)

## Optimization Results

The numerical results of the optimization model are available here:

[Download Optimization Results](results/Two_Echelon_ML_MILP_Results.xlsx)
