📊 Student Performance Analysis | Excel, Python & Power BI
📌 Project Overview

Student Performance Analysis is an end-to-end data analytics project that explores students' academic performance using Microsoft Excel, Python, and Power BI.

The project analyzes academic records of 2,012 students to identify patterns in marks, attendance, study hours, subject-wise performance, and academic risk.

Python is used for data cleaning, exploratory data analysis (EDA), and visualization. Excel supports data analysis and reporting, while Power BI provides an interactive dashboard for monitoring key performance indicators (KPIs).

🎯 Project Objectives
Analyze academic performance across 2,012 student records.
Calculate average marks, percentages, and pass rates.
Compare student performance across grades and sections.
Analyze subject-wise academic performance.
Study the relationship between attendance and academic results.
Examine the relationship between study hours and student performance.
Identify academically at-risk students.
Develop an interactive Power BI dashboard.
🛠️ Tools & Technologies
Tool	Purpose
Microsoft Excel	Data analysis, formulas, PivotTables and reporting
Python	Data cleaning and exploratory analysis
Pandas	Data manipulation
NumPy	Numerical calculations
Matplotlib	Data visualization
Seaborn	Statistical visualization
Jupyter Notebook	Python analysis
Power BI	Interactive dashboard development
DAX	KPI calculations and measures
📂 Dataset Description

The dataset contains 2,012 student records with academic, demographic, and behavioral information.

Dataset attributes
StudentID
Name
Gender
Grade
Section
Attendance (%)
Study Hours (per day)
Mathematics Marks
Science Marks
English Marks
History Marks
Computer Marks
Parent Education
Study Mode
Total Marks
Percentage
Overall Grade
Result
Performance Band
🔄 Project Workflow
Import the student performance dataset.
Perform data cleaning and preprocessing.
Analyze data using Python and Excel.
Conduct Exploratory Data Analysis (EDA).
Generate visualizations using Matplotlib and Seaborn.
Import the prepared dataset into Power BI.
Create DAX measures for KPIs.
Develop an interactive dashboard.
Analyze academic performance and identify at-risk students.
🐍 Python Analysis

Python was used to perform data cleaning, statistical analysis, and visualization.

Analysis performed
Average Percentage by Grade
Average Percentage by Section
Percentage Distribution
Performance Band Distribution
Subject-wise Performance Analysis
Attendance Analysis
Study Hours Analysis
Correlation Analysis
Libraries used
Pandas
NumPy
Matplotlib
Seaborn
📗 Microsoft Excel Analysis

Excel is used for organizing, analyzing, and summarizing student records.

Excel operations
Data cleaning and formatting
Excel formulas for calculating totals and percentages
Conditional formatting
PivotTables
PivotCharts
Student performance summaries
Grade-wise and subject-wise analysis
📊 Power BI Dashboard

An interactive Power BI dashboard was developed to visualize student performance and academic indicators.

Key Performance Indicators (KPIs)
KPI	Reported Value
Total Students	2,012
Average Percentage	71.84
Overall Pass Rate	99.90%
Average Attendance	84.59%
At-Risk Students	34
Dashboard visualizations
Average Percentage by Grade
Average Percentage by Section
Overall Grade Distribution
Study Hours vs Percentage
At-Risk Students Table
Interactive Filters
Grade
Section
Gender

These slicers allow users to explore academic performance across different student groups.

🧮 DAX Measures
1. Total Students
dax
Total Students =
COUNTROWS(StudentPerformance)

2. Average Percentage
dax
Avg Percentage =
AVERAGE(StudentPerformance[Percentage])

3. Average Attendance
dax
Avg Attendance =
AVERAGE(StudentPerformance[Attendance(%)])

4. Pass Rate
dax
Pass Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS(StudentPerformance),
        StudentPerformance[Result] = "Pass"
    ),
    COUNTROWS(StudentPerformance),
    0
)

📈 Key Insights

Based on the reported dashboard metrics:

The dataset covers 2,012 students.
The average academic percentage is 71.84.
The overall pass rate is 99.90%.
Average student attendance is 84.59%.
34 students are classified under the At-Risk performance band.
Subject-wise and grade-wise analysis helps compare academic performance.
Attendance and study-hour analysis helps explore factors associated with academic outcomes.
📁 Project Structure
text
Student-Performance-Analysis/
│
├── data/
│   └── student_performance_clean.csv
│
├── python/
│   └── student_performance_analysis.ipynb
│
├── visualizations/
│   ├── average_percentage_grade.png
│   ├── average_percentage_section.png
│   ├── percentage_distribution.png
│   ├── performance_band.png
│   └── correlation_heatmap.png
│
├── powerbi/
│   └── Student_Performance_Analysis.pbix
│
├── screenshots/
│   └── Student_Performance_Dashboard.png
│
├── excel/
│   └── Student_Performance_Analysis.xlsx
│
└── README.md


Note: Add the Excel folder and workbook if the workbook is part of your actual project. Adjust filenames to match the uploaded files.

🚀 How to Run the Project
Step 1: Clone the repository
bash
git clone https://github.com/K-Rushikesh06/Student-Performance-Analysis.git

Step 2: Navigate to the project folder
bash
cd Student-Performance-Analysis

Step 3: Install Python libraries
bash
pip install pandas numpy matplotlib seaborn jupyter

Step 4: Launch Jupyter Notebook
bash
jupyter notebook

Step 5: Run Python analysis

Open the notebook inside the python/ folder and execute the cells.

Step 6: Open the Power BI dashboard

Open the .pbix file from the powerbi/ folder using Microsoft Power BI Desktop.

Step 7: Explore the dashboard

Use the available slicers and visualizations to analyze student performance.

💡 Skills Demonstrated

Data Analytics

Data Cleaning
Exploratory Data Analysis
Statistical Analysis
Correlation Analysis
Data Visualization
Performance Analysis

Python

Pandas
NumPy
Matplotlib
Seaborn

Microsoft Excel

Data Cleaning
Formulas
PivotTables
PivotCharts
Conditional Formatting

Power BI

Data Modeling
DAX
KPI Development
Interactive Dashboards
Data Visualization
📌 Project Outcome

Successfully developed a student performance analytics solution using Python, Excel, and Power BI to analyze 2,012 student records, visualize academic trends, monitor key performance indicators, and identify 34 academically at-risk students.

👨‍💻 Author

Rushikesh Kale

GitHub: https://github.com/K-Rushikesh06

⭐ If you find this project useful, consider giving the repository a star!
