# Telecom Customer Churn & Retention Analysis

## 📊 Project Overview
This project analyzes a dataset of 7,043 telecom customers to identify the key drivers of customer churn (attrition). By leveraging Python for data cleaning, exploratory data analysis (EDA), and statistical segmentation, this project uncovers why customers are leaving, calculates the financial impact of churn, and provides data-driven strategies to improve customer retention.

## 🛠️ Tools & Libraries Used
* **Language:** Python
* **Data Wrangling:** Pandas, NumPy
* **Data Visualization:** Seaborn, Matplotlib
* **Environment:** Google Colab / Jupyter Notebook

## 🧹 Data Cleaning & Preparation
Raw customer records contained missing values and incorrect data types. The following preprocessing steps were performed:
* **Data Type Conversion:** Converted `TotalCharges` from an object (text) to a numeric float using `pd.to_numeric()`, forcing blank spaces to `NaN`.
* **Handling Missing Values:** Identified and dropped 11 rows with missing values in `TotalCharges` (representing <0.2% of the dataset).
* **Feature Engineering:** Mapped the target variable `Churn` from categorical text ("Yes"/"No") to binary integers (`1`/`0`) to facilitate statistical calculation.

## 🔍 Key Business Insights

1. **High Baseline Churn:** The company faces an overall churn rate of **26.58%** (1,869 out of 7,032 customers left), which is significantly higher than the industry standard (1.5% - 2.0% annually).
2. **The "Price Premium" Trap:** Churned customers paid a **21.4% higher average monthly bill** ($74.44) compared to retained customers ($61.31), proving that high pricing is a primary churn driver.
3. **The "18-Month" Danger Zone:** Churned customers left at an average tenure of **17.98 months** (approx. 1.5 years), whereas retained customers stay for an average of **37.65 months** (over 3 years).
4. **Financial Impact (LTV Leakage):** Retained customers contribute an average Lifetime Value (LTV) of **$2,555.34** in total charges, while churned customers only contribute **$1,531.80** before leaving. **Every churning customer represents a direct loss of $1,023.54 in LTV.**
5. **High-Risk Segments:** 
   * **Contract Type:** Month-to-month contract customers have a massive churn rate of **over 40%**, compared to 1-year and 2-year contract holders who rarely leave.
   * **Internet Service:** Fiber Optic customers experience churn rates exceeding **40%**, indicating potential service quality issues or price sensitivity relative to basic DSL users.

## 💡 Strategic Recommendations
* **Contract Migration Campaigns:** Implement marketing incentives (discounts/benefits) to transition high-risk month-to-month customers into stable 1-year or 2-year contracts.
* **Proactive Engagement (Months 12–18):** Launch targeted retention outreach, loyalty offers, or contract renewal bonuses before customers hit the 18-month "Danger Zone" bottleneck.
* **Fiber Optic Quality & Pricing Audit:** Conduct a product audit of the Fiber Optic service to determine if the 40%+ churn is driven by technical performance issues (downtime) or billing dissatisfaction.

## 📂 Repository Structure
* `Telco_Customer_Churn_Analysis.ipynb` - The complete Python notebook containing data cleaning, statistical analysis, and Seaborn visualizations.
* `WA_Fn-UseC_-Telco-Customer-Churn.csv` - (Ignored in .gitignore for best practices, download from Kaggle link below).
