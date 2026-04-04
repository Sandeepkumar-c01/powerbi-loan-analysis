# 🏦 Loan Analysis Dashboard – Power BI

A complete Power BI dashboard project that analyses high-value home loans (greater than ₹10 Lakhs) and tracks the entire loan lifecycle from application to recovery.

---

# 📌 Project Overview

This project was developed to analyse home loan performance and identify the factors influencing high-value loan applications. The dashboard provides insights into:

* Loan application trends
* Loan sanction, disbursement, and recovery stages
* Product and channel performance
* Branch-wise loan distribution
* Customer segments likely to apply for loans above ₹10 Lakhs

The dashboard is fully interactive and helps financial institutions make better, data-driven decisions.

---

# 🎯 Business Objective

The main objective of this project is to:

* Analyse home loans greater than ₹10 Lakhs
* Monitor the complete loan lifecycle
* Identify top-performing branches, products, and channels
* Understand customer behaviour and factors influencing high-value loan applications
* Support better loan approval and recovery strategies

---

# 🛠️ Tools & Technologies Used

* Power BI
* DAX (Data Analysis Expressions)
* Excel / CSV Dataset
* ArcGIS Map Visual
* Power BI AI Visuals (Q&A, Key Influencers, Decomposition Tree)

---

# 📊 Dashboard KPIs

The dashboard tracks the following important metrics:

* Total Loan Applications
* Total Applied Loan Amount
* Total Sanctioned Amount
* Total Disbursed Amount
* Total Recovery Amount
* Approval Rate
* Recovery Rate

---

# 🔄 Loan Lifecycle Stages

The project analyses the following stages of the loan process:

1. **Applied** – Loan requested by the customer
2. **Sanctioned** – Loan approved by the bank
3. **Disbursed** – Loan amount issued to the customer
4. **Recovery** – Amount repaid by the customer

---

# 📷 Dashboard Screenshots & Insights

## Dashboard 1 – Loan Lifecycle & Time Trend

![Dashboard 1](Screenshot_1.png)

### Key Insights

* The sanctioned loan amount is **87%** of the applied loan amount.
* The disbursed loan amount is **92%** of the sanctioned amount.
* The recovered amount is only **53%** of the disbursed amount, indicating that recovery performance needs improvement.
* The line chart shows loan application trends across different months and years.
* The highest applied loan amount was recorded on **1 July 2019 (Q3 2019)**.
* The lowest applied loan amount was recorded on **1 January 2017 (Q1 2017)**.

### Business Insight

The bank performs well in sanctioning and disbursing loans, but recovery is comparatively low. Additional recovery strategies should be implemented to improve repayment rates.

---

## Dashboard 2 – Product & Channel Analysis

![Dashboard 2](Screenshot_2.png)

### Key Insights

#### Product Category Performance

The dashboard compares four product categories:

* Loans
* Loans + Group Insurance
* Loans + Individual Insurance
* Loans + TOP

Among these categories:

* All four products contribute significantly to the applied loan amount.
* **Loans + Group Insurance** is the top-performing product category.
* This category contributes the highest applied loan amount among all products.

#### Loan Application Channel Analysis

The dashboard also analyses four application channels:

* Direct Sales Agency
* Walk-In
* Online
* Tie-Ups

Channel-wise contribution:

* The **Online** channel is the best-performing channel, contributing **36.46%** of total loan applications.
* The **Tie-Ups** channel is the least-performing channel, contributing only **13.82%**.

### Business Insight

The strong performance of the Online channel indicates that customers prefer digital application methods. The bank can further invest in online loan services and improve Tie-Up partnerships to increase applications.

---

## Dashboard 3 – Branch Distribution & Decomposition Tree Analysis

![Dashboard 3](Screenshot_3.png)

### Key Insights

#### Branch-Wise Loan Distribution

The ArcGIS Map visual shows the location of branches and their corresponding applied loan amounts.

* Larger circles represent branches with higher applied loan amounts.
* Smaller circles represent branches with lower applied loan amounts.
* The map helps identify high-performing and low-performing branches across different regions.

#### Decomposition Tree Analysis

The decomposition tree analyses customers who applied for loan amounts greater than ₹10 Lakhs.

By placing **“Applied Loan Amount > ₹10 Lakhs”** in the Analyse field and adding attributes such as:

* Age
* Branch
* Product Type
* Channel
* Occupation
* Income Level

