# JUNIOR DATA ANALYST INTERVIEW QUESTIONS AND ANSWERS

**Interviewer:** Suya Nangabo  
**Interviewee:** Caleb Leshao  

---

## PART 1: PERSONAL AND PROFESSIONAL QUESTIONS

### 1. Tell me about yourself.

**Suya Nangabo (Interviewer):** Tell me about yourself.

**Caleb Leshao (Interviewee):** My name is Caleb Leshao. I have a professional background in teaching and have developed additional skills in Information Technology and Data Analytics.

I have practical experience using Python, SQL, Pandas, NumPy, data cleaning, exploratory data analysis, statistics, and data visualization.

I have completed projects involving student performance, sales analysis, and mobile money data. My capstone involved analysing 12,000 academic records using Python, SQL, and Looker Studio.

My teaching background has also strengthened my communication, problem-solving, and presentation skills.

### 2. Why do you want to become a Data Analyst?

**Suya Nangabo (Interviewer):** Why do you want to become a Data Analyst?

**Caleb Leshao (Interviewee):** I enjoy working with information, identifying patterns, and solving problems. Data Analytics allows me to use technology and logical thinking to help organizations make better decisions.

### 3. Why should we hire you?

**Suya Nangabo (Interviewer):** Why should we hire you?

**Caleb Leshao (Interviewee):** You should hire me because I combine teaching experience with practical Data Analytics training. I have worked with Python, SQL, data cleaning, and visualization. I am adaptable, willing to learn, and able to explain technical information clearly.

### 4. What are your strengths?

**Suya Nangabo (Interviewer):** What are your strengths?

**Caleb Leshao (Interviewee):** My strengths include problem-solving, communication, attention to detail, adaptability, and continuous learning. My teaching experience has helped me explain complex ideas in simple language.

### 5. What is your weakness?

**Suya Nangabo (Interviewer):** What is your weakness?

**Caleb Leshao (Interviewee):** I am still developing my professional experience in Data Analytics. I address this by practising regularly, completing projects, learning new tools, and improving my technical skills.

---

## PART 2: SQL INTERVIEW QUESTIONS

### 6. What is SQL?

**Suya Nangabo (Interviewer):** What is SQL?

**Caleb Leshao (Interviewee):** SQL stands for Structured Query Language. It is used to communicate with relational databases and retrieve, insert, update, delete, and organize data.

### 7. What is the difference between WHERE and HAVING?

**Suya Nangabo (Interviewer):** What is the difference between WHERE and HAVING?

**Caleb Leshao (Interviewee):** WHERE filters individual rows before grouping, while HAVING filters grouped results after using GROUP BY.

Example:

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

This returns departments whose average salary is greater than 50,000.

### 8. What is a JOIN in SQL?

**Suya Nangabo (Interviewer):** What is a JOIN in SQL?

**Caleb Leshao (Interviewee):** A JOIN combines information from two or more tables using related columns.

Common types include INNER JOIN, LEFT JOIN, RIGHT JOIN, and FULL OUTER JOIN.

### 9. What is the difference between INNER JOIN and LEFT JOIN?

**Suya Nangabo (Interviewer):** What is the difference between INNER JOIN and LEFT JOIN?

**Caleb Leshao (Interviewee):** INNER JOIN returns only matching records from both tables. LEFT JOIN returns all records from the left table, including those without a match in the right table.

### 10. What is GROUP BY?

**Suya Nangabo (Interviewer):** What is GROUP BY?

**Caleb Leshao (Interviewee):** GROUP BY organizes records with similar values into groups. It is commonly used with functions such as COUNT, SUM, and AVG.

Example:

```sql
SELECT region, SUM(sales)
FROM sales
GROUP BY region;
```

This calculates total sales for each region.

### 11. What are aggregate functions?

**Suya Nangabo (Interviewer):** What are aggregate functions?

**Caleb Leshao (Interviewee):** Aggregate functions perform calculations on multiple records and return a result.

Examples include:
- COUNT() – Counts records.
- SUM() – Calculates totals.
- AVG() – Calculates averages.
- MIN() – Finds the smallest value.
- MAX() – Finds the largest value.

