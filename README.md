# PCOS Diagnosis using Machine Learning

Compares machine learning classifiers that predict polycystic ovary syndrome (PCOS) from clinical and lifestyle data.

## Data
541 patient records from Kaggle, about 33% with PCOS.

- `data/pcos_clinical_data.xlsx`: main dataset
- `data/pcos_infertility_data.csv`: supplementary file, merged on patient file number (its repeated columns are dropped)

## Method
1. Clean the data and explore it (distributions and correlations).
2. Make a stratified 70/30 train/test split.
3. In a pipeline, impute missing values with the median, scale features and fit the model.
4. Tune with grid search and 10-fold cross-validation (XGBoost RF uses fixed settings).
5. Evaluate on the test set.

## Results

| Model | CV accuracy | Test accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|---|
| Logistic Regression | 90.7% | 90.8% | 0.865 | 0.849 | 0.857 | 0.954 |
| XGBoost RF | 87.8% | 89.6% | 0.846 | 0.830 | 0.838 | 0.934 |
| SVM | 89.7% | 89.0% | 0.857 | 0.792 | 0.824 | 0.945 |
| Random Forest | 90.2% | 89.0% | 0.907 | 0.736 | 0.812 | 0.949 |
| Decision Tree | 84.4% | 85.3% | 0.754 | 0.811 | 0.782 | 0.875 |
| KNN | 88.1% | 87.1% | 0.921 | 0.660 | 0.769 | 0.922 |
| Baseline (always "No PCOS") | 67.2% | 67.5% | 0.000 | 0.000 | 0.000 | 0.500 |

Logistic Regression had the highest cross-validation accuracy, and also the best test recall and F1.

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost mlxtend plotly openpyxl jupyter
jupyter notebook pcos_diagnosis_models.ipynb
```

## Limitations
- Small dataset from a single source, with no external validation.
- A learning project, not a medical diagnostic tool.
