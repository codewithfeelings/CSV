# 📘 Interview Questions & Answers (Power BI + Machine Learning)

---

## 📊 Power BI Interview Questions & Answers

### 1. What is Power BI?  
A business intelligence (BI) tool by Microsoft that allows users to **visualize data, share insights, and create interactive dashboards**.  

---

### 2. Difference between Power BI and Tableau  
- **Power BI:** Easier for beginners, strong Microsoft ecosystem integration, cost-effective.  
- **Tableau:** More advanced visualizations, better handling of very large datasets, higher cost.  

---

### 3. Difference between Power Query and Power Pivot  
- **Power Query:** Used for **data extraction, transformation, and loading (ETL)**.  
- **Power Pivot:** Used for **data modeling, creating relationships, and DAX calculations**.  

---

### 4. What is Power BI Desktop?  
A **Windows application** used for building reports and dashboards. It allows connecting to data sources, modeling data, and creating visualizations.  

---

### 5. What is Power Pivot?  
An **in-memory data modeling engine** in Power BI/Excel that lets you build relationships, use DAX formulas, and analyze large datasets efficiently.  

---

### 6. What is Power Query?  
A **data connection and transformation tool** that cleans, shapes, and prepares raw data before loading it into Power BI.  

---

### 7. What is DAX?  
**Data Analysis Expressions (DAX):** A formula language used in Power BI, Excel Power Pivot, and Analysis Services for creating **calculated columns, measures, and tables**.  

---

### 8. What are Filters in Power BI?  
Filters allow users to **narrow down data** in reports:  
- **Visual-level filter** → Applies to a single chart.  
- **Page-level filter** → Applies to all visuals on a page.  
- **Report-level filter** → Applies to the entire report.  

---

### 9. What are Custom Visuals in Power BI?  
Custom visuals are **user-created or third-party visuals** (from AppSource or developed in-house) that extend Power BI beyond default charts.  
*Example:* Sankey diagram, Word cloud.  

---

### 10. What is Get Data in Power BI?  
A feature used to **connect Power BI to different data sources** (Excel, SQL Server, APIs, cloud services, etc.).  

---

---

## 🤖 Machine Learning Interview Questions & Answers

### 1. What is ML? Types of Machine Learning with Example  
**Machine Learning (ML):** A subset of AI where systems learn patterns from data without explicit programming.  

**Types:**
- **Supervised Learning** → learns from labeled data.  
  *Example:* Predicting house prices using regression.  
- **Unsupervised Learning** → finds hidden patterns in unlabeled data.  
  *Example:* Customer segmentation using clustering.  
- **Reinforcement Learning** → learns by trial and error with rewards/penalties.  
  *Example:* Training a robot to walk.  

---

### 2. Relationship among AI / ML / DL  
- **AI (Artificial Intelligence):** Broad field of making machines intelligent.  
- **ML (Machine Learning):** Subset of AI that uses data-driven learning.  
- **DL (Deep Learning):** Subset of ML using neural networks with multiple layers.  

📌 Hierarchy: **AI ⟶ ML ⟶ DL**  

---

### 3. Difference between Regression and Classification  
- **Regression:** Predicts continuous values.  
  *Example:* Predicting salary.  
- **Classification:** Predicts discrete labels.  
  *Example:* Spam vs. Not Spam email.  

---

### 4. Difference between Classification and Clustering  
- **Classification:** Supervised, requires labeled data.  
- **Clustering:** Unsupervised, groups data without labels.  

---

### 5. What is Dimensionality Reduction? What is PCA?  
- **Dimensionality Reduction:** Process of reducing input variables while preserving important information.  
- **PCA (Principal Component Analysis):** A technique that transforms features into a smaller set of uncorrelated components.  

---

### 6. Explain at least 3 Types of Classification  
1. **Binary Classification** → Two classes (e.g., Male/Female).  
2. **Multi-class Classification** → More than two classes (e.g., Handwritten digit recognition).  
3. **Multi-label Classification** → An instance can belong to multiple classes (e.g., Movie can be Action + Comedy).  

---

### 7. What is Confusion Matrix?  
A performance table showing **actual vs. predicted results**:  

|               | Predicted Positive | Predicted Negative |
|---------------|-------------------|-------------------|
| **Actual Positive** | True Positive (TP) | False Negative (FN) |
| **Actual Negative** | False Positive (FP) | True Negative (TN) |

---

### 8. Precision, Recall, F1-Score  
- **Precision = TP / (TP + FP)** → Correctness of positive predictions.  
- **Recall = TP / (TP + FN)** → Ability to find all positives.  
- **F1-score = 2 × (Precision × Recall) / (Precision + Recall)** → Balance between Precision & Recall.  

---

### 9. What is Regression? Explain Random Error / Mean Squared Error  
- **Regression:** Predicts continuous outcomes.  
- **Random Error:** The difference between observed and true value due to unpredictable factors.  
- **Mean Squared Error (MSE):** Average of squared differences between predicted and actual values.  

---

### 10. Explain 3 Types of Distance Functions in ML  
1. **Euclidean Distance:** Straight-line distance (used in KNN).  
2. **Manhattan Distance:** Sum of absolute differences (city-block distance).  
3. **Cosine Similarity:** Measures angle between two vectors (good for text data).  

---
