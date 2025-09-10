# Heart Disease Prediction with Machine Learning

## Overview
Can machine learning predict the likelihood of heart disease? In this project,
I built predictive models using the **Heart Disease Dataset** to estimate 
whether a person is at risk of developing heart disease based on clinical
parameters.

---

## Tech Stack
- Python
- Pandas
- Numpy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Steps
1. **Data Cleaning** - removed duplicates, handling missing values.
2. **Model Training** - Logistic Regression and Random Forest.
3. **Evaluation** - accuracy, precision, recall, F1-score, and confusion matrix.
4. **Feature Importance** - identified key factors contributing to heart disease
prediction.

---

## Results
- **Logistic Regression Accuracy:** ~80.3%
- **Random Forest Accuracy:** ~75.4%
- **Top Predictive Features:** Chest Pain (cp), Maximum Heart Rate (thalach), 
Calcium (ca), Oldpeak (ST depression), and Thalassemia (thal).

---

## Notebooks
You can explore the project in different formats:
- **Jupyter Notebook (.ipynb)** - [Open on GitHub](./Heart_Disease_Project.ipynb)
- **HTML Report (.html)** - [View Notebook as HTML](./Heart_Disease_Project.html)

If you want the HTML to open directly in your browser instead of downloading,
you can view through **GitHub Pages** once enabled.

---

## Visuals
Key plots generated in this project include
- Confusion Matrix
- Feature Importance Bar Chart

Example (saved from the notebook):
![Confusion Matrix 1](figures/confusion_matrix_log_reg.png)
![Confusion Matrix 2](figures/confusion_matrix_rf.png)
![Feature Importance](figures/feature_importance.png)

## How to Run
1. Clone this repo:
   '''bash
   git clone https://github.com/illostephanie4/heart_disease_prediction.git
   cd heart_disease_prediction
   '''

2. Install dependencies:
   '''bash
   pip install -r requirements.txt
   '''

3. Run the notebook:
   '''bash
   jupyter notebook Heart_Disease_Project.ipynb
   '''

## Dataset
The dataset is available from https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset

## Future Improvements
- Try advanced models (XGBoost, Neural Networks)
- Hyperparameter tuning for Random Forest
- Deploy model as a web app (Streamlit/Flask
## License
This project is licensed under the MIT License.