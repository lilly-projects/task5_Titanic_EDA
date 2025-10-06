# 🧮 TASK 5 - Exploratory Data Analysis (EDA) on Titanic Dataset

## 🎯 Objective
The objective of this task is to perform **Exploratory Data Analysis (EDA)** using Python to extract meaningful insights, patterns, and relationships within a dataset.  
EDA helps understand data distributions, identify trends, and uncover relationships between key variables.

For this project, the **Titanic dataset** (from Seaborn’s built-in datasets) has been used.

---

## 🧰 Tools and Libraries
- **Python 3**
- **Pandas** — Data manipulation and exploration  
- **Matplotlib** — Data visualization  
- **Seaborn** — Advanced statistical plotting  
- **Jupyter Notebook / Google Colab**

---

## 🗂️ Dataset Description
The **Titanic dataset** contains information about passengers on the Titanic, such as their age, gender, class, fare, and survival status.

| Column | Description |
|--------|--------------|
| `survived` | Survival status (0 = No, 1 = Yes) |
| `pclass` | Passenger class (1st, 2nd, 3rd) |
| `sex` | Gender of passenger |
| `age` | Age of passenger |
| `sibsp` | Number of siblings/spouses aboard |
| `parch` | Number of parents/children aboard |
| `fare` | Ticket fare |
| `embarked` | Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton) |

---

## ⚙️ Steps Performed

### 1️⃣ Data Loading and Inspection
- Loaded the Titanic dataset using `sns.load_dataset("titanic")`.  
- Used `.info()`, `.describe()`, and `.value_counts()` to inspect data structure and missing values.

### 2️⃣ Data Cleaning
- Identified and handled missing values (e.g., `age`, `embarked`).  
- Dropped unnecessary columns (optional).

### 3️⃣ Univariate Analysis
- Visualized single variables using:
  - **Histogram** for age distribution  
  - **Count plots** for gender and passenger class  

### 4️⃣ Bivariate Analysis
- Explored relationships between two variables:
  - **Survival Rate by Gender**  
  - **Survival Rate by Passenger Class**  
  - **Age vs Fare (Scatterplot)**

### 5️⃣ Multivariate Analysis
- Created **Pairplot** and **Correlation Heatmap** to explore relationships among multiple variables.

### 6️⃣ Observations & Summary
- Documented insights for each visualization and summarized key findings at the end.

---

## 📊 Key Visuals Used
| Visualization | Purpose |
|----------------|----------|
| `sns.histplot()` | To visualize age distribution |
| `sns.countplot()` | To compare categorical counts (e.g., gender, class) |
| `sns.barplot()` | To show survival rate by gender and class |
| `sns.scatterplot()` | To visualize relationship between age and fare |
| `sns.pairplot()` | To explore multiple relationships simultaneously |
| `sns.heatmap()` | To display correlations among numeric variables |

---

## 🧠 Key Insights and Observations

1. Majority of passengers were in **3rd class**.  
2. Females** had a significantly higher survival rate than males.  
3. First-class** passengers had better survival chances than lower classes.  
4. Fare** was positively correlated with survival — wealthier passengers had higher survival rates.  
5. Younger passengers showed slightly higher chances of survival compared to older ones.  
6. Fare and passenger class were strongly correlated.

---

## 📋 Summary of Findings
- The EDA highlights the social and economic factors influencing survival during the Titanic disaster.  
- Gender and class played a major role in determining survival probability.  
- The data shows clear trends that align with the “women and children first” survival pattern.  
- Visual and statistical exploration provide strong evidence of class and gender-based survival differences.

---

## 📦 Deliverables
- `Task5_Titanic_EDA.ipynb` → Jupyter/Colab notebook with full EDA code  
- `README.md` → Project documentation (this file)

---

## 📚 Learning Outcomes
- Gained practical experience in performing **EDA using Python**.  
- Learned to use **Pandas** for data analysis and **Seaborn/Matplotlib** for visualization.  
- Understood how to interpret relationships, distributions, and correlations in real-world datasets.  
- Improved ability to communicate insights through visual and written reports.

---

## 
Name: Lilly Pushpam A
Role: Data Analyst Intern  
Project: Internship Task 5 — Exploratory Data Analysis  
Date: October 2025  
