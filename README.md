# HR-Analytics-Dashboard-Power-BI


## 1. Project Overview

This HR Analytics Dashboard was built using Power BI to deliver actionable insights into employee salaries, workforce composition, average employee statistics, and regional workforce performance. The project uses Power Query, DAX measures, and interactive visualizations to generate business insights and deliver data-driven recommendations to enhance strategic decision-making and business performance. The dashboard incorporates interactive slicers enabling users to filter data, explore key metrics, and gain detailed insights from multiple perspectives. Through interactive dashboards and visual analytics, the solution helps HR teams track key metrics, uncover trends, and make informed strategic decisions.


## 2. Project Objectives

- Analyze employee distribution across departments and regions.
- Monitor workforce trends and overall employee headcount.
- Evaluate salary distribution to understand compensation patterns.
- Track key HR metrics, including average salary and average employee age.
- Compare workforce and salary performance across different regions.
- Support data-driven HR decisions through interactive visualizations.
- Provide actionable insights to improve workforce planning and resource allocation.


## 3. Tools & Technologies

- Power BI Desktop – Dashboard development and data visualization.
- DAX – Measures and KPI calculations.


## 4. Dataset Overview
This Human Resources (HR) dataset provides workforce-related information that can be used to analyze employee demographics, employment status, attendance, tenure, and workforce trends. The dataset contains key employee attributes, including departmental structure, employment details, personal demographics, and leave management metrics.


## 5. Key Performance Indicators (KPIs)

The dashboard tracks the following key metrics:
- Total Employees 
- Total Salary
- Average Salary 
- Average Age  
- Total Regions
- Total Departments


## 6. DAX Measures

DAX was used to create key business calculations and performance indicators.

**Total Salary**
```dax
Total Salary Cost=SUM('Human Resources'[Salary])
```

**Total Employees**
```dax
Total Employees=COUNTROWS('Human Resources')
```

**Total Active Employees**
```dax
Total Active Employees = CALCULATE([Total Employees],'Human Resources'[Job Type] = "Full Time")
```

**Total Sick Days**
```dax
Total Sick Days=SUM('Human Resources'[Sick Days])
```

**Total Balance Days**
```dax
Total Balance Days=SUM('Human Resources'[Balance Days])
```

**Average Salary**
```dax
Average Salary=AVERAGE('Human Resources'[Salary])
```

**Average Sick Days**
```dax
Average Sick Days=AVERAGE('Human Resources'[Sick Days])
```

**Average Balance Days**
```dax
Average Balance Days=AVERAGE('Human Resources'[Balance Days])
```

**Total LY Salary**
```dax
Total LY Salary=CALCULATE([Total Salary Cost], SAMEPERIODLASTYEAR('Date Table'[Date]))
```


## 7. **Dashboard Pages**

1. Human Resource Dashboard

<img width="1316" height="744" alt="image" src="https://github.com/user-attachments/assets/7ac0e8dd-bb1b-49c2-8d2e-95ebd1f7aeae" />

3. Average Metrics Report

<img width="974" height="557" alt="image" src="https://github.com/user-attachments/assets/5090e9cc-0870-4d11-ab60-9c46707385ee" />

5. Regional Report

<img width="994" height="554" alt="image" src="https://github.com/user-attachments/assets/28b1a66a-dab3-4ef0-841e-14b8cf68d23e" />


