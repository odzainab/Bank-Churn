# European Bank Customer Churn & Retention Analysis

_Understanding why customers leave and how banks can proactively reduce churn._

---

## Quick Look

- **Customer Base:** 10,000 retail banking customers across France, Germany, Spain  
- **Churn Rate:** Significant risk among inactive members and single-product holders  
- **High-Risk Segments:** Inactive customers, low balances (<€20K), single-product owners, medium credit scores (500–699)  
- **Tools Used:** SQL (data cleaning & transformation), Power BI (visualization & risk scoring)  
- **Dataset:** [View Dataset](#)  
- **Interactive Dashboard:** [View Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMjc5ODE4YWMtYTQ1Yy00NzYwLTg3MGUtZmE4NTQzMTIyZTg5IiwidCI6IjdlMGI1ZmNmLTEyYzQtNGVmZi05NmI2LTQ2NjRmMjVkYzdkYSIsImMiOjEwfQ%3D%3D)
- **Full Analysis:**[Medium](https://medium.com/@odzainab1/from-churn-analysis-to-retention-strategy-a-risk-based-assessment-of-customer-attrition-in-a-85b6ae6da023?postPublishedType=repub)

---

## Introduction

Churn in banking is silent but costly. Accounts go inactive, balances decline, and engagement drops often before the bank realizes. This project analyzes **10,000 European retail banking customers** to uncover the signals behind attrition, including demographic, behavioral, and financial patterns.  

The goal: move from reactive reporting to proactive retention by prioritizing customers at risk and optimizing engagement strategies.

---

## Business Objective

- Identify key **churn drivers** and high-risk customer segments  
- Quantify **financial exposure** associated with potential churn  
- Develop a **risk-based framework** to guide retention strategies and reduce lost revenue  

---

## Dataset & Tools

**Customer Attributes:**  
- Demographics: Age, Gender, Geography  
- Relationship & Tenure: Tenure, Number of Products, Active Member Status  
- Financial Indicators: Balance, Credit Score, Estimated Salary  
- Target Variable: Exited (1 = churned, 0 = retained)  

**Tools Used:**  
- SQL: Data cleaning, outlier detection, categorization, validation  
- Power BI: KPI calculations, interactive visualizations, risk scoring  

---

## Methodology

1. **Data Cleaning & Preparation:**  
   - Checked for duplicates, missing values, and outliers  
   - Categorized age, tenure, balances, and credit scores  
   - Structured dataset for segmentation and visualization  

2. **Rule-Based Risk Scoring:**  
   - Deterministic model assigning **25 points per risk indicator** (Inactive, Single Product, Low Balance, Low Credit Score)  
   - Total score ranges 0–100; higher scores = higher churn risk  

3. **Customer Segmentation:**  
   - Low, Medium, High, and Monitor Exposure groups based on financial engagement and churn likelihood  

---
## Data Visuaization
<img width="1345" height="727" alt="Screenshot 2026-02-16 131758" src="https://github.com/user-attachments/assets/f7707028-8345-4f31-af3c-f05efe592881" />
<img width="1331" height="721" alt="Screenshot 2026-02-16 131742" src="https://github.com/user-attachments/assets/bb02a666-3848-4997-8618-fbdac72eac64" />


## Key Insights

- **Demographics & Behavior:**  
  - 30–45-year-olds are the largest customer base with moderate churn  
  - Females have slightly higher churn than males  
  - German customers exhibit the highest churn rates  

- **Financial Exposure & Engagement:**  
  - Single-product and inactive customers show the highest churn risk  
  - High-balance (>€60K) customers, though valuable, still show significant churn  
  - Multi-product ownership correlates with stronger retention  

- **Risk-Based Prioritization:**  
  - Medium exposure segment (high churn risk, moderate balance) needs immediate retention focus  
  - High-value customers require personalized wealth management and loyalty strategies  

---

## Recommendations

1. **Re-engage Inactive Customers:** Target with personalized offers and follow-ups  
2. **Cross-Sell Products:** Encourage single-product customers to adopt more banking products  
3. **Premium Services for High-Balance Customers:** Wealth management, investment advisory  
4. **Credit-Building & Financial Literacy Programs:** Support medium credit score or low-balance customers  
5. **Gender-Specific Financial Products:** Engage female customers with tailored offerings  
6. **Localized Strategies:** Focus on high-churn geographies like Germany  
7. **Long-Tenure Loyalty Programs:** Reward and retain customers with 7+ years  
8. **Personalized Data-Driven Offers:** Leverage customer behavior for targeted campaigns  
9. **Multi-Product Bundles:** Incentivize customers to hold multiple products  
10. **Regular Feedback & Surveys:** Capture pain points before churn occurs  

---

## Limitations

- Missing or inaccurate data points  
- Correlation ≠ causation  
- External market changes may influence churn  
- Limited customer satisfaction metrics  
- High cost of personalized services and scaling challenges  
- Historical data lacks predictive capabilities  

---
