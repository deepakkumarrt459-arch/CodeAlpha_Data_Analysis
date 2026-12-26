# Titanic Passenger Survival – Exploratory Data Analysis

## Project Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic passenger dataset as part of the CodeAlpha Data Analytics Internship.

The objective is to explore passenger information, identify patterns in survival rates, examine relationships between variables, and perform statistical hypothesis testing.

## Dataset
- **Source:** [Titanic Dataset – Seaborn](https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv)
- **Original records:** 891 passengers
- **Original columns:** 15

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab

## Work Performed
1. Loaded and inspected the dataset.
2. Identified and handled missing values.
3. Investigated duplicate rows without automatically deleting them.
4. Detected outliers using the IQR method.
5. Analysed survival by gender, passenger class, age group, and embarkation port.
6. Compared fares between survivors and non-survivors.
7. Examined correlations between numerical variables.
8. Performed Chi-square hypothesis tests.

## Key Findings
- Overall survival rate was **38.38%**.
- Female survival rate was **74.20%**, compared with **18.89%** for males.
- First-class passengers had the highest survival rate (**62.96%**).
- Children had a survival rate of **53.98%**.
- Passengers who embarked at Cherbourg had the highest observed survival rate (**55.36%**).
- Survivors paid a higher average fare (**48.40**) than non-survivors (**22.12**).

## Statistical Testing
Chi-square tests indicated statistically significant associations between survival and:
- Gender
- Passenger class
- Age group

The results show associations, not proof of causation.

## Files
- `CodeAlpha_Day3_Titanic_EDA.ipynb` – Complete analysis notebook.
- `Titanic_EDA_Dataset.csv` – Cleaned dataset used for analysis.

## Conclusion
The analysis revealed differences in survival rates across gender, passenger class, age group, and embarkation port. Gender and passenger class showed particularly strong associations with survival. Statistical hypothesis testing supported the observed associations for gender, passenger class, and age group.

This project demonstrates practical data cleaning, exploratory analysis, visualization, and statistical testing using Python.