### 12. What is a primary key?

**Suya Nangabo (Interviewer):** What is a primary key?

**Caleb Leshao (Interviewee):** A primary key is a column or combination of columns that uniquely identifies each record in a database table. For example, Student_ID can identify a student.

### 13. What is a foreign key?

**Suya Nangabo (Interviewer):** What is a foreign key?

**Caleb Leshao (Interviewee):** A foreign key is a column that references a primary key in another table. It helps establish relationships between database tables.

### 14. How do you find duplicate records in SQL?

**Suya Nangabo (Interviewer):** How do you find duplicate records in SQL?

**Caleb Leshao (Interviewee):** I use GROUP BY and HAVING to identify repeated values.

```sql
SELECT Student_ID, COUNT(*)
FROM Students
GROUP BY Student_ID
HAVING COUNT(*) > 1;
```

This identifies Student_ID values appearing more than once.

### 15. What is NULL in SQL?

**Suya Nangabo (Interviewer):** What is NULL in SQL?

**Caleb Leshao (Interviewee):** NULL represents a missing or unknown value. It is different from zero or an empty string.

I use IS NULL to identify missing values.

```sql
SELECT *
FROM Students
WHERE Student_ID IS NULL;
```

---

## PART 3: PYTHON AND PANDAS INTERVIEW QUESTIONS

### 16. What is Python?

**Suya Nangabo (Interviewer):** What is Python?

**Caleb Leshao (Interviewee):** Python is a high-level programming language used for automation, data analysis, machine learning, and web development. It is popular in Data Analytics because of libraries such as Pandas, NumPy, Matplotlib, and Seaborn.

### 17. What is Pandas?

**Suya Nangabo (Interviewer):** What is Pandas?

**Caleb Leshao (Interviewee):** Pandas is a Python library used for data manipulation and analysis. It helps read datasets, clean information, filter records, and calculate statistics.

### 18. What is NumPy?

**Suya Nangabo (Interviewer):** What is NumPy?

**Caleb Leshao (Interviewee):** NumPy is a Python library used for numerical computing. It supports arrays, mathematical operations, and numerical calculations.

### 19. What is a DataFrame?

**Suya Nangabo (Interviewer):** What is a DataFrame?

**Caleb Leshao (Interviewee):** A DataFrame is a two-dimensional data structure in Pandas. It contains rows and columns, similar to a spreadsheet or database table.

### 20. How do you load a CSV file in Pandas?

**Suya Nangabo (Interviewer):** How do you load a CSV file in Pandas?

**Caleb Leshao (Interviewee):** I use the read_csv() function.

```python
import pandas as pd

df = pd.read_csv("data.csv")
```

This loads the CSV file into a Pandas DataFrame.

### 21. How do you inspect a dataset?

**Suya Nangabo (Interviewer):** How do you inspect a dataset?

**Caleb Leshao (Interviewee):** I use Pandas commands such as:

```python
df.head()
df.tail()
df.shape
df.info()
df.describe()
df.isnull().sum()
```

These help me understand the records, dimensions, data types, summary statistics, and missing values.

### 22. How do you handle missing values?

**Suya Nangabo (Interviewer):** How do you handle missing values?

**Caleb Leshao (Interviewee):** First, I identify missing values using:

```python
df.isnull().sum()
```

Then I investigate why the values are missing. Depending on the situation, I may remove incomplete records or fill numerical values using the mean or median. For categorical values, I may use the mode.

### 23. How do you remove duplicates in Pandas?

**Suya Nangabo (Interviewer):** How do you remove duplicates in Pandas?

**Caleb Leshao (Interviewee):** I use drop_duplicates().

```python
df.drop_duplicates(inplace=True)
```

Before removing duplicates, I check whether they are genuine duplicates or valid repeated records.

### 24. What is data cleaning?

**Suya Nangabo (Interviewer):** What is data cleaning?

**Caleb Leshao (Interviewee):** Data cleaning is the process of identifying and correcting problems in a dataset. It includes handling missing values, removing duplicates, correcting inconsistent formats, and checking invalid values.

