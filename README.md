# 🛒 Customer Segmentation using K-Means Clustering

## 📌 Project Overview
This project focuses on segmenting a retail customer dataset based on purchase behavior and demographic attributes using **Unsupervised Machine Learning (K-Means Clustering)**. By analyzing customer profiles based on **Annual Income** and **Spending Score**, this model identifies distinct customer groups to help businesses design targeted marketing strategies and improve customer retention.

---

## 🛠️ Tech Stack & Libraries
* **Language:** Python
* **Environment:** Jupyter Notebook / Google Colab
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (`KMeans`)

---

## 📊 Methodology & Workflow
1. **Data Cleaning & Preprocessing:** 
   * Handled missing values (`dropna`) across demographic and spending attributes.
   * Scaled and selected target features: `Annual Income (k$)` and `Spending Score (1-100)`.
2. **Finding Optimal Clusters:** 
   * Applied the **Elbow Method** (WCSS evaluation) to find the optimal number of segments ($K=5$).
3. **Model Training & Visualization:** 
   * Trained the K-Means algorithm and visualized segments with cluster centroids using Seaborn scatter plots.
4. **Demographics Analysis:** 
   * Computed average metrics (Age, Income, Spending) per cluster to derive business insights.

---

## 💡 Customer Segments & Business Insights

* **Cluster 0 — Target / Potential Customers:** High Income, Low Spending. Needs personalized incentives and premium promotions to boost engagement.
* **Cluster 1 — VIP / Loyalty Customers:** High Income, High Spending. Prime targets for early product access, rewards, and luxury offerings.
* **Cluster 2 — Impulse Buyers:** Low Income, High Spending. Ideal for budget-friendly combo deals and discount-driven campaigns.
* **Cluster 3 — Low-Value Customers:** Low Income, Low Spending. Minimal marketing budget allocation needed.
* **Cluster 4 — Standard / Moderate Customers:** Average Income, Average Spending. Maintained via generic product updates and periodic offers.

---

## 🚀 How to Run the Project
1. Clone the repository:
   ```bash
   git link [https://github.com/radheshyamkr/Customer-Segmentation-KMeans.git](https://github.com/radheshyamkr/Customer-Segmentation-KMeans.git)
