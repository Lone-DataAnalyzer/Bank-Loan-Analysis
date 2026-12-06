# Bank Loan Insights on Borrower Risk Factors and Approval Trends
An excel analysis of borrower data to find which risk factors best predict loan default and whether the bank's risk tiers do their job, using Excel pivot tables and charts

## Business Problem
Loan defaults cost banks money, but overly strict lending turns away good customers. This project analyzes borrower data to answer:

- Which borrower characteristics (age, education, income, employment length, time at address, and debt levels) are most associated with default?
- Does the bank's risk tier system accurately separate low-risk from high-risk borrowers?
- Where should the bank tighten or relax lending criteria?

## Exploratory Dataset
Before building my models, I explored the dataset to better understand the characteristics.
- Checked for missing values
- Reviewed the data types
- Renaming columns for readability
- Creating visualisations to identify potential pattern

## Severe Risk Borrowers Default at More Than Twice the Rate of Any Other Tier
This clustered bar chart compares the average default across the four tiers
<img width="1654" height="992" alt="Bar chart of average default rate by risk tier low 25 3%, moderate 26 5%, high 25 5%, severe 54 5%" src="https://github.com/user-attachments/assets/3a3b5335-5a25-4747-a1b8-cdb9677f0aef" />
**Takeaway:** The risk tiers identify the highest-risk group well (severe risk defaults at ~54.5%), but low, moderate, and high tiers show nearly identical default rates (~25%). The middle tiers don't separate borrowers by risk, so the bank may want to recalibrate them.

**Note:** The severe tier is only about 2% of borrowers, so its rate rests on a small sample. 

## Most Borrowers Fall into Low & Moderate Risk Tiers
This pie chart shows the borrowers share in each risk tier
<img width="2291" height="1442" alt="Pie chart of borrowers by risk tier" src="https://github.com/user-attachments/assets/5a5e850c-fb20-42a8-a75e-d4b581937997" />
**Takeaway:** Only 8% of borrowers are in high & severe risk tiers, with 2% being in the severe tier exactly. while the rest of the borrowers being in low & moderate risk tier by 92%





## Data sources
This dataset used for analysis has been downloaded from another analyst user from Kaggle




