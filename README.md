# Supply Chain Delivery Performance Analysis

## Project Overview

This project presents a comprehensive end-to-end analysis of supply chain delivery performance for a global e-commerce business. The objective is to identify operational bottlenecks, measure the financial impact of delivery delays, and develop a machine learning model capable of predicting late deliveries before they occur.

The analysis covers 172,765 orders spanning from January 2015 to January 2018 and combines business intelligence, exploratory data analysis, statistical insights, and predictive modeling to provide actionable recommendations for improving delivery performance and profitability. :contentReference[oaicite:0]{index=0}

---

## Business Problem

The company experiences frequent deviations between scheduled and actual delivery dates, leading to:

- Reduced customer satisfaction
- Loss of customer trust
- Increased operational inefficiencies
- Reduced profitability
- Difficulty in maintaining reliable delivery commitments

This project aims to uncover the root causes behind these delays and provide data-driven solutions to improve supply chain efficiency. :contentReference[oaicite:1]{index=1}

---

## Objectives

- Analyze overall delivery performance
- Measure the impact of delays on profitability
- Identify key operational bottlenecks
- Perform root cause analysis
- Study seasonal and time-based delay patterns
- Build a machine learning model to predict delivery risk
- Recommend strategic actions for operational improvement

---

## Dataset Information

- Total Orders Analyzed: 172,765
- Analysis Period: January 2015 – January 2018
- Industry: Global E-commerce
- Multiple Regions, Product Categories, and Shipping Modes Included

---

## Key Findings

### Delivery Performance

- Late Delivery Rate: 54.71%
- On-Time Delivery Rate: 45.29%
- Total Late Deliveries: 94,523 Orders

More than half of all orders were delivered late, indicating a significant operational challenge. :contentReference[oaicite:2]{index=2}

### Financial Impact

- Total Profit Generated: $7.5 Million
- Profit at Risk Due to Delays: $2.1 Million
- Average Profit Per Order: $22.03

Delayed deliveries represent a substantial risk to overall profitability. :contentReference[oaicite:3]{index=3}

### Shipping Mode Analysis

Shipping mode emerged as the strongest driver of delivery delays.

| Shipping Mode | Delay Rate |
|--------------|------------|
| First Class | 100% |
| Second Class | 79.8% |
| Standard Class | 39.8% |
| Same Day | 0% |

These findings indicate major issues in premium shipping operations. :contentReference[oaicite:4]{index=4}

### Regional Analysis

Delay rates remained consistently high across all regions, suggesting that the problem is systemic rather than location-specific. :contentReference[oaicite:5]{index=5}

### Time-Based Analysis

Peak delay periods were observed during:

- August
- September
- December

These periods likely correspond to promotional campaigns and holiday demand surges. :contentReference[oaicite:6]{index=6}

---

## Machine Learning Model

A Random Forest Classification model was developed to predict whether an order is likely to be delivered late.

### Data Preparation

- Data Cleaning
- Feature Engineering
- Frequency Encoding
- Train-Test Split
- SMOTE Oversampling for Class Imbalance

### Model Used

- Random Forest Classifier

### Model Performance

| Metric | Score |
|----------|---------|
| Accuracy | 74% |
| Precision (Late Orders) | 78% |
| Recall (Late Orders) | 75% |
| F1 Score | 74% |

The model successfully identifies high-risk orders and can be integrated into operational workflows as an early warning system. :contentReference[oaicite:7]{index=7}

---

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Imbalanced-Learn (SMOTE)
- Random Forest
- Jupyter Notebook

---

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis
4. KPI Development
5. Profitability Analysis
6. Bottleneck Detection
7. Root Cause Analysis
8. Time-Series Analysis
9. Machine Learning Model Development
10. Business Recommendations

---

## Strategic Recommendations

### Critical Priority

- Audit First Class and Second Class shipping operations
- Review carrier service-level agreements
- Optimize premium shipping processes

### High Priority

- Deploy the predictive delivery-risk model
- Automate payment review workflows
- Introduce proactive customer communication

### Medium Priority

- Develop seasonal surge-capacity plans
- Optimize shipping mode allocation
- Investigate high-delay departments and regions

### Long-Term Priority

- Retrain predictive models regularly
- Incorporate external factors such as weather and carrier performance
- Improve model accuracy through advanced feature engineering

---

## Expected Business Impact

Target improvements include:

| KPI | Current | Target |
|---------|---------|---------|
| Late Delivery Rate | 54.71% | Below 30% |
| First Class On-Time Rate | 0% | Above 80% |
| Second Class On-Time Rate | 20.2% | Above 60% |
| Model Accuracy | 74% | Above 82% |
| Loss-Making Orders | 18.7% | Below 12% |
| Profit at Risk | $2.1M | Reduce by 40% |

These improvements can significantly enhance customer satisfaction, operational efficiency, and profitability. :contentReference[oaicite:8]{index=8}

---

## Conclusion

This project demonstrates how data analytics and machine learning can be leveraged to identify supply chain inefficiencies, quantify business impact, and support strategic decision-making. By combining operational analysis with predictive intelligence, organizations can proactively manage delivery risks, improve customer experience, and strengthen overall business performance.

---
