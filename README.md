# 🧑‍🤝‍🧑 Customer Segmentation using K-Means Clustering

## 📌 Project Overview
This project focuses on **customer segmentation** using the **K-Means Clustering algorithm**.

The goal is to group customers into different segments based on their purchasing behavior so that businesses can target them more effectively.

---

## 📊 Dataset
A customer dataset is used containing behavioral and spending information.

### Features:
- Annual Income
- Spending Score
- Age
- Customer ID
- Gender (encoded)

There is **no target variable**, as this is an **unsupervised learning problem**.

---

## ⚙️ Machine Learning Workflow

1. Load dataset  
2. Data cleaning & preprocessing  
3. Exploratory Data Analysis (EDA)  
4. Feature selection (Income, Spending Score)  
5. Feature scaling (Standardization)  
6. Finding optimal clusters using **Elbow Method**  
7. Apply **K-Means Clustering**  
8. Visualize customer segments  

---

## 🧠 Model Used
- K-Means Clustering (Unsupervised Learning)

---

## 📏 Evaluation Method
Since this is unsupervised learning, we evaluate using:
- **Elbow Method (WCSS)**
- Cluster visualization
- Business interpretability of clusters

---

## 📈 Key Insight
- Customers are grouped into different segments such as:
  - High income – high spending (premium customers)
  - High income – low spending (potential target customers)
  - Low income – high spending
  - Low income – low spending
- These segments help in **targeted marketing strategies**

---

## 🛠️ Tech Stack
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 📊 Visualization
- Elbow graph for optimal K selection  
- Scatter plot of customer clusters  
