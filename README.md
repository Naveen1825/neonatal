#  Febrile Seizure Risk Prediction Using Neonatal Vital Signs  
### A Machine Learning Pipeline for Early Neonatal Seizure Risk Assessment

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![ML](https://img.shields.io/badge/ML-Classification-green.svg)
![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)
![License](https://img.shields.io/badge/License-MIT-purple.svg)

---

## 📌 Project Overview
This repository contains a complete **machine learning pipeline** designed to predict **febrile seizure risk in neonates** using clinical vital-sign data.  
The project covers data processing, feature engineering, model training, evaluation, visualization, and model deployment.

This solution is optimized to run on **CPU-only edge devices**, making it suitable for neonatal bedside monitors and low-power environments.

---

## 🧠 Features of the Pipeline

### 🔹 Feature Engineering
The system enriches the raw data by generating medical risk predictors such as:
- Fever level indicators  
- Preterm & low-birth-weight markers  
- Jaundice severity  
- Reflex abnormalities  
- Cardiorespiratory abnormality flags  
- Immunization status  
- Age-risk classification for febrile seizures  

### 🔹 Synthetic Target Creation
A rule-based expert scoring system produces:
febrile_seizure_risk = 1 (High Risk)
febrile_seizure_risk = 0 (Low Risk)

---

## 🛠️ Technologies Used
- Python  
- Pandas, NumPy  
- Scikit-Learn  
- Matplotlib, Seaborn   

---


# Results & Visualizations
```
{
  "baby_id": "B012",
  "timestamp": "2025-11-26T09:12:00+05:30",
  "risk_prob": 0.86,
  "pred_label": "At Risk",
  "vitals": {"temperature_c":39.1,"heart_rate_bpm":168,"respiratory_rate_bpm":54,"spo2":92},
  "recommended_action": "Notify caregiver + call clinician"
}
```

## Generated Graphs (Saved in outputs/)
🔵 Confusion Matrices
<img width="1349" height="489" alt="image" src="https://github.com/user-attachments/assets/b3ecd1a9-f584-49e5-ac1f-733aa93f9b3d" />


🟢 Model Comparison Chart
<img width="1189" height="590" alt="image" src="https://github.com/user-attachments/assets/2614ca89-d138-4343-a5d9-bc7b5cb1e53e" />


🔴 ROC Curves
<img width="989" height="790" alt="image" src="https://github.com/user-attachments/assets/47d84853-75f6-4326-93b5-5b130bda5bff" />


🟡 Precision–Recall Curves
<img width="989" height="790" alt="image" src="https://github.com/user-attachments/assets/84406c97-3e66-4557-aa9d-3176454e01d9" />


🟣 Feature Importance

<img width="990" height="790" alt="image" src="https://github.com/user-attachments/assets/59c2b44c-346d-46a1-a7a4-96862c5deab8" />


⚪ Class Distribution
<img width="1266" height="490" alt="image" src="https://github.com/user-attachments/assets/40b18247-7bf1-4def-b0bf-e085baf2ec11" />


🟤 Cross-Validation Score
<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/0616ab61-e237-4546-8b12-de0f671211cb" />

# Conclusion

This machine learning system successfully predicts febrile seizure risk in neonates using a clinically inspired feature set.
The Random Forest model demonstrates high accuracy and sensitivity while being lightweight enough for real-time edge deployment.