### 25. What is the difference between loc and iloc?

**Suya Nangabo (Interviewer):** What is the difference between loc and iloc?

**Caleb Leshao (Interviewee):** loc selects rows and columns using labels, while iloc selects them using integer positions.

Example:

```python
df.loc[0, "Name"]
df.iloc[0, 1]
```

### 26. How do you filter data using Pandas?

**Suya Nangabo (Interviewer):** How do you filter data using Pandas?

**Caleb Leshao (Interviewee):** I use conditional filtering.

```python
df[df["Age"] > 18]
```

This returns records where the Age column is greater than 18.

### 27. What is a function in Python?

**Suya Nangabo (Interviewer):** What is a function in Python?

**Caleb Leshao (Interviewee):** A function is a reusable block of code designed to perform a particular task.

Example:

```python
def calculate_total(a, b):
    return a + b
```

This function adds two numbers and returns the result.

---

## PART 4: STATISTICS AND DATA ANALYSIS

### 28. What is the difference between mean, median, and mode?

**Suya Nangabo (Interviewer):** What is the difference between mean, median, and mode?

**Caleb Leshao (Interviewee):**
- Mean is the average of all values.
- Median is the middle value when values are arranged in order.
- Mode is the most frequently occurring value.

The median is often useful when data contains extreme values.

### 29. What is an outlier?

**Suya Nangabo (Interviewer):** What is an outlier?

**Caleb Leshao (Interviewee):** An outlier is a value that is unusually far from other observations in a dataset. I can identify outliers using box plots, the IQR method, or standard deviation. I investigate them before deciding whether to retain, correct, or remove them.

### 30. What is correlation?

**Suya Nangabo (Interviewer):** What is correlation?

**Caleb Leshao (Interviewee):** Correlation measures the strength and direction of the relationship between two variables. Its coefficient ranges from -1 to +1.

A positive value shows a positive relationship, a negative value shows a negative relationship, and zero indicates no linear relationship.

### 31. What is a p-value?

**Suya Nangabo (Interviewer):** What is a p-value?

**Caleb Leshao (Interviewee):** A p-value helps evaluate evidence against a statistical null hypothesis. A common significance level is 0.05. If the p-value is below 0.05, the result is often considered statistically significant.

### 32. What is hypothesis testing?

**Suya Nangabo (Interviewer):** What is hypothesis testing?

**Caleb Leshao (Interviewee):** Hypothesis testing is a statistical method used to evaluate a claim using sample data.

The process involves:
1. Formulating a null hypothesis.
2. Formulating an alternative hypothesis.
3. Choosing a significance level.
4. Performing an appropriate statistical test.
5. Interpreting the results.

### 33. What is the difference between correlation and causation?

**Suya Nangabo (Interviewer):** What is the difference between correlation and causation?

**Caleb Leshao (Interviewee):** Correlation means two variables are associated. Causation means a change in one variable directly produces a change in another. Correlation alone does not prove causation.

### 34. What is standard deviation?

**Suya Nangabo (Interviewer):** What is standard deviation?

**Caleb Leshao (Interviewee):** Standard deviation measures how spread out values are around their mean. A small standard deviation means values are close to the mean, while a large one means they are more spread out.

### 35. What is exploratory data analysis (EDA)?

**Suya Nangabo (Interviewer):** What is exploratory data analysis?

**Caleb Leshao (Interviewee):** EDA is the process of examining and understanding a dataset before deeper analysis. It includes checking missing values, duplicates, data types, distributions, relationships, and patterns.

---

## PART 5: DATA VISUALIZATION AND REPORTING

### 36. What is data visualization?

**Suya Nangabo (Interviewer):** What is data visualization?

**Caleb Leshao (Interviewee):** Data visualization is presenting data using charts, graphs, and dashboards. It helps people understand trends, comparisons, relationships, and patterns.

### 37. What is a dashboard?

**Suya Nangabo (Interviewer):** What is a dashboard?

