# 🚢 Titanic Survival Analysis — Exploratory Data Analysis (EDA)

### 🎯 Project Goal

To explore the Titanic dataset and uncover key factors that influenced passenger survival using Python, data visualization, and basic machine learning.

This notebook walks through the **complete EDA workflow** — from **data cleaning and feature engineering** to **insightful visual storytelling** and a **simple logistic regression model**.

---

## 📘 Project Overview

| Step                                   | Description                                                                                      |
| -------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **1. Load & Inspect Data**             | Read the Titanic dataset and understand its structure                                            |
| **2. Data Cleaning**                   | Handle missing values (Age, Cabin, Embarked) and drop irrelevant columns                         |
| **3. Feature Engineering**             | Create interpretable features like `FamilySize`, `IsAlone`, `Title`, `Fare_per_person`, `AgeBin` |
| **4. Univariate & Bivariate Analysis** | Explore survival rates by gender, class, family size, and titles                                 |
| **5. Correlation & Pairplots**         | Understand relationships between numerical features                                              |
| **6. Predictive Modeling**             | Train a simple logistic regression model to estimate survival probabilities                      |
| **7. Business Insights**               | Summarize human and social patterns affecting survival                                           |

---

## 🧹 Data Cleaning Summary

| Column       | Issue            | Action                                           | Reason                                          |
| ------------ | ---------------- | ------------------------------------------------ | ----------------------------------------------- |
| **Age**      | Missing 19.9%    | Filled with median grouped by `Pclass` and `Sex` | Preserves demographic balance                   |
| **Embarked** | Missing 2 values | Filled with mode ('S')                           | Represents majority embarkation port            |
| **Cabin**    | 77% missing      | Dropped & replaced with `Has_Cabin` flag         | Too sparse for use, binary feature retains info |
| **Ticket**   | High cardinality | Dropped                                          | Minimal predictive power                        |
| **Others**   | Clean            | —                                                | —                                               |

---

## 🧩 Engineered Features

| Feature             | Description                                          | Why It Matters                                   |
| ------------------- | ---------------------------------------------------- | ------------------------------------------------ |
| **FamilySize**      | `SibSp + Parch + 1`                                  | Measures family influence on survival            |
| **IsAlone**         | Binary indicator (`FamilySize == 1`)                 | Tests social support hypothesis                  |
| **Title**           | Extracted from `Name` (Mr, Mrs, Miss, Master, Other) | Encodes age, gender, and social class            |
| **Fare_per_person** | `Fare / FamilySize`                                  | Normalizes cost to reflect wealth per individual |
| **AgeBin**          | Categorizes passengers (Child, Adult, Senior)        | Highlights age-based survival trends             |

---

## 📊 Key Visual Insights

| Visualization               | Insight                                             |
| --------------------------- | --------------------------------------------------- |
| Survival rate by **gender** | Females had ~74% survival vs. ~19% for males        |
| Survival rate by **class**  | 1st class had the highest survival (62%)            |
| **Age distribution**        | Children (<12) had higher chances of survival       |
| **Family impact**           | Passengers traveling alone had lower survival rates |
| **Fare vs. Class**          | Wealth correlated positively with survival          |

---

## 🧮 Model Summary

| Metric             | Value                         |
| ------------------ | ----------------------------- |
| **Algorithm**      | Logistic Regression           |
| **Accuracy**       | ~0.79                         |
| **AUC Score**      | ~0.83                         |
| **Key Predictors** | Sex, Pclass, Fare, FamilySize |

**Interpretation:**  
Survival was strongly influenced by gender and social class. Economic and family factors also played a key role.

---

## 💬 Insights & Recommendations

1. **Women and children first** — confirmed by data.
2. **Socioeconomic advantage** — higher-class cabins had better survival rates.
3. **Family effect** — passengers with small families had higher survival odds.
4. **Design takeaway:** balanced rescue access across classes saves lives.

---

## ⚙️ Tech Stack

- **Language:** Python
- **Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn
- **Tools:** Jupyter Notebook, GitHub

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<yourusername>/titanic_eda.git
   ```
