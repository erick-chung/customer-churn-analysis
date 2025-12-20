# Telecom Customer Churn Analysis

**Predictive modeling and business strategy to reduce customer attrition**

[📘 View Full Analysis Notebook →](notebooks/churn_analysis.ipynb)

---

## Overview

This project analyzes telecom customer data to identify churn drivers and build a predictive model for proactive retention. Using Python and logistic regression, I developed an end-to-end analytics workflow—from data cleaning and exploration to modeling and actionable business recommendations—designed to help telecom providers reduce revenue loss and improve customer lifetime value.

**Key Deliverables:**
- Churn prediction model (81% accuracy, 0.85 AUC)
- Data-driven retention strategies targeting 15-25% churn reduction
- Customer risk segmentation for targeted interventions

---

## Business Problem

Customer churn directly impacts revenue and profitability. For telecom companies, acquiring new customers costs 5-7x more than retaining existing ones, making churn reduction a critical business priority.

**Questions Addressed:**
- What customer characteristics drive churn?
- Can we predict which customers are at risk of leaving?
- What interventions will have the highest impact on retention?

---

## Dataset

**Source:** Telco Customer Churn Dataset (Kaggle)  
**Records:** 7,043 customers  
**Features:** 21 (demographics, services, contract type, billing, tenure)  
**Target:** Churn (binary)

---

## Methodology

### 1. Data Preparation
- Cleaned 7,043 customer records
- Handled missing values and data type conversions
- Removed duplicates and encoded categorical variables

### 2. Exploratory Analysis
- Analyzed churn patterns by contract type, tenure, services, and pricing
- Created visualizations to identify high-risk segments
- Discovered critical retention windows (first 12 months)

### 3. Feature Engineering
- Created `num_services` (total services per customer)
- Engineered `has_autopay` indicator
- Segmented tenure into lifecycle groups

### 4. Predictive Modeling
- Built logistic regression model for interpretability
- Achieved 81% accuracy and 0.85 AUC-ROC
- Generated churn probability scores for customer risk segmentation

### 5. Business Recommendations
- Translated insights into actionable retention strategies
- Prioritized initiatives by expected impact
- Identified high-risk customers for immediate intervention

---

## Key Findings

| Insight | Detail |
|---------|--------|
| **Overall Churn Rate** | 26.5% of customers |
| **Top Risk Factor** | Month-to-month contracts (42.7% churn vs 2.8% for two-year contracts) |
| **Critical Period** | First-year customers churn at 47.7% - 5x higher than tenured customers |
| **Service Impact** | Tech support and online security reduce churn by 26-27 percentage points |
| **Pricing Pattern** | Churned customers pay 22% more on average without perceiving equivalent value |
| **Model Performance** | 81% accuracy, 0.85 AUC - effective for identifying at-risk customers |

---

## Business Recommendations

**High Priority:**
1. **Contract Upgrade Incentives** - Offer discounts to convert month-to-month customers to annual contracts
2. **Enhanced Onboarding** - Implement regular check-ins for new customers during critical first year
3. **Proactive Retention** - Use model scores to identify and engage high-risk customers monthly

**Medium Priority:**
4. **Service Bundling** - Promote tech support and protection packages to high-risk segments
5. **Pricing Optimization** - Review value proposition for high-paying customers

**Expected Impact:** 15-25% reduction in churn rate through targeted interventions

---

## Model Performance

| Metric | Value | Interpretation |
|---------|--------|----------------|
| **Accuracy** | 81% | Correctly predicts churn status 81% of the time |
| **Precision** | 67% | When model predicts churn, it's correct 67% of the time |
| **Recall** | 56% | Catches 56% of actual churners |
| **AUC-ROC** | 0.85 | Strong ability to distinguish churners from non-churners |

The logistic regression model effectively identifies at-risk customers while maintaining interpretability for business stakeholders. The 0.85 AUC indicates strong predictive power, significantly better than random guessing (0.5).

---

## Visualizations

### Churn by Contract Type
![Churn by Contract Type](visualizations/contract_churn.png)

Month-to-month contracts show dramatically higher churn (42.7%) compared to long-term commitments (2.8% for two-year contracts).

### Churn by Customer Tenure
![Churn by Tenure](visualizations/tenure_churn.png)

New customers exhibit the highest risk, with first-year churn at 47.7% - 5x higher than customers with 4+ years tenure (9.5%).

### Model Performance
![Model Performance](visualizations/model_performance.png)

The logistic regression model achieves 81% accuracy with 0.85 AUC-ROC, effectively identifying at-risk customers for targeted retention.

---

## Repository Structure

```
telecom-churn-analysis/
├── notebooks/
│   └── churn_analysis.ipynb      # Full analysis notebook
├── data/
│   └── telco_churn.csv            # Source dataset
├── visualizations/
│   ├── contract_churn.png         # Churn by contract type
│   ├── tenure_churn.png           # Churn by customer tenure
│   └── model_performance.png      # Confusion matrix & ROC curve
├── requirements.txt               # Python dependencies
├── .gitignore                     # Git ignore rules
└── README.md                      # Project documentation
```

---

## Tools & Technologies

- **Python:** pandas, NumPy, matplotlib, seaborn, scikit-learn
- **Analysis:** Exploratory data analysis, feature engineering, statistical analysis
- **Modeling:** Logistic regression, model evaluation, customer segmentation
- **Visualization:** matplotlib, seaborn

---

## How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/erick-chung/customer-churn-analysis.git
   cd customer-churn-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook notebooks/churn_analysis.ipynb
   ```

---

## Next Steps

- Test ensemble methods (Random Forest, XGBoost) for performance comparison
- Automate monthly churn scoring pipeline for real-time risk assessment
- Build interactive dashboard for monitoring retention metrics and campaign effectiveness
- Conduct A/B testing on retention offers to measure actual ROI

---

## About

**Author:** Erick Chung  
**Focus:** Data analysis, predictive modeling, business intelligence

Passionate about turning data into actionable business strategy. Experienced in Python, SQL, and data visualization for driving measurable business impact.

**Connect:** [LinkedIn](https://www.linkedin.com/in/erick-chung/) | [GitHub](https://github.com/erick-chung) | [Email](mailto:echung428@gmail.com)

---

## Project Highlights

✅ **End-to-end analytics workflow** - Data cleaning → EDA → modeling → business strategy  
✅ **Business-focused insights** - Clear ROI and actionable recommendations  
✅ **Production-ready analysis** - Professional documentation and reproducible code  
✅ **Strong communication** - Translates technical findings into business language

---

*This project demonstrates my ability to combine technical analysis with business thinking to drive data-informed decision-making and measurable outcomes.*