**Caleb Leshao (Interviewee):** A dashboard is a visual summary of important information and performance indicators. It helps stakeholders monitor performance and make informed decisions.

### 38. What is Looker Studio?

**Suya Nangabo (Interviewer):** What is Looker Studio?

**Caleb Leshao (Interviewee):** Looker Studio is a Google tool used to create interactive reports and dashboards. It presents information using charts, tables, filters, and scorecards.

### 39. Which chart would you use to compare categories?

**Suya Nangabo (Interviewer):** Which chart would you use to compare categories?

**Caleb Leshao (Interviewee):** I would use a bar chart. For example, it can compare sales by region or average performance by school.

### 40. Which chart would you use to show trends over time?

**Suya Nangabo (Interviewer):** Which chart would you use to show trends over time?

**Caleb Leshao (Interviewee):** I would use a line chart because it clearly shows changes over time, such as monthly sales or academic performance across terms.

### 41. How do you communicate findings to non-technical stakeholders?

**Suya Nangabo (Interviewer):** How do you communicate findings to non-technical stakeholders?

**Caleb Leshao (Interviewee):** I use simple language, clear visualizations, and relevant examples. I focus on the main findings, what they mean, and the actions stakeholders can take. My teaching background helps me explain complex information clearly.

---

## PART 6: PRACTICAL PROBLEM-SOLVING QUESTIONS

### 42. How would you investigate a sudden drop in sales?

**Suya Nangabo (Interviewer):** How would you investigate a sudden drop in sales?

**Caleb Leshao (Interviewee):** First, I would check the data for missing or incorrect records. Then I would compare sales across different periods, products, locations, and agents using SQL or Python.

I would investigate possible causes such as price changes, stock shortages, and reduced customer demand. Finally, I would communicate my findings and recommendations.

### 43. What would you do if you received a very large dataset?

**Suya Nangabo (Interviewer):** What would you do if you received a very large dataset?

**Caleb Leshao (Interviewee):** I would first inspect its structure and understand the purpose of the analysis. Then I would check data quality, select relevant columns, and use tools such as Python Pandas and SQL.

For very large datasets, I would consider database queries and processing data in manageable chunks.

### 44. What would you do if your analysis produced unexpected results?

**Suya Nangabo (Interviewer):** What would you do if your analysis produced unexpected results?

**Caleb Leshao (Interviewee):** I would review the source data, check calculations, inspect filtering conditions, and verify each analysis step. I would also compare results using alternative methods where appropriate before communicating my findings.

### 45. How do you ensure data accuracy?

**Suya Nangabo (Interviewer):** How do you ensure data accuracy?

**Caleb Leshao (Interviewee):** I check for missing values, duplicates, invalid entries, inconsistent formats, and incorrect data types. I also validate calculations, compare totals with source information, and document the cleaning process.

---

## PART 7: QUESTIONS ABOUT YOUR ACTUAL PROJECTS

### 46. Tell me about your Student Performance Analytics capstone.

**Suya Nangabo (Interviewer):** Tell me about your Student Performance Analytics capstone.

**Caleb Leshao (Interviewee):** My capstone involved analysing 12,000 academic records. I used Python and Pandas for data cleaning and exploratory analysis, SQL for investigating performance patterns, and statistical methods to examine relationships between variables.

I also created a Looker Studio dashboard to communicate key performance indicators. The project strengthened my skills in data preparation, analysis, and reporting.

### 47. What was the most important finding in your student performance project?

**Suya Nangabo (Interviewer):** What was the most important finding in your student performance project?

**Caleb Leshao (Interviewee):** The average academic performance was approximately 65.66, and the record-level pass rate was 95.50%.

I also found a positive relationship between attendance and academic performance, with a correlation of approximately 0.475.

### 48. Tell me about your Gikomba sales analysis.

**Suya Nangabo (Interviewer):** Tell me about your Gikomba sales analysis.

**Caleb Leshao (Interviewee):** I analysed sales data from a Gikomba market stall. Total sales were KES 46,450. I found that sales increased by approximately 10.66% in Week 2 compared with Week 1.

