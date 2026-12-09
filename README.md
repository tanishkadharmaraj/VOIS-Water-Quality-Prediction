# Water Quality Prediction and Analysis

## VOIS AI/ML Internship – Major Project

### 1. Project Overview

Water quality is an important factor in determining whether water is safe for human consumption. This project uses Machine Learning techniques to analyze water quality parameters and predict whether a given water sample is potable or non-potable.

The project involves data preprocessing, exploratory data analysis, model development, performance evaluation, and water potability prediction.

### 2. Project Objectives

- Analyze different physical and chemical water quality parameters.
- Perform exploratory data analysis to identify patterns and relationships.
- Develop machine learning classification models to predict water potability.
- Compare model performance using appropriate evaluation metrics.
- Identify important features influencing model predictions.

### 3. Dataset Description

The project uses the provided Water Potability dataset.

- Total records: 3,276
- Total columns: 10
- Input features: 9
- Target variable: Potability

**Features:**

| Feature | Description |
|---|---|
| pH | Acidity or alkalinity of water |
| Hardness | Water hardness |
| Solids | Total dissolved solids |
| Chloramines | Chloramine concentration |
| Sulfate | Sulfate concentration |
| Conductivity | Electrical conductivity |
| Organic_carbon | Organic carbon concentration |
| Trihalomethanes | Trihalomethane concentration |
| Turbidity | Water clarity measurement |
| Potability | Target variable (0 = Non-potable, 1 = Potable) |

### 4. Technologies and Libraries Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

### 5. Project Workflow

**A. Data Preprocessing**
- Dataset inspection using Pandas.
- Missing value identification.
- Duplicate record checking.
- Preparation of data for model training.

**B. Exploratory Data Analysis**
- Potability distribution analysis.
- Correlation heatmap.
- Feature distribution histograms.
- Boxplot analysis for identifying potential outliers.
- Comparison of water quality parameters across potability classes.

**C. Machine Learning Models**

Three classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

Balanced versions of the models were also experimented with to address class imbalance.

**D. Model Evaluation**

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

**E. Prediction and Model Saving**

The trained Random Forest pipeline was saved using Joblib and subsequently loaded to demonstrate sample predictions.

### 6. Model Performance

The following are the results obtained from the experiments:

| Model | Accuracy |
|---|---:|
| Logistic Regression | 60.98% |
| Decision Tree | 59.60% |
| Random Forest | 66.31% |
| Balanced Logistic Regression | 52.44% |
| Balanced Decision Tree | 59.45% |
| Balanced Random Forest | 66.62% |

The Random Forest model achieved the highest accuracy among the evaluated models.

However, accuracy alone does not determine model reliability. Recall and F1-score were also considered, particularly because identifying potable water samples is important.

### 7. Feature Importance

Feature importance analysis was performed using the trained Random Forest model to understand the relative contribution of different water quality parameters.

The analysis showed that pH, Sulfate, Hardness, Chloramines, and Solids were among the most important features in the model.

### 8. Repository Structure

```text
VOIS-Water-Quality-Prediction/
│
├── VOIS_Water_Quality_Prediction.ipynb
├── water_potability.csv
├── feature_importance.png
├── correlation_heatmap.png
├── sample_prediction_results.xls
├── water_quality_random_forest.pkl
├── README.md
└── requirements.txt
```

### 9. How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/tanishkadharmaraj/VOIS-Water-Quality-Prediction.git
```

2. Navigate to the project directory:

```bash
cd VOIS-Water-Quality-Prediction
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `VOIS_Water_Quality_Prediction.ipynb` and execute the cells.

### 10. Conclusion

This project demonstrates the application of supervised machine learning algorithms in water quality analysis and potability prediction.

Through exploratory data analysis, model development, and performance evaluation, the project highlights how data-driven techniques can assist in understanding water quality characteristics and predicting water potability.

### 11. Future Scope

- Develop a web-based water quality prediction application.
- Integrate IoT sensors for continuous water quality monitoring.
- Explore advanced machine learning and deep learning algorithms.
- Improve prediction performance using larger and more diverse datasets.
- Incorporate explainable AI techniques for better model interpretability.

---

**Project:** Water Quality Prediction and Analysis  
**Programme:** VOIS AI/ML Internship  
**Project Type:** Major Project
