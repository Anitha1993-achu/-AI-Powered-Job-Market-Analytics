 # 🤖 AI-Powered Job Market Analytics Dashboard
 
 <img width="936" height="412" alt="AI job market final dashboard 1" src="https://github.com/user-attachments/assets/846ddd5a-a948-45c5-ac0e-0b7a718c5b1f" />

## 📌 Project Overview

The **AI-Powered Job Market Analytics Dashboard** is a data analytics project developed using Tableau to explore and understand the global Artificial Intelligence job market.

The project analyzes job opportunities, salary distributions, experience requirements, employment types, work modes, and in-demand technical skills across different countries.

The main objective is to identify AI career opportunities, understand salary trends, and discover the technical skills required in the growing AI industry.

## 🎯 Project Objectives

- Analyze AI job opportunities across different countries.
- Identify job titles with the highest number of openings.
- Compare salary distributions across experience levels.
- Understand Remote, Hybrid, and Onsite work preferences.
- Identify the most frequently required technical skills.
- Explore salary ranges using histogram analysis.
- Develop interactive dashboards with filters for dynamic analysis.

## 🛠️ Tools & Technologies

- **Tableau Desktop** – Data visualization and dashboard development.
- **Microsoft Excel /** – Dataset storage and initial data exploration.
- **Tableau Calculated Fields** – KPI creation and analytical calculations.
- **Tableau Data Modeling** – Fact and dimension table organization.

## 📂 Dataset Information

The AI Job Market Dataset contains:

- **Total Records:** 250
- **Total Columns:** 8
- **Countries Covered:** 8

### Dataset Columns

| Column Name | Description |
|---|---|
| Job ID | Unique job identification |
| Job Title | AI-related job designation |
| Country | Job location |
| Work Mode | Remote, Hybrid, or Onsite |
| Experience Level | Required experience category |
| Salary (USD) | Annual salary in USD |
| Required Skills | Technical skills required |
| Job Openings | Number of available positions |

## 🧹 Data Cleaning & Transformation

The following data preparation steps were performed in Tableau:

1. Imported the dataset from Excel.
2. Checked all columns for missing and null values.
3. Checked duplicate records using Job ID.
4. Verified unique Job ID records.
5. Assigned appropriate data types.
6. Ensured Salary (USD) and Job Openings were numeric.
7. Verified categorical fields.
8. Reviewed Required Skills for consistent formatting.

**Data Quality Result:** No missing values or duplicate Job IDs were identified.

## 🗂️ Data Modeling

A logical data model was designed to organize the dataset.

### Fact Table
**Fact_Job_Market**
- Job ID
- Salary (USD)
- Job Openings

### Dimension Tables
- **Dim_Job:** Job ID, Job Title
- **Dim_Country:** Country
- **Dim_Work_Mode:** Work Mode
- **Dim_Experience:** Experience Level
- **Dim_Skill:** Individual Required Skills

The Required Skills field can be split by comma into individual skill records to support detailed skill-level analysis.

## 📊 Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

- Total Job Records
- Total Job Openings
- Total Countries
- Average Salary
- Maximum Salary
- Minimum Salary

## 📈 Dashboard Visualizations

The dashboard contains the following visualizations:

1. **Job Opportunities by Country** – Identifies countries with the highest job opportunities using a geographical map.
2. **Job Openings by Job Title** – Compares job openings across AI-related job roles.
3. **Average Salary by Experience Level** – Analyzes salary differences across experience categories.
4. **Job Distribution by Work Mode** – Displays Remote, Hybrid, and Onsite opportunities.
5. **Top 10 Required Skills** – Highlights the most frequently demanded technical skills.
6. **Salary Distribution Analysis** – Uses a histogram to understand salary ranges across job records.

## 🎛️ Interactive Dashboard Features

Interactive filters allow users to explore the dataset dynamically.

Available filters:
- Country
- Job Title
- Work Mode
- Experience Level

Users can select different categories to compare job opportunities, salary trends, and skill requirements.

## 🔍 Key Insights & Findings

The analysis identified the following findings:

- A total of **250 job records** are available across 8 countries.
- **Australia** has the highest number of job records, with 44.
- **Hybrid work** is the most common work mode, with 90 records.
- **Mid-level positions** represent the largest experience category, with 101 records.
- **LLM Engineer** has the highest total job openings, with 397.
- **Python** is the most frequently listed skill, appearing in 161 job records.
- The average salary across all job records is approximately **$121,636**.

## 💡 Business Value

This project helps users and aspiring AI professionals:

- Understand the demand for AI-related job roles.
- Identify countries offering more AI job opportunities.
- Compare salaries based on experience levels.
- Discover important technical skills required by employers.
- Explore employment preferences across different work modes.
- Make informed career development decisions.

## 🏁 Conclusion

The AI-Powered Job Market Analytics Dashboard demonstrates the use of Tableau for data transformation, data modeling, calculated fields, and interactive data visualization.

The project provides meaningful insights into global AI job opportunities, salary trends, experience requirements, work preferences, and in-demand technical skills.

It showcases practical data analytics skills and the ability to transform raw job market data into meaningful business insights through interactive dashboards.

---

### 👩‍💻 Project Category
**Data Analytics | Tableau | Business Intelligence | AI Job Market Analysis**


`#Tableau` `#DataAnalytics` `#DataVisualization` `#BusinessIntelligence` `#AIJobs` `#DashboardDevelopment` `#DataCleaning` `#JobMarketAnalysis`
