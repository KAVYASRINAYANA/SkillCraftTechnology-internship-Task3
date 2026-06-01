# SkillCraftTechnology-internship-Task3
# SkillCraft Technology - Data Analytics Internship
## Task 3: HR Analytics Dashboard (Employee Attrition Analysis)

### Project Overview
This project addresses a critical human resources challenge: **"Why are employees leaving the organization?"** Using **Power BI Desktop**, I conducted an Exploratory Data Analysis (EDA) on an HR Analytics dataset containing 1,480 employee records. 

Instead of building a predictive machine learning model, this project focuses on descriptive and diagnostic analytics. I engineered custom data metrics using **DAX (Data Analysis Expressions)** and designed a fully interactive executive dashboard that allows stakeholders to filter data dynamically and pinpoint the primary drivers behind employee turnover.

---

### Key Business Metrics & DAX Calculations
To establish a foundation for the dashboard, I created custom calculated columns and explicit measures using DAX:

1. **Total Employee Headcount**
   $$\text{Total Employees} = \text{COUNT(HR\_Analytics[EmployeeNumber])}$$
2. **Attrition Count (Calculated Column):** Converts the text-based target column (`Attrition`) into a binary integer flag for calculations.
```dax
   Attrition Count = IF(HR_Analytics[Attrition] = "Yes", 1, 0)
   Attrition Rate = DIVIDE(SUM(HR_Analytics[Attrition Count]), SUM(HR_Analytics[Employee Count]))
