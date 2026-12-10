# Titanic Dataset – Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic passenger dataset using Python.
The main objective is to understand the dataset, identify missing values, explore passenger characteristics, analyze survival patterns, and discover meaningful insights through statistical analysis and data visualization.

## Objectives

- Understand the structure and characteristics of the dataset.
- Perform data cleaning and preprocessing.
- Identify missing values and duplicate records.
- Analyze passenger survival patterns.
- Explore relationships between passenger attributes and survival.
- Generate statistical summaries and visualizations.
- Create an automated EDA report using YData Profiling.

## Dataset Information

The Titanic dataset contains information about passengers who travelled on the RMS Titanic.
| Description | Details |
|---|---|
| Total Records | 891 |
| Total Columns | 12 |
| Duplicate Rows | 0 |
| Missing Cells | 866 |
| Dataset Type | Structured Data |

### Important Columns

- PassengerId – Unique passenger identifier
- Survived – Survival status (0 = No, 1 = Yes)
- Pclass – Passenger class
- Name – Passenger name
- Sex – Passenger gender
- Age – Passenger age
- SibSp – Number of siblings or spouses aboard
- Parch – Number of parents or children aboard
- Ticket – Ticket number
- Fare – Passenger fare
- Cabin – Cabin number
- Embarked – Port of embarkation

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- YData Profiling

## Project Workflow

1. Dataset loading
2. Data inspection
3. Data cleaning and preprocessing
4. Missing-value analysis
5. Statistical analysis
6. Data visualization
7. Correlation analysis
8. Automated profiling report generation
9. Insight extraction

## Key Findings

- The dataset contains 891 passenger records.
- 342 passengers survived, representing 38.4% of the dataset.
- 549 passengers did not survive, representing 61.6%.
- Male passengers account for 64.8% of the records.
- Female passengers account for 35.2% of the records.
- Third-class passengers form the largest passenger-class group.
- Cabin has the highest number of missing values.
- No duplicate rows were identified.
- Sex shows the strongest reported correlation with survival among the variables in the correlation table.

## Automated EDA Report

An interactive HTML report was generated using the YData Profiling library.
The report includes:
- Dataset overview
- Variable-level statistics
- Missing-value analysis
- Variable distributions
- Correlation analysis
- Dataset samples

## Project Structure

```text
Titanic-EDA-Project/
│
├── dataset/
│   └── train.csv
│
├── notebooks/
│   └── EDA_Titanic.ipynb
│
├── reports/
│   └── titanic_eda_report.html
│
├── outputs/
│   └── charts/
│
├── README.md
└── requirements.txt
```

## How to Run This Project

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Navigate to the Project Folder
```bash
cd Titanic-EDA-Project
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook
```bash
jupyter notebook
```

### 5. Open and Run
Open `notebooks/EDA_Titanic.ipynb` and execute the notebook cells in order.

## Learning Outcomes

Through this project, I gained practical experience in:
- Data exploration using Pandas and NumPy
- Identifying and handling missing values
- Statistical analysis
- Data visualization using Matplotlib and Seaborn
- Understanding correlations
- Generating automated EDA reports
- Extracting meaningful insights from structured datasets

## Conclusion

This project helped me understand the importance of Exploratory Data Analysis in the data analytics workflow. By exploring the Titanic dataset, I learned how to inspect data, identify quality issues, visualize patterns, and communicate findings.

## Author
Samudrala.Lakshmi Mounika
B.Tech Artificial Intelligence and Data Science Student

## Project Category

Exploratory Data Analysis | Python | Data Analytics | Data Visualization
