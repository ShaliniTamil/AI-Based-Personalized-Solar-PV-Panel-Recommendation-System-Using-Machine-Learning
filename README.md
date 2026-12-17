# **I-Based Personalized Solar PV Panel Recommendation System Using Machine Learning**


# **Project Overview:**
This project analyzes solar PV panel data and builds a machine learning-based system to estimate panel prices and recommend suitable solar panels based on a user's purpose, state, and budget.

# **Objective**
To develop a machine learning system that predicts solar panel prices using panel specifications and related location details.
To recommend suitable solar PV panels based on the user's selected purpose, state, and budget, helping them compare available options.

# **Dataset Description**
The dataset contains 1,200 records and 12 attributes related to solar PV panels.

## **Dataset Attributes**
| Attribute | Description |
|---|---|
| Manufacturer | Solar panel manufacturer or brand |
| Model_Name | Solar panel model identifier |
| Panel_Type | Type of solar panel |
| Wattage | Power output of the panel in watts |
| Efficiency | Panel energy conversion efficiency |
| Temperature_Coefficient | Change in panel performance with temperature |
| Warranty_Years | Warranty period in years |
| Price | Solar panel price in Indian rupees |
| Solar_Irradiance | Solar irradiance value for the location |
| Average_Temperature | Average temperature of the location |
| State | Indian state associated with the record |
| Purpose | Intended usage of the solar panel |

# **Technologies Used**
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab
  
# **Project Workflow**
1. Load and inspect the solar panel dataset.
2. Perform data quality checks and exploratory data analysis (EDA).
3. Encode categorical features using one-hot encoding.
4. Use Price as the target variable and prepare the input features.
5. Split the data into 80% training and 20% testing sets.
6. Train and compare Random Forest Regressor, Decision Tree Regressor, and K-Nearest Neighbors (KNN) Regressor.
7. Select the best-performing model based on test-set evaluation.
8. Recommend matching solar panels based on user-selected purpose, state, and budget, ranking the results by efficiency.
   
# **Machine Learning Models and Results**

| Model | MAE (₹) | RMSE (₹) | R² Score |
|---|---:|---:|---:|
| Random Forest Regressor | 660 | 881 | 0.983 |
| Decision Tree Regressor | 898 | 1,226 | 0.967 |
| KNN Regressor | 2,608 | 3,354 | 0.753 |

Best Model: Random Forest Regressor, with a test R² score of approximately 98.3%.

# **Recommendation Process**
The user provides:
- Purpose
- State
- Budget (₹)
  
# **The system filters the dataset using these inputs and displays up to five matching panels, ranked by efficiency. The recommendation output includes manufacturer, model, panel type, wattage, efficiency, price, and warranty.**

# **How to Run**

1. Install the required libraries:pip install pandas numpy matplotlib seaborn scikit-learn jupyter openpyxl
2. Open the project notebook in Jupyter Notebook or Google Colab.
3. Update the dataset file path in the dataset-loading cell to the location of your CSV file.
4. Run the notebook cells in order.
Notes
- The notebook expects a CSV dataset named solar_panel_dataset.csv; make sure the file is available at the path configured in the notebook.
- The reported model metrics are the results documented in this project notebook.
- Recommendations are limited to records available in the dataset and should be treated as dataset-based suggestions, not verified live market quotations.
