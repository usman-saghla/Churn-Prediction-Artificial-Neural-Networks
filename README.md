# 🧠 Customer Churn Prediction using Artificial Neural Network  

This project builds and trains an **Artificial Neural Network (ANN)** to predict customer churn based on demographic and financial data. The goal is to identify which customers are likely to leave a bank and understand the key drivers influencing their decisions.  

The notebook also includes an **interactive data visualization dashboard** that provides insights into customer behavior and churn patterns using **Plotly**.  

---

## 📋 Project Overview  

Customer retention is a critical part of business success. Using historical customer data, this project aims to predict whether a customer will **churn (exit)** or **stay** with the company.  

The pipeline includes:  
1. Data loading and exploration  
2. Interactive visual analysis  
3. Data preprocessing and encoding  
4. ANN model design, training, and evaluation  
5. Model performance visualization and interpretation  

---

## 🚀 Features  

### 🔍 Data Exploration  
- Clean and descriptive overview of the **Churn Modelling** dataset.  
- Insights into the relationship between features like geography, gender, age, balance, and churn status.  

### 📊 Interactive Visualization  
Modern, responsive charts built with **Plotly**:
- **Churn distribution** – view proportions of churned vs retained customers.  
- **Geography breakdown** – analyze which countries show higher churn rates.  
- **Gender-based churn** – explore churn trends between male and female customers.  
- **Age distribution** – visualize how age correlates with customer churn.  
- **Correlation heatmap** – examine feature relationships and their impact on churn.  

### 🧩 Model Development  
- Fully connected **Artificial Neural Network** built with Keras and TensorFlow.  
- Trains on encoded and scaled numerical data.  
- Uses **ReLU** activation for hidden layers and **Sigmoid** for output.  
- Optimized with **Adam** optimizer and binary cross-entropy loss.  

### 📈 Model Evaluation  
- Tracks training **accuracy** and **loss** across epochs.  
- Evaluates performance on test data using metrics such as **accuracy**, **confusion matrix**, and **classification report**.  
- Optionally visualized using interactive plots for better interpretability.  

---

## 🗂️ Dataset  

**File:** `Churn_Modelling.csv`  
**Rows:** 10,000  
**Columns:** 14  

Key attributes include:  

| Feature | Description |
|----------|-------------|
| CustomerId | Unique customer ID |
| Geography | Country (France, Spain, Germany) |
| Gender | Male/Female |
| Age | Age of the customer |
| Balance | Bank account balance |
| CreditScore | Credit rating |
| Tenure | Number of years with the bank |
| NumOfProducts | Number of bank products used |
| HasCrCard | Whether the customer has a credit card |
| IsActiveMember | Whether the customer is active |
| EstimatedSalary | Estimated salary |
| Exited | Target variable (1 = churned, 0 = retained) |

---

## ⚙️ Tech Stack  

- **Python 3.10+**  
- **Pandas** – data manipulation  
- **NumPy** – numerical operations  
- **Plotly** – interactive visualization  
- **Matplotlib / Seaborn** – optional static visualization  
- **TensorFlow / Keras** – neural network modeling  
- **Scikit-learn** – preprocessing and metrics  

---

## 🧠 Model Architecture  

A simple feed-forward **Artificial Neural Network (ANN)** was used:  

| Layer | Type | Activation | Units |
|--------|-------|-------------|--------|
| Input | Dense | ReLU | 6 |
| Hidden | Dense | ReLU | 6 |
| Output | Dense | Sigmoid | 1 |

The model predicts the probability of a customer churning based on their profile.  

---

## 📉 Performance Metrics  

After training for multiple epochs, the ANN achieves:  
- **Accuracy:** ~84% (depending on hyperparameters and random seed)  
- **Precision and Recall:** Balanced performance for both churned and retained customers  
- **Confusion Matrix:** Visual breakdown of correct vs incorrect predictions  

---

## 🖼️ Visualization Preview  

Interactive insights include:  
- Hoverable bar charts and violin plots for churn trends.  
- Zoomable correlation heatmap for feature analysis.  
- Interactive plots for model training accuracy and loss (optional extension).  

---

## 🧩 How to Run  

1. **Clone this repository**  
   ```bash
   git clone https://github.com/yourusername/Customer-Churn-ANN.git
   cd Customer-Churn-ANN
