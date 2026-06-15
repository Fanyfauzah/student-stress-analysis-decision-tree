# Analysis of Main Factors Causing Student Stress Using Machine Learning (Decision Tree)

This repository contains a data science project aimed at analyzing the primary drivers of student stress. The project utilizes a **Decision Tree** machine learning model to uncover whether academic pressure or extracurricular activities contribute more significantly to student burnout.

---

## 👥 Authors (Group Members)
1. **Anggun Ramadhani** (202310370311077)
2. **Fany Fauzah** (202310370311066)

---

## 🔗 Project Resources & Links
1. **Dataset Source**: [Kaggle - Student Stress Factors](https://www.kaggle.com/datasets/wardabilal/student-stress-analysis/data)


---

## 📊 Dataset Overview
**Name**: Student Stress Factors (A Comprehensive Analysis)
**Source**: Kaggle
**Type**: Quantitative Self-Reported Survey Data
**Target Object**: Students / College Students

---

## 📉 Key Insights & Analytics

### 1. Root Cause Ranking (Feature Importance)
Based on the Decision Tree analysis, the top factors causing student stress are ranked as follows[cite: 3]:
1. **Extracurricular Activities** (Score: 26.5)
2. **Academic Performance** (Score: 25.1)
3. **Study Load** (Score: 18.0)
4. **Headache Intensities** (Score: 14.5)
5. **Sleep Quality**

### 2. The Extracurricular Paradox (Level 5 Drop)
An interesting anomaly was found: stress levels steadily increase from Extracurricular Intensity Level 1 to Level 4 due to exhaustion/burnout. However, at **Level 5 (Very Frequent)**, the stress level counter-intuitively decreases. 
1. **Statistical Cause**
   Students who are highly active at Level 5 perceive and report a lower study load. Algorithmically, this lower perceived study load drives down their overall stress prediction.

### 3. Predictive Scenarios
The Decision Tree model identified two distinct student profiles based on their grades and activities[cite: 3]:
1. **Scenario 1 The Burnout Trap (Extracurricular Level 4 + Poor Grades)**
   80% of students in this category suffer from **High Stress** This indicates that high commitment without proper grade management severely triggers mental pressure.
2. **Scenario 2 The Resilient Achiever (Extracurricular Level 5 + Good Grades)**
   55.6% of students in this category maintain **Low/Safe Stress** levels[cite: 3]. The Decision Tree proves that **Academic Performance is the ultimate anchor**; extracurriculars do not cause severe stress as long as grades remain stable[cite: 3].

---

## 🔬 Theoretical Validation
The empirical stabilization of stress at high activity levels (Median Stress remains at Level 3 in Boxplot analysis) proves a **"Buffering Effect"**. 

---

## 🛠️ Project Workflow
1. **Input Data**: Loading raw survey metrics from Kaggle
2. **Data Cleaning**: Handling missing values, filtering anomalies, and outlier detection
3. **Modeling**: Training a Decision Tree Classifier to predict stress levels
4. **Analysis**: Extracting feature importance and running comparative visualizations
