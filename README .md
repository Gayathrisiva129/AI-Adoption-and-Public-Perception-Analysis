# AI Adoption and Public Perception Analysis
*An analysis of AI awareness, usage patterns, public trust, and the impact of AI on employment and productivity.*

## 📖 Table of Contents
- [Project Overview](#-project-overview)
- [Objectives](#-Objectives)
- [Dataset Information](#-Dataset-Information)
- [Tools & Technologies](#-tools--technologies)
- [Data Cleaning & Preparation](#-data-cleaning--preparation)
- [Python EDA (Google Colab](#-Python-EDA-(Google-Colab))
- [DAX (Power BI)](#-DAX-(Power-BI))
- [Power BI Dashboard Overview](#-Power-BI-Dashboard_Overview)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations)
- [Limitations](#-Limitations)
- [Conclusion](#-Conclusion)
- [How to Use](#-how-to-use)

## 📊 Project Overview
This project focuses on analysing AI Adoption and Public Perception across different countries and age groups using survey data. It explores how people are aware of and use Artificial Intelligence in their daily lives, education, and workplaces.

The analysis aims to understand public awareness, trust in AI, usage patterns, and people's opinions about the impact of AI on job opportunities and productivity. Python was used for data cleaning and exploratory data analysis, while Power BI was used to create an interactive dashboard to present the findings and key insights.

## 🗂️ Data Source
The dataset was obtained from the United Nations Development Programme (UNDP) AI Survey (2024–2025). It contains 21,214 survey responses collected from people across different countries.

The dataset includes key attributes such as Country, Age Group, Gender, Education, Employment, AI Knowledge, AI Usage Frequency, Public Trust, AI Confidence, AI Applications, Productivity Impact, and Job Impact.

Additional features related to survey duration, age, and AI usage in social media, work, and education were also included for further analysis.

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

> **Tip:** Insert a screenshot of one key visualization here to catch the reader's eye.

## 💡 Key Insights
List your top 3–5 findings in bullet points.
- **Insight 1:** Sales peaked in Q4, primarily driven by holiday promotions.
- **Insight 2:** Customers aged 25-34 have the highest lifetime value.

## 🚀 Recommendations
Translate your insights into actionable business advice.
- "Increase marketing budget for the 25-34 demographic."
- "Re-evaluate the pricing strategy for low-performing regions."

## ⚙️ How to Use
Explain how someone else can run your project.
- List dependencies (e.g., `pip install -r requirements.txt`).
- Provide instructions for running the notebook or script.

