## 👩‍💻 Author

Khushi Pandit

# 🚢 Titanic Dataset --- EDA & Data Cleaning Project

## 📌 Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)**
and **Data Cleaning** on the Titanic dataset. The main goal is to
understand the dataset structure, identify missing values, detect
outliers, and prepare the dataset for Machine Learning models.

This notebook includes: 
- Data understanding
- Handling missing values
- Feature analysis
- Data visualization
- Outlier detection
- Data preprocessing

## 📂 Dataset Information

The dataset contains information about Titanic passengers such as:

| Feature     | Description                         |
|-------------|-------------------------------------|
| PassengerId | Unique ID of passenger              |
| Survived    | Survival status (0 = No, 1 = Yes)   |
| Pclass      | Ticket class                        |
| Name        | Passenger name                      |
| Sex         | Gender                              |
| Age         | Age in years                        |
| SibSp       | No. of siblings/spouses aboard      |
| Parch       | No. of parents/children aboard      |
| Ticket      | Ticket number                       |
| Fare        | Passenger fare                      |
| Cabin       | Cabin number                        |
| Embarked    | Port of Embarkation                 |


## 🎯 Project Objectives

-   Perform statistical summary of dataset
-   Analyze survival distribution
-   Identify null values
-   Handle missing data
-   Detect outliers
-   Understand relationships between features
-   Prepare clean dataset for model building


## 🛠️ Technologies Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn

## 📊 Exploratory Data Analysis (EDA)

### ✔ Data Understanding

-   Display dataset shape
-   View first & last rows
-   Check data types

### ✔ Missing Value Analysis

Identify missing values using:

``` python
df.isnull().sum()
```

### ✔ Survival Distribution

-   Countplot visualization of Survived column

### ✔ Gender-wise Survival Analysis

-   Survival comparison between Male & Female

### ✔ Passenger Class Analysis

-   Survival rate across different ticket classes

### ✔ Age Distribution

-   Histogram plot of Age column

### ✔ Correlation Heatmap

-   Relationship between numerical features


## 🧹 Data Cleaning Steps

### 🔸 Handling Missing Values

-   Age column filled using median
-   Embarked column filled using mode
-   Cabin column dropped due to excessive missing values

### 🔸 Outlier Detection

-   Boxplot used for Fare & Age columns

### 🔸 Feature Transformation

-   Convert categorical values into numerical format

## ▶️ How to Run the Project

1.  Install required libraries:

``` bash
pip install pandas numpy matplotlib seaborn
```

2.  Open Jupyter Notebook:

``` bash
jupyter notebook
```

3.  Run the notebook:

```{=html}
<!-- -->
```
    EDA_DataCleaning_Titanic.ipynb


## 📈 Output

-   Cleaned dataset ready for Machine Learning
-   Visual insights on survival trends
-   Feature relationships identified


## 🚀 Future Improvements

-   Feature Engineering
-   Model Building
-   Hyperparameter Tuning
-   Deployment using Streamlit or Flask




