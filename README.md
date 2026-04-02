# 🛍️ Customer Segmentation Analysis

Unsupervised machine learning project that segments customers into distinct groups using **K-Means Clustering**, built with **Python**, **Pandas**, and **Matplotlib**.

---

## 📌 Overview

This project applies K-Means clustering to a retail dataset to identify distinct customer personas based on behavioral and transactional patterns. The insights can help businesses design targeted marketing strategies for each customer segment.

---

## 🚀 Features

- 🔍 Exploratory Data Analysis (EDA) on customer transactional data
- 🧹 End-to-end data preprocessing — missing value handling, feature normalization
- 🤖 K-Means clustering to identify distinct customer segments
- 📊 Elbow curve analysis to determine optimal number of clusters
- 🎨 Rich visualizations — scatter plots, heatmaps, cluster distribution charts

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn (K-Means) |
| Visualization | Matplotlib, Seaborn |

---

## 🗂️ Project Structure

```
CustomerSegmentation/
├── data/
│   └── customers.csv           # Raw dataset
├── notebooks/
│   └── segmentation.ipynb      # Main Jupyter Notebook
├── outputs/
│   └── cluster_plots/          # Generated visualizations
├── requirements.txt
└── README.md
```

---

## 📊 Results

The analysis identified **4 distinct customer segments**:

| Cluster | Profile | Strategy |
|---------|---------|----------|
| 0 | High spenders, low frequency | VIP retention offers |
| 1 | Low spenders, high frequency | Loyalty rewards |
| 2 | Occasional high-value buyers | Re-engagement campaigns |
| 3 | Low engagement overall | Win-back discounts |

---

## ⚙️ Setup & Installation

### Prerequisites
- Python 3.8+
- Jupyter Notebook

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/shreyanshbhaik/customer-segmentation.git
   cd customer-segmentation
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook notebooks/segmentation.ipynb
   ```

---

## 📸 Screenshots

> _Add cluster visualizations and plots here_

---

## 🧠 What I Learned

- Applying **unsupervised ML** to a real-world business problem
- **Feature engineering** and preprocessing for clustering algorithms
- Using the **elbow method** to tune K-Means hyperparameters
- Translating cluster outputs into **actionable business insights**

---

## 👤 Author

**Shreyansh Bhaik**  
[LinkedIn](https://linkedin.com/in/shreyansh-bhaik) • [GitHub](https://github.com/shreyanshbhaik)
