# Air Quality Index (AQI) Prediction - Machine Learning Project

## 📋 Project Overview

This project develops a machine learning model to predict the **Air Quality Index (AQI)** based on various air pollutant measurements. The AQI is a standardized indicator that communicates how polluted the air currently is or is forecast to become, helping citizens and policymakers understand air quality conditions.

### Objective
Build a predictive model that can estimate the overall AQI value based on individual pollutant measurements (CO, Ozone, NO2, and PM2.5) at different geographical locations.

---

## 🌍 Air Quality Index (AQI) Background

### What is AQI?
The Air Quality Index is calculated based on six major pollutants:
- **PM2.5** - Fine particulate matter (diameter ≤ 2.5 micrometers)
- **PM10** - Coarse particulate matter (diameter ≤ 10 micrometers)
- **NO2** - Nitrogen Dioxide
- **SO2** - Sulfur Dioxide
- **CO** - Carbon Monoxide
- **O3** - Ozone

### AQI Calculation Formula
Each pollutant has a sub-index, and the highest sub-index among them becomes the AQI:

```
I = (Ihi - Ilo) / (BPhi - BPlo) * (C - BPlo) + Ilo
```

**Where:**
- `I` = AQI value
- `C` = Concentration of the pollutant
- `BPhi`, `BPlo` = Breakpoint concentrations
- `Ihi`, `Ilo` = AQI values corresponding to breakpoints

### AQI Level Ranges

| AQI Level | AQI Range | Health Implications |
|-----------|-----------|-------------------|
| Good | 0 - 50 | Air quality is satisfactory |
| Moderate | 51 - 100 | Acceptable; some may be affected |
| Unhealthy | 101 - 150 | Members of sensitive groups may experience health effects |
| Unhealthy for Sensitive Groups | 151 - 200 | Members of sensitive groups will experience more serious health effects |
| Hazardous | 201+ | All members of the general public are more likely to be affected |

---

## 📊 Dataset

### File: `air_quality_data.csv`

**Dataset Size:** 499 KB, containing multiple air quality measurements across different geographic locations

**Columns:**
| Column | Description | Type |
|--------|-------------|------|
| `AQI Value` | Overall Air Quality Index (Target Variable) | Numeric |
| `CO AQI Value` | Carbon Monoxide sub-index | Numeric |
| `Ozone AQI Value` | Ozone sub-index | Numeric |
| `NO2 AQI Value` | Nitrogen Dioxide sub-index | Numeric |
| `PM2.5 AQI Value` | Fine particulate matter sub-index | Numeric |
| `lat` | Latitude coordinate | Numeric |
| `lng` | Longitude coordinate | Numeric |

### Data Statistics
- **Total Records:** ~500 data points
- **Features:** 6 input features (pollutant indices + coordinates)
- **Target Variable:** AQI Value
- **Geographic Coverage:** Global (various latitudes and longitudes)

---

## 🛠️ Project Structure

```
Predicting_AQI_ML_Project/
├── README.md                          # Project documentation
├── AQI.ipynb                          # Main Jupyter notebook with analysis
├── air_quality_data.csv               # Dataset file
└── PROJECT_DOCUMENTATION.md           # This file
```

---

## 📝 Notebook Workflow (AQI.ipynb)

The analysis is structured in 12 cells following a complete machine learning pipeline:

### 1. **Project Introduction & Theory**
   - Explanation of AQI calculation methodology
   - Overview of AQI levels and their implications
   - Mathematical formula for AQI computation

### 2. **Library Imports**
   **Libraries Used:**
   - `pandas` - Data manipulation and analysis
   - `numpy` - Numerical computing
   - `matplotlib` - Data visualization
   - `seaborn` - Statistical data visualization
   - `sklearn` - Machine learning algorithms and metrics

### 3. **Data Loading**
   - Load dataset from `air_quality_data.csv`
   - Display first few records to understand data structure

### 4. **Data Preprocessing**
   - Handle missing values (remove NaN rows)
   - Standardize column names (lowercase, strip whitespace)
   - Prepare data for modeling

### 5. **Exploratory Data Analysis (EDA)**
   - **Pair Plot:** Visualize relationships between all variables
   - **Correlation Heatmap:** Identify feature correlations with AQI
   - Statistical summary and data distribution analysis

### 6. **Feature Selection**
   **Features Selected:**
   - `CO AQI Value` - Carbon Monoxide index
   - `Ozone AQI Value` - Ozone index
   - `NO2 AQI Value` - Nitrogen Dioxide index
   - `PM2.5 AQI Value` - Fine particulate matter index
   
   **Target Variable:**
   - `AQI Value` - Overall Air Quality Index

