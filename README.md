# Heart Disease Diagnosis - ML Playground

This repository is dedicated to learning, implementing, and comparing various Machine Learning algorithms using `scikit-learn` to predict and diagnose heart disease. 

Each algorithm is implemented in a separate Jupyter Notebook.

## 📊 Dataset
The project uses the **Heart Disease Dataset** (from the UCI Machine Learning Repository or Kaggle), which contains patient medical records (age, sex, chest pain type, blood pressure, cholesterol, etc.) to predict the presence of heart disease.

## 📂 Project Structure
- `data/`: Contains raw and preprocessed data.
- `notebooks/`: Step-by-step implementation of EDA and ML algorithms.
  - `00_eda_data_preprocessing.ipynb`: Exploratory Data Analysis & Feature Engineering.
  - `01_naive_bayes.ipynb`
  - `02_k_nearest_neighbors.ipynb`
  - `03_decision_tree.ipynb`
  - `04_k_means.ipynb`
  - `05_support_vector_machine.ipynb`
  - `06_random_forest.ipynb`
  - `07_adaboost.ipynb`
  - `08_gradient_boosting.ipynb`
  - `09_xgboost.ipynb`
  - `0x_model_evaluation_comparison.ipynb`: Final comparison using Metrics (Accuracy, Precision, Recall, F1-Score, ROC-AUC).

## 🛠️ Tech Stack & Libraries
- Python 3.x
- Pandas & NumPy (Data Manipulation)
- Matplotlib & Seaborn (Data Visualization)
- Scikit-learn (Machine Learning Pipeline & Metrics)
- Jupyter Notebook

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/khanhlinh-jnf/heart-disease-diagnosis-sklearn.git
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open Jupyter Notebook and start exploring!
   ```bash
   jupyter notebook
   ```