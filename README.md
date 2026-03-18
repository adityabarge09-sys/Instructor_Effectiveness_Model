# 📊 Instructor Effectiveness Modeling (EdTech)

## 👤 Author

**Aditya Barge**

## 🧠 Project Overview

This project focuses on analyzing instructor performance in an EdTech platform using data science and machine learning techniques.

The goal is to define and predict **Instructor Effectiveness** based on learner outcomes, engagement, and feedback metrics.

---

## 📁 Dataset Description

Each row in the dataset represents a **course batch** taught by an instructor.

### Key Features:

* **Learner Outcomes:**

  * Completion Rate
  * Dropout Rate
  * Score Improvement
  * Quiz Score

* **Engagement Metrics:**

  * Watch Time
  * Assignment Submission Rate
  * Forum Activity

* **Feedback Metrics:**

  * Feedback Score
  * Feedback Response Rate

---

## ⚙️ Approach

### 1. Exploratory Data Analysis (EDA)

* Checked missing values
* Analyzed distributions
* Created correlation heatmap

### 2. Instructor Effectiveness Score

A custom weighted score was defined:

```
0.3 * completion_rate +
0.2 * avg_score_improvement +
0.2 * avg_quiz_score +
0.15 * avg_feedback_score +
0.15 * assignment_submission_rate
```

### 3. Data Aggregation

* Converted batch-level data to instructor-level using mean aggregation

### 4. Tier Classification

* Effectiveness score converted into:

  * Low
  * Medium
  * High

### 5. Machine Learning Models

* Random Forest Classifier
* Logistic Regression

---

## 📈 Model Evaluation

* Used classification report (Precision, Recall, F1-score)
* Compared multiple models

---

## 🔍 Key Insights

* Completion rate and quiz score are strong indicators of instructor effectiveness
* Feedback score reflects perceived teaching quality
* Engagement metrics support learning but vary by course type

---

## ⚠️ Limitations

* Does not account for course difficulty
* Student background not considered
* Feedback may be subjective

---

## 🚀 Future Improvements

* Include instructor experience data
* Add course difficulty level
* Use advanced models (XGBoost, etc.)

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn

---

## 📌 Conclusion

This project demonstrates how data-driven insights can help evaluate and improve instructor performance in EdTech platforms.

---

## 📎 Submission Details

* Jupyter Notebook included
* Resume submitted separately

---

⭐ If you found this project useful, feel free to explore and connect!