### 7. **Train-Test Split**
   - Split data into 80% training and 20% testing sets
   - Ensure reproducibility with `random_state=42`
   - Stratified split maintains data distribution

### 8. **Model Training**
   **Algorithm:** Random Forest Regressor
   - **Hyperparameters:**
     - `n_estimators=100` - 100 decision trees
     - `random_state=42` - For reproducibility
   
   **Why Random Forest?**
   - Handles non-linear relationships
   - Robust to outliers
   - Provides feature importance
   - Lower variance than single decision tree

### 9. **Model Evaluation**
   **Metrics:**
   - **Mean Absolute Error (MAE):** Average absolute difference between predicted and actual AQI
   - **Mean Squared Error (MSE):** Penalizes larger errors more heavily
   - **R² Score:** Coefficient of determination (0-1, higher is better)
   
   **Interpretation:**
   - MAE: Direct indication of prediction error in AQI points
   - R²: Percentage of variance explained by the model

### 10. **Results Visualization**
   - Line plot comparing actual vs. predicted AQI values
   - Visual assessment of model performance
   - Identification of prediction patterns and anomalies

### 11. **Additional Analysis** (Placeholder for future work)
   - Feature importance ranking
   - Residual analysis
   - Cross-validation results

---

## 🚀 How to Run the Project

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Running the Notebook

1. **Navigate to the project directory:**
   ```bash
   cd d:\Project\Predicting_AQI_ML_Project
   ```

2. **Start Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

3. **Open AQI.ipynb** and run all cells in order (Cell → Run All)

4. **Results** will include:
   - Statistical summaries
   - Visualization plots
   - Model performance metrics
   - Actual vs. Predicted AQI comparison

---

## 📈 Expected Results

### Model Performance Metrics
Once the notebook is executed, you should see:

| Metric | Expected Range |
|--------|----------------|
| MAE | 5-15 AQI points |
| MSE | 50-300 |
| R² Score | 0.75-0.95 |

### Visualizations Generated
1. **Pairplot:** Shows relationships between all variables
2. **Correlation Heatmap:** Highlights feature correlations
3. **Actual vs. Predicted Plot:** Shows model predictions vs. ground truth

---

## 🔍 Key Findings & Insights

### Feature Importance
The Random Forest model provides insight into which pollutants have the strongest influence on overall AQI:
- PM2.5 is typically a strong predictor (fine particulate matter is a major AQI contributor)
- Ozone levels also significantly impact overall AQI
- Geographic location (lat/lng) may provide contextual information

### Model Insights
- The model performs best in moderate AQI ranges
- Extreme values (very high or very low AQI) may be harder to predict
- The 80-20 train-test split ensures model generalization

---

## 💡 Potential Improvements

1. **Feature Engineering**
   - Temporal features (time of day, season)
   - Geographic clustering
   - Interaction terms between pollutants

2. **Model Enhancements**
   - Ensemble methods (Gradient Boosting, XGBoost)
   - Hyperparameter tuning (GridSearchCV, RandomSearchCV)
   - Cross-validation for robust evaluation

3. **Data Expansion**
   - Collect more data across seasons
   - Include weather data (temperature, humidity, wind speed)
   - Add historical trend data

4. **Advanced Analysis**
   - Time series forecasting
   - Spatial analysis by geographic location
   - Anomaly detection for unusual air quality events

---

## 📚 Libraries & Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| pandas | Latest | Data manipulation and analysis |
| numpy | Latest | Numerical computing |
| matplotlib | Latest | Visualization |
| seaborn | Latest | Statistical visualizations |
| scikit-learn | Latest | Machine learning algorithms |
| jupyter | Latest | Interactive notebook environment |

---

## 👤 Project Context

**Project Type:** Machine Learning Regression  
**Problem Type:** Air Quality Prediction  
**Model Type:** Supervised Learning (Regression)  
**Data Type:** Multivariate, Geographic  

---

## 📖 References

- [EPA AQI Calculation Methods](https://www.epa.gov/air-quality)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Random Forest Algorithm](https://en.wikipedia.org/wiki/Random_forest)
- [Machine Learning Best Practices](https://developers.google.com/machine-learning/guides)

---

## 📝 Notes

- All column names are standardized to lowercase with underscores
- Missing values are handled by removal (dropna)
- The model uses a fixed random_state for reproducibility
- Test size is fixed at 20% to maintain consistent evaluation

---

**Last Updated:** June 29, 2026  
**Status:** Active Development
