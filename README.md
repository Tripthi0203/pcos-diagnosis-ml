# 🩺 PCOS Diagnosis using Machine Learning

Predicting **polycystic ovary syndrome (PCOS)** from clinical and lifestyle data by comparing six machine learning models.

[Open In Colab](https://colab.research.google.com/github/Tripthi0203/pcos-diagnosis-ml/blob/main/pcos_diagnosis_models.ipynb)

## ✨ Highlights

- 🏆 **Best model:** Logistic Regression
- 🎯 **Test accuracy:** 90.8%
- 🔍 **Recall:** 84.9% of PCOS cases in the test set were detected
- 📈 **ROC-AUC:** 0.954

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| 💻 Language | Python |
| 🧮 Data handling | pandas, NumPy, openpyxl |
| 🤖 Machine learning | scikit-learn, XGBoost |
| 📊 Visualisation | Matplotlib, Seaborn, mlxtend |
| 📓 Environment | Jupyter Notebook, Google Colab |

## 🧠 Skills demonstrated

- 🧹 Data cleaning and merging
- 🔎 Exploratory data analysis and correlation study
- ⚙️ Leakage-free preprocessing with pipelines (imputation and scaling)
- 🎛️ Hyperparameter tuning with grid search and cross-validation
- 📏 Model evaluation with precision, recall, F1, ROC-AUC and confusion matrices

## 🤖 Models used

Logistic Regression · XGBoost Random Forest · Support Vector Machine · Random Forest · Decision Tree · K-Nearest Neighbours

## 📂 Data

541 patient records from Kaggle, about 33% with PCOS.

- `data/pcos_clinical_data.xlsx`: main dataset
- `data/pcos_infertility_data.csv`: supplementary file, merged on patient file number (its repeated columns are dropped)

## 🔄 Workflow

```mermaid
flowchart LR
    A[Clean and explore] --> B[70/30 stratified split]
    B --> C[Impute and scale]
    C --> D[Tune with 10-fold CV]
    D --> E[Evaluate on test set]
```

XGBoost Random Forest uses fixed settings rather than grid search.

## 📊 Model comparison

**F1 score on the test set** (higher is better)

```mermaid
xychart-beta
    x-axis ["LogReg", "XGBoost RF", "SVM", "Random Forest", "Decision Tree", "KNN"]
    y-axis "F1 score" 0 --> 1
    bar [0.857, 0.838, 0.824, 0.812, 0.782, 0.769]
```

| Model | CV accuracy | Test accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|---|
| 🥇 Logistic Regression | 90.7% | 90.8% | 0.865 | 0.849 | 0.857 | 0.954 |
| 🥈 XGBoost RF | 87.8% | 89.6% | 0.846 | 0.830 | 0.838 | 0.934 |
| 🥉 SVM | 89.7% | 89.0% | 0.857 | 0.792 | 0.824 | 0.945 |
| Random Forest | 90.2% | 89.0% | 0.907 | 0.736 | 0.812 | 0.949 |
| Decision Tree | 84.4% | 85.3% | 0.754 | 0.811 | 0.782 | 0.875 |
| KNN | 88.1% | 87.1% | 0.921 | 0.660 | 0.769 | 0.922 |
| Baseline (always "No PCOS") | 67.2% | 67.5% | 0.000 | 0.000 | 0.000 | 0.500 |

Medals rank the models by F1 score.

## 🔭 Future Scope & Project Extensions

The current project establishes a machine learning baseline for PCOS prediction. It can be extended in several directions to improve model interpretability, robustness and practical applicability.

- 🧠 **Explainable AI (XAI):** Integrate SHAP and LIME to identify and interpret the clinical and lifestyle features contributing to model predictions.
- 🎯 **Feature selection and engineering:** Explore feature importance, feature selection techniques and additional derived clinical indicators to improve predictive performance.
- ⚖️ **Class imbalance handling:** Experiment with SMOTE, undersampling and class-weight adjustments to improve the detection of PCOS cases.
- 🤖 **Advanced model development:** Explore ensemble learning, stacking classifiers and more extensive hyperparameter optimization.
- 🌍 **External validation:** Evaluate model performance on independent datasets representing diverse patient populations to assess generalizability.
- 💻 **Interactive deployment:** Develop a web-based application using Streamlit or Flask to demonstrate model predictions through a user-friendly interface.
- 📊 **Prediction interpretability:** Present prediction probabilities and influential features to make model outputs easier to understand.

These extensions aim to move the project from comparative model experimentation towards a more interpretable, robust and research-oriented prediction framework.

## 🚀 How to run

```bash
git clone https://github.com/Tripthi0203/pcos-diagnosis-ml.git
cd pcos-diagnosis-ml
pip install pandas numpy matplotlib seaborn scikit-learn xgboost mlxtend openpyxl jupyter
jupyter notebook pcos_diagnosis_models.ipynb
```

In Colab, first upload both data files into a folder named `data`.

## ⚠️ Limitations

- Small dataset from a single source, with no external validation.
- A learning project, **not** a medical diagnostic tool.