# Multi-Model Fraud Detection System using Classical Machine Learning

- This repository contains an end-to-end, industry-aligned fraud detection system built using classical machine learning techniques. The project combines supervised learning models with unsupervised anomaly detection and ensemble logic to identify both known and previously unseen fraudulent transactions in highly imbalanced datasets.

- The system integrates Logistic Regression and Random Forest for learning known fraud patterns, Isolation Forest for anomaly detection, and a rule-based ensemble decision layer to balance fraud recall and precision. A semi-supervised enhancement using pseudo-labeling is also incorporated to improve robustness under limited labeled data scenarios.

- The project follows best practices in data preprocessing, model evaluation, interpretability, and model persistence, making it suitable for real-world applications and data science interviews.

## 📌 Overview
This project implements a real-world fraud detection system using a hybrid approach that combines supervised, unsupervised, ensemble, and semi-supervised learning techniques. The goal is to detect both known and previously unseen fraudulent transactions in highly imbalanced financial datasets.

---

## 📊 Dataset

This project uses the Credit Card Fraud Detection dataset from Kaggle.

Due to GitHub file size limitations, the dataset is not included in this repository.

🔗 Dataset link: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

---

## 🧠 Key Concepts Used
- Supervised Learning (Logistic Regression, Random Forest)
- Unsupervised Learning (Isolation Forest for anomaly detection)
- Ensemble Learning (rule-based voting system)
- Semi-Supervised Learning (pseudo-labeling using anomaly scores)
- Class Imbalance Handling
- Model Evaluation using Precision, Recall, F1-score
- Model Persistence using Joblib

---

## 🏗️ System Architecture
1. Data preprocessing and scaling  
2. Supervised model training  
3. Unsupervised anomaly detection  
4. Hybrid ensemble decision logic  
5. Semi-supervised data augmentation  
6. Model evaluation and persistence  

---

## 📊 Dataset
- Credit Card Fraud Detection Dataset (Kaggle)
- Highly imbalanced dataset with anonymized transaction features

---

## ⚙️ Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook

---

## 📈 Results
The ensemble model significantly improved fraud detection performance:
- Fraud Recall ≈ 72%
- Fraud Precision ≈ 72%
- Macro F1-score ≈ 0.86

This demonstrates the effectiveness of combining supervised and unsupervised learning approaches for fraud detection.

---

## 🧪 Semi-Supervised Enhancement
Isolation Forest was used to identify high-confidence anomalous transactions, which were pseudo-labeled and used to retrain supervised models, improving robustness under limited labeled data scenarios.

---

## 💾 Model Saving
Trained models and preprocessing objects were saved using Joblib for reproducibility and future deployment.

---

## 🚀 Future Improvements
- Cost-sensitive learning
- Real-time inference API using FastAPI
- Drift detection and model retraining
- Dashboard for fraud monitoring

---

## 📎 How to Run
```bash
pip install -r requirements.txt
jupyter notebook

## 👤 Author

**Aishwarya Priydarshni**  
Final Year CSE (Data Science) | Engineering Enthusiast

---

## ⭐ If you found this project useful

Consider giving the repository a ⭐ to show your support!


