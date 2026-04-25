# Crime Data Analysis – Los Angeles Crime Dataset

## Project Overview

This project focuses on analyzing crime data from Los Angeles to identify criminal patterns, understand victim demographics, detect high-risk areas, and support better decision-making for public safety.

The main objective of this project is to help the Los Angeles Police Department (LAPD) allocate resources effectively by understanding where crimes happen most, what types of crimes are most common, and which groups are most affected.

This project demonstrates practical skills in:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Data Preprocessing
- Business Insight Generation
- Python for Data Analytics

---

## Business Problem

Los Angeles is one of the largest cities in the United States, with a high population density and a large volume of reported crimes.

The LAPD needs data-driven insights to answer important questions such as:

- Which crimes happen most frequently?
- Which areas have the highest crime rates?
- Which age groups are most affected?
- Are males or females more likely to be victims?
- What weapons are most commonly used?
- How are cases distributed by status?

By answering these questions, police departments can improve:

- Resource allocation
- Patrol planning
- Crime prevention strategies
- Public safety initiatives

---

## Dataset Information

The dataset used is:

**crimes.csv**

It is a modified version of the original Los Angeles Open Data crime dataset.

The dataset contains crime reports with detailed information about each case.

### Main Columns Used

| Column | Description |
|---|---|
| DR_NO | Unique division record number |
| Date Rptd | Date when the crime was reported |
| DATE OCC | Date when the crime occurred |
| TIME OCC | Time of crime occurrence |
| AREA NAME | Geographic patrol division |
| Crm Cd Desc | Crime description |
| Vict Age | Victim age |
| Vict Sex | Victim gender |
| Vict Descent | Victim descent |
| Weapon Desc | Weapon used |
| Status Desc | Case investigation status |
| LOCATION | Crime location |

---

## Tools & Technologies Used

### Programming Language

- Python

### Libraries

- Pandas → Data cleaning and manipulation
- NumPy → Numerical operations
- Matplotlib → Data visualization
- Seaborn → Advanced statistical visualization

### Platform

- Google Colab
- Jupyter Notebook

---

## Project Workflow

The project was divided into two major phases:

### 1. Data Cleaning

### 2. Data Analysis & Visualization

---

# Phase 1 — Data Cleaning

Before starting the analysis, the dataset required preprocessing to improve data quality and ensure accurate results.

---

## Step 1: Initial Data Exploration

The following functions were used:

```python
crimes.head()
crimes.tail()
crimes.info()
crimes.describe()
crimes.shape

This helped understand:

Number of rows and columns
Data types
Missing values
General structure of the dataset
## Step 2: Handling Missing Values

# Missing values were found in important columns such as:

Vict Sex
Weapon Desc
Vict Descent

# They were handled using:

crimes['Vict Sex'] = crimes['Vict Sex'].fillna('Unknown')
crimes['Weapon Desc'] = crimes['Weapon Desc'].fillna('Unknown')
crimes['Vict Descent'] = crimes['Vict Descent'].fillna('X')
Why?

Missing values can distort analysis results and reduce data quality.

Replacing them with meaningful labels improves consistency.

## Step 3: Checking Duplicates
crimes.duplicated().sum()

This step ensured there were no duplicate records affecting the analysis.

## Step 4: Text Cleaning

Several text columns were cleaned using:

.str.strip()
.str.capitalize()

# Applied on:

AREA NAME
Crm Cd Desc
Weapon Desc
Status Desc
LOCATION
Why?

# To remove:

Extra spaces
Inconsistent formatting
Capitalization issues

This improves grouping and visualization accuracy.

## Step 5: Date & Time Formatting
TIME OCC Conversion
crimes['TIME OCC']

was converted to proper time format.

Date Columns Converted
Date Rptd
DATE OCC

were converted into datetime format using:

pd.to_datetime()
Why?

This allows better time-based analysis such as yearly crime trends.

# Phase 2 — Data Analysis & Visualization

After cleaning the data, several business questions were answered using visual analysis.

## Analysis 1 — Top 10 Crime Types
Objective

Identify the most common crimes in Los Angeles.

Visualization

Bar Chart

Business Insight

This helps determine where prevention strategies should focus most.

Frequent crime categories usually require stronger law enforcement attention.

## Analysis 2 — Top 10 Areas by Crime Count
Objective

Identify areas with the highest number of crimes.

Visualization

Bar Chart

Business Insight

This helps detect crime hotspots and improves:

Patrol planning
Security investment
Police station resource allocation
## Analysis 3 — Victim Gender Distribution
Objective

Understand whether crimes affect males or females more frequently.

Visualization

Pie Chart

Business Insight

Victim demographics help support:

Public awareness campaigns
Targeted protection programs
Gender-based safety planning
Analysis 4 — Victim Age Distribution
Objective

Identify which age groups are most vulnerable to crime.

Visualization

Histogram

Business Insight

This helps determine high-risk age categories and supports targeted safety policies.

## Analysis 5 — Crimes by Year
Objective

Track how crime changes over time.

Visualization

Line Chart

Business Insight

This helps identify whether crime is:

Increasing
Decreasing
Stable over time

It supports long-term public safety strategy planning.

## Analysis 6 — Top 10 Weapons Used
Objective

Identify the most commonly used weapons in crimes.

Visualization

Bar Chart

Business Insight

Understanding weapon usage helps improve:

Police preparedness
Emergency response
Public safety planning
## Analysis 7 — Case Status Distribution
Objective

Understand how cases are classified and resolved.

Visualization

Bar Chart

Business Insight

This helps evaluate:

Investigation progress
Case closure efficiency
Operational effectiveness of law enforcement
Key Skills Demonstrated

## This project highlights strong practical skills in:

Data Cleaning
Data Wrangling
Missing Value Handling
Data Type Conversion
Exploratory Data Analysis
Visualization Design
Insight Extraction
Problem Solving
Business Thinking
Challenges Faced

During the project, several challenges were encountered:

1. Missing Values

Important columns had missing values that required careful handling.

2. Inconsistent Formatting

Text columns contained formatting issues such as spaces and inconsistent capitalization.

3. Time Data Complexity

Time columns needed preprocessing before proper analysis.

4. Large Dataset Management

Handling large records required structured cleaning and efficient analysis methods.

5. Visualization Selection

Choosing the right chart for each business question was important for clear storytelling.

Business Value

This project provides real-world value for:

Police Departments
Government Decision-Makers
Public Safety Organizations
Security Planning Teams

It supports:

Better crime prevention
Smarter police deployment
Safer communities
Data-driven public policy decisions
Final Conclusion

Crime data analysis plays a critical role in improving public safety.

Through this project, important insights were discovered regarding:

Crime concentration
Victim demographics
High-risk locations
Weapon usage
Case investigation patterns
Crime evolution over time

This project shows how raw crime records can be transformed into meaningful business insights using Python and data analytics.

It demonstrates how data can support smarter decisions and stronger public safety strategies.

## Author

Data Analyst Portfolio Project

Skills

Python | SQL | Excel | Power BI | Data Visualization | EDA | Business Insights