The visual breaks down the total number of customers into smaller groups and identifies which factors influence high-value loan applications.

For example:

* The tree can show how many customers from each age group applied for loans above ₹10 Lakhs.
* It can also identify which branch, channel, or product category contributes the most.

### Business Insight

This analysis helps the bank identify the exact customer profile that is more likely to apply for high-value home loans.

---

## Dashboard 4 – Q&A Visual & Key Influencers

![Dashboard 4](Screenshot_4.png)

### Q&A Visual

The Q&A visual is an AI-powered Power BI feature that allows users to ask questions in natural language.

Examples:

* “Show loan amount by branch”
* “Which channel has the highest applications?”
* “Show recovery amount by year”

Based on the question, Power BI automatically generates:

* Bar charts
* Pie charts
* Line charts
* Maps
* Summary insights

This allows users to explore the dashboard without manually creating additional visuals.

### Key Influencers Analysis

The Key Influencers visual identifies the factors that increase the likelihood of customers applying for loan amounts greater than ₹10 Lakhs.

#### Main Influencers

* Customers in the age group **26–32** are **2.23 times** more likely to apply for loans above ₹10 Lakhs.
* Customers in the age group **33–43** are **1.77 times** more likely to apply for high-value loans.
* Customers applying through the **Online** channel are **1.23 times** more likely to apply for high-value loans.
* Branches such as **Ranchi**, **Bhopal**, and **Aurangabad** show a higher probability of receiving high-value loan applications.
* Among these branches, Ranchi is the strongest influencer.

The visual also shows that:

* Age groups **26–32** and **33–43** contribute the highest percentage of customers applying for loans above ₹10 Lakhs.
* Age groups **56–63**, **63+**, and **44–55** contribute comparatively less.

### Business Insight

Younger and middle-aged customers, especially those applying through the Online channel and from selected branches, are the most valuable target audience for high-value home loans.

---

## Dashboard 5 – Top Segments Analysis

![Dashboard 5](Screenshot_5.png)

### Key Insights

The Top Segments view of the Key Influencers visual identifies the customer groups most likely to apply for loans above ₹10 Lakhs.

| Segment   | % of Customers Applying for Loans > ₹10 Lakhs | Customer Population |
| --------- | --------------------------------------------- | ------------------- |
| Segment 1 | 60.7%                                         | 1,364               |
| Segment 2 | 60.2%                                         | 1,371               |
| Segment 3 | 59.7%                                         | 4,266               |
| Segment 4 | 59.0%                                         | 2,123               |
| Segment 5 | 57.1%                                         | 2,093               |
| Segment 6 | 55.9%                                         | 1,387               |

### Important Observations

* Segment 1 has the highest probability of customers applying for high-value loans.
* Segment 3 is the most important segment from a business perspective because it contains the largest number of customers.
* All six segments have more than 55% of customers applying for loans greater than ₹10 Lakhs.

### Business Insight

The bank should focus on Segment 3 because of its large customer base, while Segment 1 can be targeted for premium loan campaigns because it has the highest likelihood of conversion.

---

# 📂 Project Files

This repository contains:

* `Loan_Analysis.pbix` – Power BI dashboard file
* `Dataset.xlsx` – Source dataset
* `Screenshot_1.png` to `Screenshot_5.png` – Dashboard screenshots
* `README.md` – Project documentation

---

# 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the `.pbix` file using Power BI Desktop.
3. Refresh the dataset if required.
4. Explore the dashboard using slicers, filters, and drill-down options.

---

# ✨ Key Highlights of the Project

* Interactive and visually appealing Power BI dashboard
* Real-world banking and loan analysis use case
* Use of advanced Power BI visuals such as:

  * ArcGIS Map
  * Decomposition Tree
  * Key Influencers
  * Q&A Visual
* Strong business insights and customer segmentation
* Effective use of DAX measures and KPI cards

---

# 📌 Conclusion

This project demonstrates how Power BI can be used to analyse the complete loan lifecycle and identify the factors affecting high-value loan applications.

The dashboard provides valuable insights into:

* Loan approval and recovery performance
* Product and channel effectiveness
* Branch-level performance
* Customer behaviour and segmentation

These insights can help banks and financial institutions improve decision-making, increase loan conversions, and reduce recovery risk.

---

# 👤 Author

**Sandeep Kumar**
Aspiring Data Analyst
Interested in Power BI, SQL, Python, excel and Data Analytics
