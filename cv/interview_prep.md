# Junior Data Analyst Interview Preparation

**Name:** Caleb Leshao  
**Target Position:** Junior Data Analyst

This document contains technical interview questions, sample answers, and behavioural interview preparation based on my Data Analytics training and practical projects.

---

# PART 1: PROFESSIONAL INTRODUCTION

### 1. Tell me about yourself.

My name is Caleb Leshao. I have an educational background in teaching and have developed additional skills in data analytics through practical training and projects.

I have gained experience using Python, Pandas, NumPy, SQL, data cleaning, exploratory data analysis, and data visualization.

I have worked on projects involving student performance analysis, sales analysis, data quality, and mobile money analytics.

My capstone project involved analysing 12,000 academic records to identify performance patterns and produce insights using Python, SQL, and Looker Studio.

I am interested in applying my analytical and problem-solving skills to help organizations make informed, data-driven decisions.

---

# PART 2: TECHNICAL INTERVIEW QUESTIONS

### 2. What is a LEFT JOIN in SQL?

A LEFT JOIN combines records from two tables using a related column.

It returns all records from the left table and matching records from the right table. If there is no matching record in the right table, SQL returns NULL for those columns.

For example, when joining a Students table with an Exam Results table, a LEFT JOIN allows me to see all students, including those who do not yet have examination results.

### 3. How would you handle missing values in a dataset?

I would first use Python Pandas to identify missing values with `df.isnull().sum()`.

Then I would investigate which columns have missing values and decide how to handle them.

Depending on the data, I could remove incomplete rows or fill missing numerical values using the mean or median. For categorical values, I could use the mode.

In my Student Performance Analytics capstone, I checked for missing values and duplicate records. The checks showed that there were no missing values or duplicates, so no imputation or removal was necessary.

### 4. What is the difference between mean and median?

The mean is the average of a set of numbers. It is calculated by adding all the values and dividing by the number of values.

The median is the middle value when the numbers are arranged in order.

The mean can be affected by extremely high or low values, while the median is less affected by outliers.

For example, when analysing income data with some extremely high salaries, the median may give a better representation of a typical person's income.

### 5. What is a p-value in statistics?

A p-value helps us evaluate evidence against a statistical null hypothesis.

A small p-value suggests that the observed result would be unlikely if the null hypothesis were true.

A common significance level is 0.05. If the p-value is below 0.05, we often consider the result statistically significant.

In my PesaPap analytics project, I used a chi-square test to compare experiment results. The p-value was approximately 0.0052, which was below 0.05.

This provided evidence of a statistically significant difference between the two groups.

### 6. How would you investigate a sudden drop in sales?

First, I would verify the sales data to make sure the drop is not caused by missing or incorrect records.

Then I would compare sales across different periods, products, locations, and sales agents.

I would use SQL or Python Pandas to investigate the data and identify where the decline occurred.

I would also examine possible reasons such as price changes, stock shortages, reduced customer demand, or seasonal patterns.

Finally, I would communicate the findings and recommend actions based on the evidence.

---

# PART 3: BEHAVIOURAL INTERVIEW QUESTIONS

### 7. Tell me about a time you faced a difficult problem and how you solved it.

**Situation:** During my Data Analytics training, I worked on a project that required cleaning and analysing sales data.

**Task:** I needed to identify data quality problems and prepare the dataset for accurate analysis.

**Action:** I used Python Pandas to inspect the dataset, identify duplicate records, check missing values, and clean inconsistent information. I also used SQL to analyse the cleaned data.

**Result:** I prepared a cleaner dataset and produced useful sales insights, including total revenue and performance by location.

This experience improved my problem-solving skills and taught me the importance of data quality before analysis.

### 8. Tell me about a time you worked towards a challenging goal.

**Situation:** During my analytics training, I was required to complete an end-to-end Student Performance Analytics capstone project.

**Task:** I needed to work with academic records, clean the data, perform analysis, and present findings in a dashboard.

**Action:** I divided the project into stages. I used Python and Pandas for data preparation, SQL for querying, and Looker Studio for visualization. I also documented my work and maintained the project on GitHub.

**Result:** I completed an analysis involving 12,000 academic records and developed a dashboard to communicate the findings.

The experience strengthened my ability to manage a project, learn new tools, and work towards a technical goal.

---

# PART 4: QUESTIONS I CAN ASK THE INTERVIEWER

At the end of an interview, I can ask:

1. What tools and technologies does your data team commonly use?
2. What would success look like for someone in this Junior Data Analyst position during the first three months?
3. What types of datasets and business problems would I work with?
4. Are there opportunities for learning and professional development?

---

# PART 5: FINAL INTERVIEW PREPARATION

Before an interview, I should:

- Review SQL JOINs, filtering, grouping, and aggregation.
- Practise Python Pandas operations.
- Understand mean, median, mode, and p-values.
- Review my data analytics projects and their results.
- Practise explaining my work in simple language.
- Give honest answers based on my actual experience.
- Speak clearly and confidently.
- Explain how my findings can help an organization make decisions.

**My main message:** I am a developing Junior Data Analyst with a teaching background, practical data analytics training, and hands-on project experience using Python, SQL, and data visualization.
