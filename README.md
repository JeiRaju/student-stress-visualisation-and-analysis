# Student Stress Visualisation 📊

This project explores patterns in student mental stress and coping mechanisms using a publicly available survey dataset from Kaggle. By visualising the relationships between academic pressure, sleep habits, support systems, and stress levels, the project aims to uncover meaningful insights into student wellbeing. The analysis focuses on identifying key stress contributors and evaluating the effectiveness of different coping strategies, using visualisation techniques to present findings in a clear, engaging way.

---

## 🔍 Objectives

- Identify academic, lifestyle, and emotional factors contributing to student stress
- Visualise the use and effectiveness of various coping mechanisms
- Explore correlations between stress levels, sleep, GPA, support, and routines
- Present insights in a visually compelling way to inform student support efforts

---

## 📂 Repository Structure

```text
student-stress-visualisation-and-analysis/
├── data/
│   └── Student_Mental_Stress_and_Coping_Mechanisms.csv
├── scripts/
│   ├── scripts.Rproj                # RStudio project
│   └── visual analysis.Rmd          # Data cleaning, feature engineering and all plots
├── README.md
└── .gitignore
```

Exported plots are left out of the repository on purpose. Knit `scripts/visual analysis.Rmd` in RStudio to create them.

---

## 📊 Tools & Packages

- **R** for data cleaning and plotting
- **tidyverse** (including **ggplot2**, **dplyr** and **readr**), **scales**, **janitor** for analysis
- RMarkdown for report generation

---

## 📚 Data Source

**Dataset**: [Student Mental Stress and Coping Mechanisms](https://www.kaggle.com/datasets/salahuddinahmedshuvo/student-mental-stress-and-coping-mechanisms)  
**Contributor**: Salah Uddin Ahmed Shuvo  
**Format**: CSV (1058 responses)  
**Fields**: Demographic, academic, lifestyle, support, coping strategies

---
