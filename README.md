# Marketing Campaign Analysis Using Python

## Project Overview

This project analyses customer demographics, purchasing behaviour, product preferences, and marketing campaign effectiveness using Python.

The objective is to identify customer patterns, evaluate product performance, examine shopping channel preferences, and derive insights that can support data-driven marketing decisions.

## Project Objectives

- Analyse customer demographics and purchasing behaviour.
- Examine product category revenue and spending patterns.
- Explore customer preferences across shopping channels.
- Evaluate marketing campaign engagement.
- Apply statistical testing to investigate business assumptions.
- Develop actionable business insights from the findings.

## Dataset

The project uses a customer marketing dataset containing demographic details, household information, product spending, purchasing channel activity, and campaign responses.

A separate Excel data dictionary is included to describe the dataset variables.

## Tools and Technologies

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy

## Project Structure

```text
marketing-campaign-analysis/
│
├── README.md
├── Marketing_Campaigns_Analysis.ipynb
├── marketing_data.csv
└── marketing_data_dictionary.xlsx
```

## Methodology

1. **Data Exploration:** Examined dataset structure, variables, and distributions.
2. **Data Cleaning:** Handled missing values, inconsistent categories, data types, and outliers.
3. **Feature Engineering:** Created additional variables, including customer age, household children count, total spending, and total purchases.
4. **Exploratory Data Analysis:** Investigated customer demographics, product performance, spending patterns, and shopping channels.
5. **Hypothesis Testing:** Evaluated business assumptions using statistical tests at a 5% significance level.
6. **Business Interpretation:** Translated analytical results into findings and recommendations.

## Key Findings

### 1. Product Performance
- Wines contributed approximately **50.2% ($680,038)** of total revenue.
- Meat accounted for approximately **27.6% ($373,393)**.
- Together, these categories generated nearly **78% of total revenue**.
- Fruits (4.3%) and Sweets (4.5%) contributed smaller revenue shares.

### 2. Customer Spending Behaviour
- Customers without children spent an average of **$1,105**.
- Customers with one child spent **$473**, while those with two children spent **$246**.
- The number of children showed a negative correlation with total expenditure (**r = -0.48**).

### 3. Shopping Channel Behaviour
- Store purchases and online/catalogue purchases showed a strong positive correlation (**r ≈ 0.74**).
- Customers with children had a higher online purchase share (**35.3%**) than customers without children (**27.3%**), despite making fewer online purchases in absolute terms.
- Older customers had a slightly lower store-purchase share (49.1%) than younger customers (51.9%).

### 4. Marketing Campaign Engagement
- Age showed almost no correlation with acceptance of the last campaign (**r = -0.018**).
- The number of children showed positive correlations with discount usage (**r = 0.48**) and website visits (**r = 0.43**).
- Spain recorded the highest number of campaign acceptances (**176 customers**), with an approximate response rate of **16.1%**.

### 5. Customer Complaints
- Only **20 out of 2,237 customers (approximately 0.89%)** filed a complaint.
- Most complaints came from customers with Graduation-level education, which may reflect the larger representation of this group in the dataset.

## Hypothesis Testing

Four business assumptions were evaluated:

| Business Assumption | Result |
|---|---|
| Older customers prefer store shopping | Not supported |
| Customers with children shop online more | Partially supported |
| Other shopping channels reduce store purchases | Not supported |
| US customers purchase significantly more than customers in other countries | Not supported |

Statistical results were evaluated at a **5% significance level**.

## Business Insights and Recommendations

- Focus on high-performing product categories such as Wines and Meat through targeted marketing and cross-selling.
- Explore product bundling and promotional strategies for lower-revenue categories.
- Consider household characteristics when developing customer segments and promotional offers.
- Strengthen the integration of online, catalogue, and physical store experiences.
- Prioritise purchasing behaviour and customer engagement over age alone when designing marketing campaigns.

## Limitations

- Some geographical and demographic groups have relatively small sample sizes.
- The analysis is based on observational data; correlations do not establish causation.
- Findings reflect the available dataset and may not represent current customer behaviour.

## Conclusion

This project demonstrates the application of Python, exploratory data analysis, data visualisation, and statistical hypothesis testing to understand customer behaviour and marketing performance.

The findings provide insights into product revenue, customer spending patterns, shopping channel preferences, and campaign engagement that can support more informed marketing decisions.

## Project Status

**Analysis completed.** The notebook, dataset, and data dictionary are included in this repository.
