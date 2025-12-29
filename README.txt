Child Malnutrition Detection Using Machine Learning

This project implements a WHO-standardized machine learning framework for early detection of child malnutrition using basic anthropometric data.

📌 Project Overview

The system analyzes age, sex, height, and weight of children (0–59 months) to automatically compute WHO Z-scores and classify nutritional status as:

Normal

Moderately Malnourished

Severely Malnourished

An AI-based recommendation layer provides nutrition guidance for timely intervention.

📊 Features

WHO-compliant Z-score calculation (WAZ, HAZ, WHZ, BMI-z)

Automated malnutrition classification

Ensemble ML model (Random Forest, XGBoost, CatBoost)

Supports early screening in low-resource settings

Interpretable and clinically aligned results

🧠 Algorithms Used

Random Forest

XGBoost

CatBoost

Soft Voting Ensemble

📁 Input Parameters

Age (months)

Sex

Height (cm)

Weight (kg)

🏥 Use Case

Designed to assist healthcare workers, NGOs, and parents in early detection of child malnutrition without manual WHO chart interpretation.
