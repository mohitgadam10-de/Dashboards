# 🏦 Bank Loan Analytics & Defaulter Insights — Tableau Project🔍

This project showcases a comprehensive Tableau-based analysis of bank loan data, focusing on portfolio performance, customer insights, defaulter risk and current vs. historical performance. Using real-world datasets from Kaggle, the dashboards help financial institutions identify patterns, assess risk, and make data-driven decisions.

## 📊 Live Tableau Dashboards
### **1️⃣ Loan Performance & Customer Profiles: https://public.tableau.com/app/profile/sai.mohit.gadam4520/viz/BankLoanDashboards_17651600141220/1
### **2️⃣ Defaulter Risk: An Analysis by Occupation and Income Bracket: https://public.tableau.com/app/profile/sai.mohit.gadam4520/viz/BankLoanDashboards_17651600141220/2
### **3️⃣ Current vs. Historical Loan Insights: https://public.tableau.com/app/profile/sai.mohit.gadam4520/viz/BankLoanDashboards_17651600141220/3

## 📁 Dataset Source

Kaggle Dataset: https://www.kaggle.com/datasets/gauravduttakiit/loan-defaulter

The dataset includes two CSV files:
- current.csv — Active loans and customer demographics
- previous.csv — Historical loan performance (Active and Old customers)

Key attributes include:
- Customer demographics
- Loan amount, rate, and purpose
- Payment behavior and overdue status
- Default flags

## Project Objectives
- Analyze overall loan portfolio distribution
- Understand customer behavior influencing loan performance
- Identify high-risk and high-value customer segments
- Study characteristics of loan defaulters
- Analyzing Current Vs. Historical data across demograpgics
- Provide actionable insights for decision-makers

## 🔑 Key Features & Insights
## **1️⃣ Loan Performance & Customer Profiles (Dashboard 1)
A high-level overview of loan sales, customer demographics, income brackets, occupations, and loan type distribution.

<img width="1910" height="997" alt="Loan perf and Customer Profiles" src="https://github.com/user-attachments/assets/a7634af4-468e-465c-a3b9-9b7009bf0fb4" />

- 💰 **$184B+ in loan sales** generated across 307K customers with an average loan amount of ~$599K.
- 🏦 **Occupation-based loan contribution**(Laborers, Sales Staff, Core Staff, and Managers drive the highest loan volume).
- 📈 **Income bracket trends**: Customers earning $100K–$200K and $200K+ dominate both loan volume and customer count. Higher income groups take significantly larger loans, but represent fewer customers.
- 👥 **Gender Distribution** shows a near-even split, ensuring balanced demographic representation.
- 💵 Loan Types Split: Revolving loans vs. Cash loans visualized by proportional distribution.
- 🔍 Deep Dive on High-Income Earners: Clear comparison of average loan per person vs. customer count across credit bins. Shows how credit behavior shifts within higher-income groups.

## **2️⃣ Defaulter Risk: An Analysis by Occupation & Income Bracket (Dashboard 2)
A complete breakdown of default behavior, key demographic risk groups, and relationships between credit bins, income levels, and occupation.

<img width="1900" height="997" alt="Defaulter Risk" src="https://github.com/user-attachments/assets/fc620cf2-663a-49dc-8aad-7c7965875b5e" />

- ⚠️ **$13.8B total defaulted amount** with **8.07% overall default rate**.
- 🔁 **86% repeat defaulters**, showing strong behavioral risk indicators.
- 🏘️ **High-risk housing types**: Rented apartments and living with parents show noticeably higher default percentages.
- 🛠️ **High-risk occupations**: Low-skill laborers, laborers, realty agents, drivers, waiters/barmen, and security staff show the highest default ratios.
- 💵 Default Distribution by Income Bracket: Defaults peak in the $100K–$200K bracket due to both volume and risk composition.
- 🔥 Income × credit bin heatmap highlights **high-risk borrower clusters**.
- 🧭 Focused Insight: the **$100K–$200K Income Bracket segment shows elevated risk** across multiple credit bins, highlighting a major defaulter cluster



## **3️⃣ Current vs. Historical Loan Insights (Dashboard 3)
A comparative analysis of changes between previous and current loan datasets, showing trend shifts in customer profiles, loan behavior, and default-related KPIs.

<img width="1907" height="989" alt="Current vs historical" src="https://github.com/user-attachments/assets/2691379b-aa56-46bb-af99-b12e01473d7d" />

- 📊 Shows YoY changes in: **Loan volume, Average loan amount, Customer count, Default rate, Income segment size**.
- 🧩 Highlights improvements or deteriorations in specific occupations over time.
- 💵 Comparison of: Income bracket composition between years, Top contributing occupations (growth/decline)
- 🔍 Identifies trend reversals, e.g., income groups gaining or losing dominance.
- 📉 Helps stakeholders understand: How customer demographics evolved, Whether lending patterns shifted, Whether defaults increased or declined
- 🧠 Provides context for strategic planning and risk forecasting.

## 🛠️ Tech Stack

- Tableau Public — Visual analytics and Data Modelling (Performed data cleaning, joins,   and calculated fields directly in Tableau)
- CSV / Excel — Source data
- Kaggle — Dataset hosting

## Future Enhancements

- Build ML models for defaulter prediction
- Add database connectors for live analytics
- Create a Power BI version
- Collect geospatial information for geospatial visualizations for regional insights
- Collect higher quality data in the income type fields 

## Author
Sai Mohit Gadam
📍 Vancouver, BC
📧 mohitgadam10@gmail.com
🔗 Tableau Public: https://public.tableau.com/app/profile/sai.mohit.gadam4520
