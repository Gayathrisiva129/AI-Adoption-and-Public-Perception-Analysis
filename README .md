# AI Adoption and Public Perception Analysis
*An analysis of AI awareness, usage patterns, public trust, and the impact of AI on employment and productivity.*

## 📖 Table of Contents
- [Project Overview](#-Project-overview)
- [Objectives](#-Objectives)
- [Dataset Information](#-Dataset-Information)
- [Tools & Technologies](#-Tools--technologies)
- [Data Cleaning & Preparation](#-Data-cleaning--preparation)
- [Exploratory Data Analysis (EDA)](#-Exploratory-Data-Analysis-(EDA))
- [Python EDA (Google Colab](#-Python-EDA-(Google-Colab))
- [DAX (Power BI)](#-DAX-(Power-BI))
- [Power BI Dashboard Overview](#-Power-BI-Dashboard_Overview)
- [Key Insights](#-Key-insights)
- [Recommendations](#-Recommendations)
- [Limitations](#-Limitations)
- [Conclusion](#-Conclusion)
- [How to Use](#-How-to-use)
- [Behind the Analysis] (#-Behind-the-Analysis)

## 📊 Project Overview
This project focuses on analysing AI Adoption and Public Perception across different countries and age groups using survey data. It explores how people are aware of and use Artificial Intelligence in their daily lives, education, and workplaces.

The analysis aims to understand public awareness, trust in AI, usage patterns, and people's opinions about the impact of AI on job opportunities and productivity. Python was used for data cleaning and exploratory data analysis, while Power BI was used to create an interactive dashboard to present the findings and key insights.


## 🎯 Objectives

The main objectives of this project are:
To analyse AI adoption across different countries and age groups.
To understand people's awareness and usage of Artificial Intelligence.
To examine public trust and confidence in AI.
To identify how AI is used in social media, education, and workplaces.
To analyse public opinions about AI's impact on productivity and job opportunities.
To present meaningful insights through Python visualizations and an interactive Power BI dashboard.

## 📁 Dataset Information

The dataset used in this project was collected from the United Nations Development Programme (UNDP) AI Survey (2024–2025).
Total Records: 21,214 survey responses
Data Type: Survey Data
Coverage: Multiple countries
Main Dataset: AI adoption and public perception responses
Additional Dataset: Survey duration, age, and AI usage in social media, work, and education
Key Features:
Country and Age Group
Gender, Education, and Employment
AI Knowledge and Usage Frequency
Public Trust and AI Confidence
AI Usage in Social Media, Work, and Education
Productivity Impact and Job Impact

## 🛠️ Tools & Technologies
- **Programming Language:** Python
-**Libraries:** Pandas, NumPy, Matplotlib, Seaborn
-**Data Visualization:** Power BI,Matplotlib
-**Data Analysis:** Exploratory Data Analysis (EDA)
-**Dashboard Calculations:** DAX
-**Development Environment:** Google Collab
-**Documentation & Version Control:** GitHub

## 🧹 Data Cleaning & Preparation
he following steps were performed to prepare the dataset for analysis:
Missing Values: Identified missing values and assigned separate codes for "Don't know" (-1) and "Prefer not to answer" (-2), where applicable.
Duplicate Removal: Checked and removed duplicate records to maintain data accuracy.
Data Type Conversion: Converted the survey date column into the appropriate date format and corrected data types.
Column Renaming: Standardized column names for better readability and consistency.
Data Merging: Combined the main dataset with additional features using Survey_ID.
Survey Duration Handling: Checked the survey duration column, validated its data type, and verified missing values.
Feature Transformation: Converted selected categorical responses into numerical scores to support analysis.
Data Validation: Checked missing values, duplicates, and data consistency after preprocessing.

## 🤖 AI Adoption Definition

AI adoption refers to the use of Artificial Intelligence by individuals in their daily lives, education, and workplaces.
AI User: A respondent who uses AI tools or applications.
AI Non-User: A respondent who does not currently use AI.
AI Awareness: The respondent's level of knowledge about Artificial Intelligence.
AI Usage Frequency: How often respondents use AI applications.
AI Work Usage: The use of AI tools for work-related tasks.
AI Education Usage: The use of AI tools for educational purposes.


## 🔍 Exploratory Data Analysis (EDA)
The following key questions were explored during the analysis:
Which countries show higher levels of AI adoption?
Which age groups use AI more frequently?
What are the common patterns in AI usage frequency?
How aware are people about Artificial Intelligence?
How much do people trust and feel confident about AI?
How is AI used in social media, education, and workplaces?
What are people's opinions about the impact of AI on job opportunities?
How do people perceive the impact of AI on workplace productivity?
Is there any relationship between AI awareness and usage frequency?
How does AI adoption vary across gender, education, and employment groups?

## 🐍 Python EDA (Google Colab)

Python was used in Google Colab to clean, process, and analyse the dataset. 
Various visualizations were created to explore AI adoption patterns and public perceptions.

The following libraries were used:
Pandas: Data manipulation and analysis.
NumPy: Numerical operations.
Matplotlib: Creating charts and visualizations.
Seaborn: Statistical data visualization.
Different charts were created to understand patterns across countries, 
age groups, AI usage, public trust, productivity, and job impact.


## 📊 DAX (Power BI)

DAX (Data Analysis Expressions) was used in Power BI to create measures for analysing AI adoption and survey responses.

The following measures were created:
Total Respondents
Total Countries
Average Age
Social Media AI Users
AI Work Users
AI Education Users
These measures help summarize the survey data and present key information through interactive dashboard cards and visualizations.


## 📊 Power BI Dashboard Overview

An interactive dashboard was developed using Power BI to explore AI adoption and public perception across different countries and demographic groups.
The dashboard includes the following visualizations:
Donut Chart: To show AI usage frequency.
Bar Chart: To compare AI adoption across different categories.
Clustered Column Chart: To compare AI usage across groups.
Stacked Column Chart: To display AI usage patterns across categories.
Line Chart: To explore trends and patterns in the survey data.
Area Chart: To compare AI usage across different groups.
Treemap: To present category-wise data distribution.
Funnel Chart: To show data distribution across different stages.
Ribbon Chart: To compare category rankings.
Waterfall Chart: To display changes across categories.
Pie Chart: To show the distribution of responses.
Decomposition Tree: To explore factors influencing AI adoption.
Interactive slicers were also added to filter and explore the dashboard data.
### Dashboard Screenshots
![AI Adoption Dashboard - Page 1](Dashboard%20imags/Power%20BI%20-page1.PNG)
![AI Adoption Dashboard - Page 2](Dashboard%20imags/Power%20BI%20-page2.PNG)


## 💡 Key Insights
List your top 3–5 findings in bullet points.
- **Insight 1:** Sales peaked in Q4, primarily driven by holiday promotions.
- **Insight 1:** The highest number of respondents reported never using AI, followed by those who use it once a month or less.
- **Insight 2:** "Somewhat" was the most common response for AI usage in work-related tasks.
- **Insight 3:** More respondents considered AI likely to improve productivity than those who had a negative opinion.
- **Insight 4:** The most common response regarding AI and job opportunities was "Likely".
- **Insight 5:** AI usage, awareness, and public perceptions varied across different survey categories.

## 🚀 Recommendations
"Conduct AI awareness campaigns to improve public understanding of Artificial Intelligence."
"Introduce practical AI training programmes for students and employees."
"Encourage organizations to adopt AI tools to improve workplace productivity."
"Provide skill development programmes to prepare employees for AI-related changes."
"Promote responsible AI usage to build public trust and confidence."

## ⚠️ Limitations

The analysis is based on survey responses and may not represent the views of the entire population.
The findings depend on the accuracy and completeness of the available survey data.
The dataset covers the 2024–2025 survey period, so AI adoption patterns may change over time.
The analysis focuses on exploratory data analysis; no predictive model has been developed yet.

## 🎯 Conclusion

This project helped explore AI adoption and public perception across different countries and age groups. Through Python analysis and Power BI visualizations, key patterns in AI awareness, usage, public trust, productivity, and job impact were identified. The interactive dashboard provides a clear view of the findings and helps better understand how people perceive and use AI.

## ⚙️ How to Use
1. Clone or download this GitHub repository.
2. Open the Python notebook in Google Colab.
3. Install the required libraries:
   !pip install pandas numpy matplotlib seaborn
4. Upload the main dataset and additional features dataset to Google Colab.
5. Run the notebook cells in sequence to perform data cleaning, preprocessing, and exploratory data analysis.
6. Open the Power BI file to explore the interactive dashboard and visualizations.
Requirements:
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Power BI Desktop

## 👩‍💻 Behind the Analysis

Gayathri Siva

Aspiring Data Analyst

Skills: Python, SQL, Excel, Power BI

GitHub: - [GitHub Profile](https://github.com/Gayathrisiva129)

LinkedIn: - [LinkedIn Profile](https://www.linkedin.com/in/gayathri-im-da)

 

