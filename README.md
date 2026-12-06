# Bank Loan Insights on Borrower Risk Factors and Approval Trends
An excel analysis of borrower data to find which risk factors best predict loan default and whether the bank's risk tiers do their job, using Excel pivot tables and charts

## Business Problem
Loan defaults cost banks money, but overly strict lending turns away good customers. This project analyzes borrower data to answer:

- Which borrower characteristics (age, education, income, employment length, time at address, and debt levels) are most associated with default?
- Does the bank's risk tier system accurately separate low-risk from high-risk borrowers?
- Where should the bank tighten or relax lending criteria?

## Dataset 
This project uses a public dataset from Kaggle by Zahra Zolghadr

Link:https://www.kaggle.com/datasets/zahrazolghadr/bank-loan-cleaned-ver1

This dataset contains 1150 borrowers
|Column|Description|
|------|-----------|
|Age|The age of the borrowers|
|Education|Years of education|
|Employment|Years of employment|
|Address|Years lived at address|
|Income|Total income made|
|Debtinc|Total debt to income|
|Creddebt|Total credit debt|
|Othdebt|Total debt|
|Default|Default rate 0/1|
|Risk tiers|risk of debt gained|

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
##
## Most Borrowers Fall into Low & Moderate Risk Tiers
This pie chart shows the borrowers share in each risk tier
<img width="2291" height="1442" alt="Pie chart of borrowers by risk tier" src="https://github.com/user-attachments/assets/5a5e850c-fb20-42a8-a75e-d4b581937997" />
**Takeaway:** Only 8% of borrowers are in high & severe risk tiers, with 2% being in the severe tier exactly. while the rest of the borrowers being in low & moderate risk tier by 92%
##
## Default Rate rises as Debt to Income increases
This bar chart shows the average default rate for each debt-to-income (DTI) group
<img width="1653" height="992" alt="AVG Default Rate by Income Group" src="https://github.com/user-attachments/assets/6c7c6ef3-6f30-4b08-ba23-60d3d42700d8" />
**Takeaway:** Debt-to-income ratio is the strongest predictor of default in this dataset. Borrowers with a ratio under 5 default at about 10%, compared with 79% for those at 25 or above. The rate climbs steadily through the first four bands, flattens between 15-20 and 20-25 (47% vs. 48%), then jumps again at 25+. This separates borrowers far better than the existing risk tiers, where three of the four tiers sit near 25%.

**Note:** The 25+ band is the smallest group, so its rate is less certain than the others.
##
## Most Borrowers have under 10 Years with their Current Employer
This line chart shows how many borrowers fall into each band of years with their current employer.
<img width="1653" height="1035" alt="Borrowers by Years with Current Emp" src="https://github.com/user-attachments/assets/60d9bd81-9592-4ba8-9df1-8ded1b66e8ac" />
**Takeaway:** The number of borrowers falls steadily as time with the employer rises. Borrowers with under 5 years are the largest group (244), and about 63% have under 10 years. Only 43 borrowers have 20 or more years, so the longest-tenure band is the smallest group in the data.
##
## Tools & Methods
Used excel, grouping, pivot tables & charts for table organization and aggregation
##
## Data Cleaning

- Added a risk tier column for better and efficient analysis 
- 150 of the 850 records (the prospective applicants) had no `default` value, so default rates are calculated from the 700 borrowers with known outcomes
- Income, debt-to-income ratio, and years with current employer were grouped into ranges (for example, 0-24, 25-49 for income) to make patterns easier to see
- Confirmed default rates fall between 0% and 100% after fixing pivot calculations (averaging the 0/1 `default` field instead of summing or counting it)
- The original file is kept unchanged and the analysis was done on a copy
##
## Key Findings
- **Overall default rate is about 26%** among the 700 borrowers with known outcomes
- **Debt-to-income is the clearest predictor.** Default rates rise from 10% (ratio under 5) to 79% (ratio 25+)
- **The risk tiers only identify the worst group.** Severe risk defaults at ~54.5%, while low, moderate, and high tiers all sit near 25%
- **Most borrowers are in the low tiers.** 58% are low risk and 34% moderate, so the severe tier is only about 2% of the portfolio
- **Most borrowers have under 10 years with their current employer** (about 63%)
##
## Recommendations
1. **Add debt-to-income to the risk tier model.** It separates borrowers far better than the current tiers
2. **Recalibrate the low, moderate, and high tiers.** Their default rates are nearly identical, so they don't help with pricing or approval decisions
3. **Review applicants with a ratio of 25+ more closely**, for example with extra documentation or lower loan limits
4. **Apply the same checks to the 150 prospective applicants** before approving them
##
## Limitations
- Results show associations, not causes, and some factors overlap (income, debt, and employment move together)
- The severe tier and the 25+ debt-to-income band are small groups, so their rates are less certain
- Income is assumed to be in thousands of dollars, and `creddebt`/`othdebt` units are unconfirmed
- Default rates use only the 700 borrowers with known outcomes