I also compared weekday and weekend sales patterns.

### 49. Tell me about your Duka sales analysis.

**Suya Nangabo (Interviewer):** Tell me about your Duka sales analysis.

**Caleb Leshao (Interviewee):** I worked on a sales dataset with total revenue of KES 71,792,500. I examined revenue across locations and months and investigated data quality issues involving agent records.

The project helped me practise data cleaning and generating business insights.

### 50. Tell me about your PesaPap analytics project.

**Suya Nangabo (Interviewer):** Tell me about your PesaPap analytics project.

**Caleb Leshao (Interviewee):** I analysed mobile money user and transaction data to understand customer activation and transaction behaviour.

I used Python and statistical methods to examine an experiment involving two groups. The analysis produced an estimated lift of 31.96%, with a chi-square test p-value of approximately 0.0052.

The project helped me understand customer analytics, A/B testing, and statistical significance.

---

## PART 8: BEHAVIOURAL INTERVIEW QUESTIONS

### 51. Tell me about a difficult problem you solved. (STAR Story 1)

**Suya Nangabo (Interviewer):** Tell me about a difficult problem you solved.

**Caleb Leshao (Interviewee):**

- **Situation:** During my Data Analytics training, I worked on a sales analysis project with duplicate records, missing values, and inconsistent data.
- **Task:** My responsibility was to clean the dataset and prepare it for accurate analysis.
- **Action:** I used Python Pandas to identify duplicates, investigate missing values, and correct inconsistencies. I then used SQL to analyse the cleaned data.
- **Result:** I prepared a cleaner dataset and generated useful sales insights that could support better decision-making.

### 52. Tell me about a time you worked towards a challenging goal. (STAR Story 2)

**Suya Nangabo (Interviewer):** Tell me about a time you worked towards a challenging goal.

**Caleb Leshao (Interviewee):**

- **Situation:** During my analytics training, I was assigned an end-to-end Student Performance Analytics capstone involving 12,000 academic records.
- **Task:** I needed to clean the data, analyse student performance, and communicate the findings clearly.
- **Action:** I divided the work into stages and used Python, Pandas, SQL, statistical analysis, and Looker Studio to complete the project.
- **Result:** I completed the analysis and produced a dashboard presenting key findings, including an average academic performance score of 65.66 and a record-level pass rate of 95.50%.

### 53. How do you handle pressure and deadlines?

**Suya Nangabo (Interviewer):** How do you handle pressure and deadlines?

**Caleb Leshao (Interviewee):** I break large tasks into smaller activities and prioritize them according to importance and deadlines. My teaching experience has helped me develop time management, preparation, and organization skills.

### 54. How do you handle feedback?

**Suya Nangabo (Interviewer):** How do you handle feedback?

**Caleb Leshao (Interviewee):** I see feedback as an opportunity to improve. I listen carefully, identify what needs to change, and apply the recommendations. Feedback during my analytics training helped me improve my project documentation and communication.

### 55. How do you work in a team?

**Suya Nangabo (Interviewer):** How do you work in a team?

**Caleb Leshao (Interviewee):** I communicate clearly, listen to other people's ideas, share information, and contribute to common goals. My teaching experience has helped me work with different people and explain ideas effectively.



### MY PROFESSIONAL CLOSING STATEMENT

**Caleb Leshao (Interviewee):**

I am a developing Junior Data Analyst with a teaching background and practical analytics training. I have hands-on experience using Python, SQL, data cleaning, statistical analysis, and data visualization.

I am eager to continue learning, gain professional experience, and contribute to data-driven decision-making.

---

## HOW I SHOULD STUDY

| Day | Topics |
|---|---|
| Day 1 | Personal introduction and SQL |
| Day 2 | Python and Pandas |
| Day 3 | Statistics and EDA |
| Day 4 | Visualization and problem-solving |
| Day 5 | A1–A5 projects and capstone |
| Day 6 | Behavioural questions |
| Day 7 | Mock interview practice |

**Important:** I should understand the answers rather than memorize every word. I should practise explaining each answer naturally and confidently.
