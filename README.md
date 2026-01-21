# Admissions-with-Diabetes-Project

## Table of Content

- [Project Overview](#project-overview)
- [Data Source](#data-sources)
- [Tools](#tools)
- [Data Cleaning and Preparation](#data-cleaning-and-preparation)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Data Analysis](#data-analysis)
- [Results and Findings](#results-and-findings)
- [Reccomendations](#reccomendations)
- [Limitations](#limitations)


### Project Overview
This project looks to analyse data of hospital admissions of patients with diabetes within a three week time frame, their comorbidities, duration of illness, adherence to medication, interventions, availability of health insurance scheme and overall outcomes to identify patterns and trends to enhance future patients' care and optimise delivery systems.

### Data Sources
Medical admissions from a University Teaching Hospital in Nigeria within a three weeks timeframe containing  detailed information about patients admitted with diabetes.

### Tools
- Excel - Data cleaning
- MySql - Data analysis
- Power Bi - Creating Data visualisations

### Data Cleaning and Preparation
In the initial data preparation stage, the following steps where carried out:
- Backup of original data file
- Data loading and inspection
- Handling of missing values
- Stadardization of data
- Grouping of values with ranges in new columns
- removing of redundant fields

### Exploratory Data Analysis
 Data set was explored with key questions answered. Questions answered include:

 1. What is the total number of patients admitted with Diabetes?
 2. What type of Diabetes is more common?
 3. Which sex and age group is more affected?
 4. Which complications are present and which is the most common amongst patients?
 5. Which group of patients adhere to medications?
 6. How long are patients usually admitted for?
 7. What type of Oral Antidiabetics is commonly used in managing patients
 8. What type of insulin is commonly used in managing patients?
    

### Data Analysis
Some interesting codes worked with include

```Excel
= if(A2<46,"young",if(A2>64,">very_old","elderly"))
```

```sql
UPDATE Table1
SET HospStayLength = 1
WHERE HospStayLength = 337;
```

```sql
ALTER TABLE Table1
DROP COLUMN interventionInsulinTypesOther;
```

```sql
Select sex, medicationAdherence, count(sex)
from patients_export_excel_sheet
group by  sex, medicationAdherence;
```

```sql
SELECT interventionInsulinTypes, COUNT(interventionInsulinTypes)
FROM Table1
GROUP BY interventionInsulinTypes;
```

```sql
SELECT * 
WHERE interventionInsulinTypes
LIKE 'OTHERS';
```

```PowerBi
Duration of DM = if('jUTH DM RESEARCH ANALYSSIS TABLE'[durationOfDiabetes]<6, "<6yrs", if('jUTH DM RESEARCH ANALYSSIS TABLE'[durationOfDiabetes] >14, ">14years","5_to_14"))
```


### Results and Findings
The analysis results are summarised as follows:



### Reccomendations

- Compliance should be encouraged even among patients without complications
- More health programs should be targeted towards the prevention of Type 2 Diabetes
- Health insurance ownership is low and more patients should be targeted to own health insurance packages



### Limitations
Age was grouped into ypung and old to ease analysis with 'young' being all patients with ages 50 and below and 'old' being all patients above 50years.
Duration of diabetes was also grouped into three less than 5years, 5 - 15years and 15 years and above.


### References
 
