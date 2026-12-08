# Junior Data Analyst Interview Preparation

## 1. Five Technical Interview Questions and Answers

### Question 1: How do you clean and prepare a dataset for analysis?

**Answer:**

I start by inspecting the dataset to understand its structure, column names, data types and size. I then check for missing values, duplicates, inconsistent formats and invalid records. I correct issues where appropriate and document any changes made.

For my PesaPap Growth Analytics project, I analysed 12,000 transactions and identified 3,737 transactions dated before the users' registration dates. I excluded these invalid transactions from the valid-transaction analysis, leaving 8,263 valid transactions.

### Question 2: What is the difference between SQL JOINs and GROUP BY?

**Answer:**

SQL JOINs combine data from two or more tables using related columns. GROUP BY organises records into groups so that aggregate functions such as COUNT, SUM and AVG can calculate summaries.

For example, I can use a JOIN to combine customer information with transaction records, then GROUP BY customer or month to calculate transaction totals.

### Question 3: What is a KPI, and how would you measure business performance?

**Answer:**

A Key Performance Indicator (KPI) is a measurable value used to assess progress towards a business objective.

For my PesaPap project, I calculated user activation as the percentage of registered users who completed at least one valid transaction. The activation rate was 90.53%, based on 2,716 active transacting users out of 3,000 users.

### Question 4: What is A/B testing, and how do you interpret its results?

**Answer:**

A/B testing compares two versions of a product or process to determine which performs better. Users are divided into groups, and their outcomes are compared using a selected metric, such as conversion rate.

In my PesaPap project, Group A had a conversion rate of 10.46%, while Group B had 13.81%. The relative lift was 31.96%. A chi-square test produced a p-value of 0.0052, providing statistical evidence of a difference between the groups.

### Question 5: How do you communicate your findings to non-technical stakeholders?

**Answer:**

I focus on the main business question, present the most important findings in simple language, and use clear tables or visualisations where helpful. I explain what the results mean, provide practical recommendations and mention any limitations.

In my student performance analysis, I examined the relationship between study hours and student scores. The analysis produced an R² value of 0.495. I translated the findings into a board-focused report with recommendations and limitations.

---

## 2. STAR Interview Stories

### STAR Story 1: Identifying and addressing a data quality problem

**Situation:**  
During my PesaPap Growth Analytics project, I was analysing mobile-money transaction data for 3,000 users and 12,000 transactions.

**Task:**  
I needed to validate the transaction records before calculating business performance metrics.

**Action:**  
I used Python and SQL to compare transaction dates with user registration dates. I identified transactions that occurred before the users signed up and excluded those records from the valid-transaction analysis.

**Result:**  
I identified 3,737 invalid transactions and retained 8,263 valid transactions for analysis. This helped ensure that the reported KPIs were based on more reliable data.

### STAR Story 2: Using data to identify healthcare workforce gaps

**Situation:**  
For my end-to-end capstone project, I worked with healthcare facility data covering Kenya's 47 counties and 4,172 Level 2 health facilities.

**Task:**  
I needed to assess nurse staffing readiness and identify potential workforce-planning gaps.

**Action:**  
I used Python, pandas and NumPy to clean and validate the data. I created a county mapping, built a SQLite database and conducted data-quality checks to confirm that the records and percentages were consistent.

**Result:**  
I completed the analysis across all 47 counties and found zero percentage mismatches during the quality audit. The findings supported recommendations for county health departments to investigate staffing shortages and prioritise evidence-based workforce planning.

---

## 3. Final Interview Preparation Reminders

- Explain your role and the tools you used in each project.
- Practise explaining technical terms in simple language.
- Be ready to discuss how you handled missing, duplicate or invalid data.
- Explain what your findings mean, not just the numbers.
- Be honest about what you know and what you are still learning.
