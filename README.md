# Loan Default & Risk Analysis Dashboard  

### Dashboard Link : [Loan Default & Risk Analysis Dashboard](https://app.powerbi.com/links/CCksIss9bb?ctid=8e43a642-13da-4b65-a137-afacf24ed698&pbi_source=linkShare)]  

## Problem Statement  

This dashboard helps financial institutions analyze **loan default risk** and borrower behavior. It provides insights into loan distribution, borrower demographics, credit scores, and repayment performance. By identifying high-risk customer segments (based on income, employment, and credit score), banks can make more informed lending decisions and minimize defaults.  

The dashboard highlights patterns such as **year-on-year loan trends**, **default rates across demographics**, and **financial behavior of different applicant groups**. These insights allow businesses to build effective credit policies and risk management strategies.  

---  

### Steps followed  

- **Step 1:** Data was imported into **Power BI Dataflow** from a CSV source (*Loan_Default.csv*) and transformed for analysis.  
- **Step 2:** Data cleaning was performed (handling missing values, formatting columns, and preparing measures).  
- **Step 3:** A **data model** was created and **DAX measures** were written to calculate KPIs such as default rate, YOY loan trends, and average income by borrower type.  
- **Step 4:** Three report pages were created in Power BI Desktop, focusing on loan overview, risk analysis, and borrower demographics.  
- **Step 5:** Report was published to **Power BI Service** with scheduled refresh enabled for automated updates.  

---  

## Dashboard Design  

### Page 1 – Loan Overview  
- Loan amount by purpose (e.g., car, education, mortgage).  
- Average income by employment type.  
- Age group-wise loan amounts.  
- Default trends over years.  

### Page 2 – Risk & Financial Metrics  
- YOY loan & default changes.  
- Income segmentation of borrowers.  
- Credit score vs marital status analysis.  
- Loan performance by dependents and mortgage status.  

### Page 3 – Applicant Demographics  
- Loan amount by credit score bins.  
- Loan distribution by education level.  
- Age group segmentation.  
- Cross-analysis of loan status with key demographics.  

---  

## Insights  

- Borrowers with **low income and weak credit scores** show a higher chance of default.  
- **Education and employment type** play a significant role in repayment ability.  
- Default rates are higher among **younger borrowers (<30)** compared to older groups.  
- Loans with **mortgage and multiple dependents** indicate a higher risk segment.  
- Year-on-year analysis shows **trends of defaults increasing in certain demographics**, signaling the need for stricter credit policies.  

---  

## Tools & Technologies  

- **Power BI Desktop & Service**  
- **Power BI Dataflows** (for data preparation)  
- **DAX (Data Analysis Expressions)** for measures  
- **CSV Dataset (Loan Default data)**  
