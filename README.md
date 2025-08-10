## Customer Segmentation for Online Retail

This project performs customer segmentation using RFM (Recency, Frequency, Monetary) analysis and clustering techniques. It is designed to help an online retail store better understand its customers and improve targeted marketing strategies.

---

### Project Objective

Segment customers based on their purchase behavior to enable personalized marketing strategies. This is achieved through data cleaning, RFM feature engineering, normalization, clustering with K-Means, and customer profiling.

---

### Business Context

* **Company Type**: UK-based online retail store
* **Business Goal**: Segment customers to identify high-value clients, one-time buyers, and low-engagement groups
* **Definition of Success**: Actionable customer segments that can inform marketing strategies

---

### Project Structure

```
Customer-Segmentation-for-a-Retail-Store/
|
├── data/
│   └── OnlineRetail.xlsx
│
├── notebooks/
│   └── Customer-Segmentation-for-a-Retail-Store.ipynb
│
├── README.md
└── segmentation_report.pdf
```

---

### Workflow Summary

1. **Data Collection & Setup**

   * Load dataset (`online_retail.xlsx`)

2. **Data Cleaning**

   * Drop rows with null values in these columns : `InvoiceNo` , `InvoiceDate`, `Quantity`, `CustomerID`, `UnitPrice` 
   * Convert `InvoiceDate` to datetime
   * Remove canceled orders (`InvoiceNo` starting with 'C')
   * Filter out negative `Quantity` or `UnitPrice`
   * Remove duplicates

3. **Feature Engineering: RFM**

   * **Recency**: Days since last purchase
   * **Frequency**: Number of transactions
   * **Monetary**: Total spend (`Quantity * UnitPrice`)

4. **Normalization**

   * Apply `StandardScaler` to RFM values

5. **Clustering**

   * Use **K-Means** with Elbow & Silhouette method for optimal `k`

6. **Cluster Profiling**

   * Analyze average RFM scores, size per cluster
   * Label clusters with descriptive names
   * Visualize using PCA

7. **Business Recommendations**

   * Propose marketing strategies for each cluster

### Key Technologies

* Python, Pandas
* Scikit-learn (clustering, scaling)
* Matplotlib, Seaborn (visualizations)
* Jupyter Notebooks (EDA and analysis)

### Deliverables

* Well-documented notebooks
* Clean GitHub repository
* PDF report with findings and visualizations

