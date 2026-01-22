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
=IF(X2="NA","NA",IF(X2="Unrecordably High","Unrecordably High", IF(X2>11.1,"Hyperglycaemia", IF(X2<3.9,"Hypoglycaemia","Normal"))))
```

```sql
SELECT sex, medicationAdherence, count(sex)
 FROM `my dm project`.`my dm project clean data csv`
group by sex,medicationAdherence
order by 1;
```

```sql
Age_group, Diabetes_Type, Count(Age_group) FROM `my dm project`.`my dm project clean data csv`
group by Age_group, Diabetes_Type;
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
SELECT Duration_Of_Diagnosis, Hypertension, CKD, Previous_Stroke, Heart_Failure FROM `my dm project`.`my dm project clean data csv`
order by 1,2,3,4,5 ;
```

```PowerBi
Duration of DM = if('DM RESEARCH ANALYSSIS TABLE'[durationOfDiabetes]<5, "<5yrs", if('DM RESEARCH ANALYSSIS TABLE'[durationOfDiabetes] >14, ">14years","5_to_14"))
```


### Results and Findings
The analysis results are summarised as follows:

- A total number of 33 patients having diabetes were admitted within the time frame of which 21 were women (64%) and 12 men (36%).
- 11 patients were aged less than less than 50 years (33%) while 22(64%) were 50years and above.
- Type 2 diabetes was more common amongst the patient with only one patient presenting with Type 1 diabetes (about 3%).
- Although only one patient presented with Type 1 diabetes and she was a woman. 
- Amongst the selected complications (hypertension, previous stroke, chronic kidney disease and heart failure) hypertension was the commonest complication found amongst 24 patients (73%). All patients with any other complication had hypertension.
- Only 1 patient had CKD. A 55years old man. No insulin or Oral antidiabetic drug was used for his management.
- 2 patients had heart failure. One of which also has had a previous stroke. They were aged over 50years.
- Five patients have had a previous stroke.
- Average length of hospital stay is about 10days for all the patients seen.
- 13 out of the 33 patients (39%) do not use Oral antidiabetic drugs and use only insulin. They all had Type 2 DM. 7 of this group had only hypertension and one had CKD and hypertension. They also spent an average of 9 days on admission. All 3 mortalities were from this group of patients though.
-  The most common Oral antidiabetic drug used is Metformin and sulfonylureas. Used alone in 1 patient, used with Lantus in another. But it is used in combination with soluble insulin in about 5 patients.  
- The next common practice is the use of Metformin alone with soluble insulin (used in 5 patients) or premix insulin (1 patient).
-  Commonest insulin used is subcutaneous soluble insulin
- The use of soluble insulin is the commonest insulin intervention used in 28 out of the 33 patients (85%). Often as the only insulin intervention (26 out of the 28times/93%) or used initially and then substituted with premix insulin (2 out of the 28 times/7%)
- When a patient receives soluble insulin and later has to be on premix insulin, their average length of hospital stay rises to about 14 days and above. An at least 40% increase in  length of hospital stay.
- only 3 out of the total 33 patients (9%) have health insurance. 




### Reccomendations

- Compliance should be encouraged even among patients without complications
- More health programs should be targeted towards the prevention of Type 2 Diabetes
- Health insurance ownership is low and more patients should be targeted to own health insurance packages to improve affordability of Healthcare. 



### Limitations
Age was grouped into young and old to ease analysis with 'young' being all patients with ages 50 and below and 'old' being all patients above 50years.
Duration of diabetes was also grouped into three less than 5years, 5 - 15years and 15 years and above.


### References
- DR Adebayo, Dr Zumshok and Dr Agbaste DM research questionnaires. 
 - Alex the Analyst data analysis bootcamp
 - Irene Nafula github you tube tutourials
