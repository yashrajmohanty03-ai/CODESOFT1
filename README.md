# 💳 Credit Card Fraud Detection using Machine Learning

> A Machine Learning based fraud detection system developed to identify fraudulent credit card transactions using Logistic Regression and Random Forest algorithms with SMOTE-based imbalance handling.

---

# 📑 Table of Contents

- [Project Title](#project-title)
- [Brief One Line Summary](#brief-one-line-summary)
- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Tools and Technologies](#tools-and-technologies)
- [Methods](#methods)
- [Key Insights](#key-insights)
- [Model Workflow & Output](#model-workflow--output)
- [Project Structure](#project-structure)
- [How to Run this Project?](#how-to-run-this-project)
- [Results & Conclusion](#results--conclusion)
- [Future Work](#future-work)
- [Author & Contact](#author--contact)

---

<h2 id="project-title">📌 Project Title</h2>

# Credit Card Fraud Detection using Machine Learning

---

<h2 id="brief-one-line-summary">📝 Brief One Line Summary</h2>

A Machine Learning based fraud detection system developed to detect fraudulent credit card transactions using Logistic Regression and Random Forest models with SMOTE imbalance handling and feature scaling techniques.

---

<h2 id="overview">📖 Overview</h2>

This project focuses on detecting fraudulent credit card transactions using supervised Machine Learning algorithms.

The system analyzes transaction patterns and classifies transactions as either genuine or fraudulent. Since fraud datasets are highly imbalanced, SMOTE (Synthetic Minority Oversampling Technique) was used to balance the dataset and improve model performance.

The project includes:

- Data preprocessing
- Feature scaling
- Handling class imbalance using SMOTE
- Model training
- Model evaluation
- Fraud prediction system
- GUI-based fraud detection interface

This project demonstrates how Machine Learning can help financial institutions reduce fraudulent activities and improve transaction security.

---

<h2 id="problem-statement">⚠️ Problem Statement</h2>

Credit card fraud detection is challenging because:

- Fraud transactions are very rare
- Dataset is highly imbalanced
- Traditional systems may fail to detect complex fraud patterns
- Manual fraud investigation is time-consuming

This project aims to:

- Detect fraudulent transactions automatically
- Improve fraud detection accuracy
- Reduce false positives
- Build a scalable fraud detection pipeline
- Assist financial security systems

---

<h2 id="dataset">📂 Dataset</h2>

The dataset used in this project is a credit card transaction dataset containing genuine and fraudulent transactions.

### Dataset Characteristics

- Real-world transaction dataset
- Binary classification problem
- Highly imbalanced dataset
- Numerical anonymized features

### Dataset Features

The dataset contains:

- Time feature
- Transaction amount
- PCA transformed features (V1 to V28)
- Target column:
  - `0` → Genuine Transaction
  - `1` → Fraudulent Transaction

### Dataset Workflow

```text
Raw Transaction Data
        ↓
Data Cleaning
        ↓
Feature Scaling
        ↓
SMOTE Balancing
        ↓
Model Training
        ↓
Fraud Prediction
```

---

<h2 id="tools-and-technologies">🛠️ Tools and Technologies</h2>

## Programming Language

- Python

## Machine Learning Libraries

- Scikit-learn
- Pandas
- NumPy
- imbalanced-learn (SMOTE)

## Visualization Libraries

- Matplotlib
- Seaborn

## GUI Development

- Tkinter

## Model Saving

- Joblib

## Development Tools

- Jupyter Notebook
- VS Code

---

<h2 id="methods">⚙️ Methods</h2>

## 1. Data Preprocessing

- Dataset loading
- Feature & target separation
- Data normalization using StandardScaler
- Train-test split

---

## 2. Handling Class Imbalance

Since fraud transactions are very limited compared to genuine transactions, the project uses:

### SMOTE (Synthetic Minority Oversampling Technique)

Benefits:

- Balances minority fraud class
- Improves model learning
- Reduces model bias toward majority class

---

## 3. Machine Learning Models

### Logistic Regression

- Linear classification algorithm
- Efficient for binary classification
- Fast and interpretable model

### Random Forest Classifier

- Ensemble learning algorithm
- Multiple decision trees
- Better generalization performance
- Reduces overfitting

---

## 4. Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 5. GUI-Based Prediction System

A Tkinter GUI was developed to:

- Accept transaction feature inputs
- Predict fraudulent transactions
- Provide real-time fraud detection results

---

<h2 id="key-insights">📊 Key Insights</h2>

- SMOTE significantly improved fraud class learning
- Random Forest achieved better fraud detection capability
- Feature scaling improved model convergence
- Ensemble methods improved classification robustness
- Machine Learning can effectively automate fraud detection systems

---

<h2 id="model-workflow--output">🖥️ Model Workflow & Output</h2>

## Workflow

```text
Transaction Data
        ↓
Preprocessing & Scaling
        ↓
SMOTE Balancing
        ↓
Model Training
        ↓
Fraud Prediction
        ↓
GUI-Based Detection System
```

---

## 📊 Class Distribution Visualization

The project visualizes:

- Genuine transaction count
- Fraud transaction count
- Dataset imbalance analysis

Example:

| Genuine Transactions | Fraud Transactions |
|---|---|
| Majority Class | Minority Class |

---

## 📈 Model Evaluation

### Confusion Matrix

Used to evaluate:

- True Positives
- True Negatives
- False Positives
- False Negatives

---

### Classification Metrics

| Metric | Description |
|---|---|
| Accuracy | Overall prediction correctness |
| Precision | Fraud prediction correctness |
| Recall | Fraud detection capability |
| F1-Score | Balance between precision & recall |

---

## 🖼️ GUI Prediction System

The Tkinter-based GUI allows users to:

- Enter transaction details
- Detect fraud in real-time
- Display fraud prediction results interactively

---

<h2 id="project-structure">📁 Project Structure</h2>

```bash
project/
│
├── dataset/
│   └── creditcard.csv
│
├── models/
│   ├── fraud_detection_model.pkl
│   └── scaler.pkl
│
├── notebooks/
│   └── cmodel.ipynb
│
├── outputs/
│
├── images/
│
├── requirements.txt
└── README.md
```

---

<h2 id="how-to-run-this-project">🚀 How to Run this Project?</h2>

## Step 1: Clone the Repository

```bash

git clone https://github.com/yashrajmohanty03-ai/credit-card-fraud-detection.git

cd credit-card-fraud-detection
```

---

## Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn joblib
```

---

## Step 3: Run the Jupyter Notebook

```bash
jupyter notebook
```

Open:

```bash
cmodel.ipynb
```

---

## Step 4: Train the Models

Run all notebook cells to:

- Preprocess data
- Apply SMOTE
- Train models
- Evaluate performance
- Save trained models

---

## Step 5: Run the GUI Application

Execute the GUI section in the notebook to launch the fraud detection interface.

---

<h2 id="results--conclusion">📈 Results & Conclusion</h2>

## Results

The project successfully:

- Detected fraudulent credit card transactions
- Handled class imbalance effectively using SMOTE
- Improved fraud classification performance
- Achieved strong prediction accuracy
- Built a GUI-based real-time prediction system

---

## Conclusion

The Credit Card Fraud Detection system demonstrated effective fraud classification performance using Logistic Regression and Random Forest algorithms.

The integration of SMOTE for imbalance handling and feature scaling significantly improved model performance. The project highlights the importance of Machine Learning in financial fraud prevention and transaction security systems.

---

<h2 id="future-work">🔮 Future Work</h2>

Future enhancements include:

- Deep Learning based fraud detection
- Real-time transaction monitoring
- Flask or Streamlit web deployment
- Advanced anomaly detection algorithms
- Model hyperparameter optimization
- Integration with banking APIs
- Cloud deployment

---

<h2 id="author--contact">👨‍💻 Author & Contact</h2>

# Yashraj Mohanty

### Areas of Interest

- Machine Learning
- Deep Learning
- Fraud Detection Systems
- Data Science
- Artificial Intelligence

### Contact

- GitHub: https://github.com/yashrajmohanty03-ai
- LinkedIn: https:// linkedin.com/in/yashraj-mohanty
- Email: yashrajmohanty3@gmail.com

---

<p align="center">
⭐ If you found this project useful, consider giving it a star on GitHub!
</p>