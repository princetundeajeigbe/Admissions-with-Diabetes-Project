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
This project looks to analyse data of hospital admissions of patients with diabetes within a three week time frame, their comorbidities, duration of illness, adherence to medication, intervention and overall outcomes, to identify patterns and trends to enhance future patients care and otimise delivery systems.

### Data Sources
Medical admissions from UTH within a three weeks timeframe containing  detailed information about patients admitted with diabetes

### Tools
- Excel - Data cleaning
- MySql - Data analysis
- Power Bi - Creating Data visualisations

### Data Cleaning and Preparation
In the initial data preparation stage, the following steps where carried out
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
 3. Which gender and age group is most affected?
 4. What is the duration of illness?
 5. Which complications are present and which is the most common amongst patients?
 6. Which patients adhere to medications?
 7. Average length of hospital stay
 8. HBA1C value and outcomes
 10.Commonest type of insulin therapy used
 11. Any relation between any of the above with outcome of management.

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
- A total number of 28 patients having diabetes were admitted within the time frame of which 19 were women and 9 men.
- Type 2 Diabetes was more common amongst the patient with only one patient presenting with Type 1 diabetes.
- More women presented than men during thing time frame.And 14 out of the 28patient had age >65years, 9patients were between 45 and 65years with only 5patients being 45years and below.
- Amongst the selected complications ( hypertension, previous stroke, chronic kidney disease and heart failure) hypertension was the commonest complication found in all patient with any of the complication of interest and found in 21 of the patients.Chronice kidney disease is the least common complication found amongst none of the patients. 5 patients had a history of previous stroke while only 1 patient had heart failure.
-  Women adhere more to medications than men adherenece is noticed more among patients less than 45years of age.
-  Average length of hospital stay is about 10days
-  Commonest insulin used is subcutaneous soluble insulin
 10.Commonest type of insulin therapy used
 11. Any relation between any of the above with outcome of management.


### Reccomendations
### Limitations
### References
 
