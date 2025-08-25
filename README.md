# 🔮 Customer Churn Prediction using Deep Learning

This repository contains a deep learning project for **predicting customer churn** using a bank dataset. The aim is to identify customers likely to leave the bank, enabling proactive retention strategies.  

---

## 📂 Project Structure

---

## 📊 Dataset
- **Size:** 10,000 rows × 14 columns  
- **Features:** Customer demographics, account information, and services usage.  
- **Target variable:** `Exited`  
  - `0` → Not Churn  
  - `1` → Churn  

After preprocessing, 11 input features were used for model training.

---

## ⚙️ Preprocessing
- Dropped non-informative columns: `RowNumber`, `CustomerId`, `Surname`.  
- Converted categorical variables (`Geography`, `Gender`) into dummy variables using **One-Hot Encoding**.  
- Standardized numerical features with **StandardScaler**.  
- Split into **Training (80%)** and **Testing (20%)** sets.

---

## 🧠 Model Architecture
Implemented using **TensorFlow & Keras**:

- Input Layer: 11 features  
- Hidden Layer 1: Dense(11, activation = 'sigmoid')  
- Hidden Layer 2: Dense(11, activation = 'sigmoid')  
- Output Layer: Dense(1, activation = 'sigmoid')  
- Optimizer: Adam  
- Loss Function: Binary Cross-Entropy  

---

## 📈 Training
- **Epochs:** 50 (batch_size=256)  
- **Validation Split:** 20% of training data  
- Model performance stabilized with **~84% validation accuracy**.  

---

## 🔎 Evaluation

### Classification Report
| Class | Precision | Recall | F1-Score | Support |
|-------|-----------|--------|----------|---------|
| Not Churn (0) | 0.86 | 0.96 | 0.91 | 1595 |
| Churn (1)     | 0.72 | 0.39 | 0.50 | 405 |

- **Accuracy:** 84%  
- **ROC-AUC:** 0.816  

### ✅ Final Interpretation
- The model performs **very well on the majority class (Not Churn)** with high precision and recall.  
- Performance on the **minority class (Churn)** is weaker due to **class imbalance** (only ~20% churners).  
- While accuracy is high (84%), **recall for churn is low (39%)**, meaning many churners go undetected.  
- For business applications, **recall for churners is more important** than overall accuracy, since missing churners means losing valuable customers.  

---

### 🚀 Next Steps to Improve
1. **Class imbalance handling:** Use class weights or SMOTE to increase churn recall.  
2. **Threshold tuning:** Lower threshold (e.g., 0.35 instead of 0.5) to capture more churners.  
3. **Model architecture:** Try ReLU activations, dropout, and deeper networks.  
4. **Evaluation metrics:** Focus on **Precision, Recall, F1-score, ROC-AUC**, not just accuracy.  
