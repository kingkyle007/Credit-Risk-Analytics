# Credit Risk Analytics Challenge

![Demographics Analysis](/images/Screenshot%202025-09-25%20012105.png)

## Business Understanding
Nova Bank operates across the USA, UK, and Canada and aims to optimize its lending strategy. The goal is to balance financial inclusion with risk management by using borrower and loan data to identify patterns in defaults and improve credit decision-making.

## Problem Statement
The bank faces two risks: **approving too many high-risk loans, which increases defaults and losses, or applying overly strict policies, which excludes viable borrowers**. Without a data-driven framework, loan approvals lack precision, leading to inefficiency and missed opportunities.

## Business Questions Answered
1.	What borrower characteristics (income, credit history, employment type, loan-to-income ratio) most influence default risk?
2.	How do loan amount and interest rate interact with repayment outcomes?
3.	Are there differences in lending risks across loan grades and loan purposes?
4.	What strategies can reduce defaults while keeping loans accessible?

## Skills & Tools Applied
•	Data Preparation (Power Query): Cleaned (replaced 102 null records in loan interest rate and employment length with their Averages), transformed, and enriched the dataset for analysis by creating (age, credit history, and income) buckets for detailed analysis.

•	DAX Measures: Created key metrics like Total Loan, and Default Rate using both calculated columns and measures.

•	Segmentation & Comparative Analysis: Explored default behavior across demographics, loan intents, credit history, and grades.

•	Visualizations: Used KPI cards, bar, column, line, and scatter plot charts to show trends, comparisons, and correlation.

•	Dashboard Design: Prioritized a clean, interactive layout that blends standard and creative visuals.

•	Interactivity Features: Slicers for filtering by country, drill-throughs for exploring detailed views from summaries.

## Key Insights
•	Employment & Education: Full-time employees and college graduates borrow the most, but also carry high LTI and DTI ratios. This suggests potential over-leverage despite strong earnings.

•	Home Ownership: Homeowners have the lowest default rates (~7%), compared to renters (~32%) and borrowers with mortgages (~13%). Asset ownership provides stability, while renters face higher risk.

•	Credit History: Borrowers with shorter or very long credit histories show higher defaults, while those with moderate credit histories perform better.

•	Income: Default risk is very high among low-income borrowers and drops significantly as income rises, with high-income earners being much less risky.

•	Loan Grades: Grades A–C show lower default rates, while Grades D–G are riskier and carry higher default rates.

•	Loan Purpose: Debt consolidation and medical loans default at higher rates, while education and vacation loans are relatively safer.

## Recommendations
1.	Strengthen Risk Assessment for Heavy Borrowers: Monitor full-time employees and graduates with high LTI/DTI ratios to prevent over-leveraging despite strong profiles.

2.	Incorporate Home Ownership into Scoring: Give favorable weighting to homeowners, while applying stricter checks for renters.

3.	Refine Credit History Weighting: Place higher trust in borrowers with moderate credit histories and adjust policies for very short or long histories.

4.	Income-Based Policies: Tighten requirements for low-income borrowers while expanding fair access to higher-income applicants who show lower risk.

5.	Reinforce Loan Grading: Trust Grades A–C as safer segments, but apply caution and stricter checks for Grades D–G.

6.	Purpose-Specific Screening: Apply more rigorous checks for debt consolidation and medical loans, while keeping education and vacation loans more accessible.

## Conclusion
Nova Bank can improve credit risk management by integrating these insights into it’s lending framework. A balanced approach tightening policies for high-risk groups while maintaining fair access for reliable borrowers, will help the bank reduce default rates, strengthen profitability, and build long-term customer trust.
