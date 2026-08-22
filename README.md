# Customer Segmentation using K-Means Clustering

## 📌 Overview

This project uses **unsupervised learning** to segment customers based on their demographic characteristics, purchasing behavior, website activity, and response to previous marketing campaigns.

The objective is to identify meaningful customer groups that can help businesses develop **more targeted marketing strategies** instead of using the same approach for all customers.

---

## 🎯 Objectives

- Identify distinct customer segments based on behavioral and demographic characteristics.
- Reduce the dimensionality of the feature space using **Principal Component Analysis (PCA)**.
- Apply **K-Means clustering** to group customers with similar characteristics.
- Evaluate the clustering structure using the **Elbow Method** and **Silhouette Score**.
- Profile and interpret the resulting customer segments.
- Derive actionable marketing insights from the identified segments.

---

## 📊 Dataset

The dataset contains customer-level information covering:

- Demographic characteristics
- Income
- Household composition
- Product spending
- Purchase channels
- Website activity
- Previous marketing campaign responses
- Customer complaints and recency

After preprocessing and feature engineering, **25 numerical features** were used for clustering.

---

## ⚙️ Methodology

### 1. Feature Engineering

Three aggregate features were created to capture broader customer behavior:

- **TotalSpend** — total spending across product categories
- **TotalPurchases** — total purchases across web, catalog, and store channels
- **TotalCampaignResponses** — number of previously accepted marketing campaigns

These features provide more interpretable measures of customer value and campaign engagement.

### 2. Data Preprocessing

- Selected numerical variables for clustering
- Removed identifier and non-informative variables
- Handled missing values using **median imputation**
- Standardized features using **StandardScaler**

### 3. Dimensionality Reduction

**PCA (Principal Component Analysis)** was applied to reduce the dimensionality of the dataset.

- Original features: **25**
- Principal components retained: **9**
- Variance retained: **75.75%**

PCA also improved the clustering quality compared with clustering directly on the standardized features.

### 4. Choosing the Number of Clusters

The **Elbow Method** and **Silhouette Score** were used to evaluate different values of \(k\).

The silhouette score for \(k=3\) after PCA was:

**0.3291**

Although \(k=2\) had a slightly higher silhouette score, the \(k=3\) solution produced more meaningful and actionable customer segments.

Therefore:

> **Final number of clusters = 3**

### 5. K-Means Clustering

K-Means clustering was applied to the 9 retained principal components.

Final cluster distribution:

| Cluster | Customers | Percentage |
|--------:|----------:|-----------:|
| Cluster 0 | 245 | 10.94% |
| Cluster 1 | 1,181 | 52.72% |
| Cluster 2 | 814 | 36.34% |

---

## 📈 Results

### Cluster 0 — High-Value, Campaign-Responsive

**Key differentiating features:**

- `AcceptedCmp5`
- `AcceptedCmp1`
- `AcceptedCmp2`
- `TotalCampaignResponses`
- `AcceptedCmp4`

This segment represents customers who are highly responsive to previous marketing campaigns. Combined with their high spending and income levels, they represent a **valuable and receptive customer group**.

### Cluster 1 — Lower-Value, Low-Response

**Key differentiating features:**

- `Kidhome`
- `NumWebVisitsMonth`
- `Complain`
- `NumDealsPurchases`
- `Teenhome`

This is the largest customer segment. Customers in this group tend to have more children or teenagers at home, higher website activity, and greater deal-oriented purchasing behavior. Their relatively low spending and campaign response indicate a **lower-value, less-engaged segment**.

### Cluster 2 — High-Value, Low-Response

**Key differentiating features:**

- `MntFruits`
- `MntFishProducts`
- `MntSweetProducts`
- `NumCatalogPurchases`
- `TotalSpend`

This segment consists of customers with relatively high overall spending and strong purchasing activity, particularly across several product categories. However, they show considerably lower campaign responsiveness than Cluster 0.

This makes them an important group for **more targeted marketing strategies**.

---

## 🔍 Key Findings

### 1. Customer value and campaign responsiveness are different dimensions

The analysis identified two high-value segments:

- **Cluster 0:** High-value + highly campaign-responsive
- **Cluster 2:** High-value + low campaign response

This suggests that simply identifying high-spending customers is not enough. Marketing strategies should also consider **campaign responsiveness**.

### 2. A large proportion of customers are lower-value

Cluster 1 represents approximately **52.7% of the customer base** and has substantially lower spending than the other segments.

This group may benefit from targeted incentives, discounts, and engagement strategies.

### 3. Campaign-responsive customers form a distinct segment

Cluster 0 represents around **10.9% of customers**, but its strong campaign response makes it particularly valuable for targeted promotions and customer retention.

### 4. PCA improved clustering quality

For \(k=3\):

| Approach | Silhouette Score |
|---|---:|
| Without PCA | 0.2675 |
| With PCA | **0.3291** |

PCA therefore provided a more compact representation that resulted in better-defined clusters.

---

## 📊 Visualizations

The project includes:

- PCA explained variance plots
- Elbow curve
- Silhouette score comparison
- 2D PCA cluster visualization
- 3D PCA cluster visualization
- Cluster profile visualization
- Feature-based word clouds for cluster interpretation

---

## 🧠 Business Insights

The identified segments suggest different marketing approaches:

| Segment | Suggested Strategy |
|---|---|
| **High-Value, Campaign-Responsive** | Prioritize targeted promotions and loyalty campaigns |
| **Lower-Value, Low-Response** | Use discounts and engagement-focused offers |
| **High-Value, Low-Response** | Develop personalized campaigns to improve responsiveness |

The key insight is that **high customer value does not necessarily imply high marketing responsiveness**. Separating these dimensions allows for more targeted customer engagement.

---

## 🛠️ Technologies Used

- **Python**
- **Pandas**
- **NumPy**
- **Scikit-learn**
- **Matplotlib**
- **Seaborn**
- **WordCloud**
- **Jupyter Notebook**

### Techniques

- Feature Engineering
- Median Imputation
- Standardization
- PCA
- K-Means Clustering
- Elbow Method
- Silhouette Analysis
- Cluster Profiling
