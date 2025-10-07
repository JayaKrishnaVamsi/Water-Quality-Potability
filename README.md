# Water-Quality-Potability
Machine Learning Project as a part of MBA Curriculum
# 💧 Water Quality Prediction Project  

This repository contains the **Machine Learning Analysis (MLA)** project by **Group 8** to predict water potability (**"safe" or "unsafe"**) based on various physicochemical parameters.  
This is a **supervised binary classification** task.  

---

## 🎯 Project Goal  
The main goal of this project is to **develop and evaluate a machine learning model** that accurately determines the safety of water for human consumption (**potability**) using physicochemical measurements.  

---

## 🌍 Importance of Safe Water  
- **Essential for Health**: Clean water prevents dehydration and supports vital bodily functions.  
- **Prevents Waterborne Diseases**: Reduces risks of illnesses like cholera, typhoid, and diarrhea.  
- **Improves Quality of Life**: Safe water enhances hygiene, sanitation, and overall well-being.  
- **Supports Economic Growth**: Access to clean water boosts productivity and reduces healthcare costs.  

---

## 📊 Dataset Overview  

| Detail                  | Value |
|--------------------------|-------|
| Total Entries (Rows)     | 3276  |
| Total Features (Columns) | 10    |
| Predictor Variables      | 9     |
| Response Variable        | 1 (Potability) |

**Key Predictor Variables**  
- pH  
- Hardness  
- Solids (Total Dissolved Solids)  
- Chloramines  
- Sulfate  
- Conductivity  
- Organic_carbon  
- Trihalomethanes  
- Turbidity  

**Target Class Mapping**  
- `0`: Unsafe  
- `1`: Safe  

---

## ⚙️ Methodology  

### 1. Data Preprocessing  
- **Handling Missing Values (NaNs):**  
  - `pH` (491 missing)  
  - `Sulfate` (781 missing)  
  - `Trihalomethanes` (162 missing)  
  → Imputed using **Mean Strategy**.  
- **Outlier Removal:**  
  - Outliers in features like `Solids` were detected and treated.  
- **Variable Distribution:**  
  - Distribution of variables was checked and adjusted.  

### 2. Data Resampling & Scaling  
- **Splitting:** 80/20 train-test split (stratified sampling).  
- **Balancing:** SMOTE applied to training set.  
  - Before SMOTE → Class 1: 1022, Class 0: 1598  
  - After SMOTE → Class 1: 1598, Class 0: 1598  
- **Scaling:** Standardization using `StandardScaler`.  

### 3. Model Comparison (Baseline)  

| Algorithm | ROC AUC Mean (%) | Accuracy Mean (%) | Stability (ROC AUC STD %) |
|-----------|------------------|-------------------|----------------------------|
| **Random Forest** | **79.03** | **71.28** | 5.78 |
| XGBoost   | 74.23 | 67.59 | 6.34 |
| SVC       | 73.24 | 66.93 | 3.02 |
| KNN       | 69.24 | 64.33 | 3.63 |
| Decision Tree | 62.58 | 62.58 | 4.04 |
| AdaBoost  | 57.78 | 55.89 | 3.98 |

**Conclusion:**  
- **Random Forest** was the **best-performing model**, with the highest ROC AUC and accuracy.  
- **XGBoost** showed the highest variability (6.34% STD).  

---

## 🏆 Final Model: Random Forest  

The **Random Forest model** was chosen for final analysis and further optimization.  

### Performance Metrics (After Hyperparameter Tuning)  

| Model                  | Accuracy | Precision | Recall  | F1 Score |
|-------------------------|----------|-----------|---------|----------|
| Random Forest Classifier | **0.6418** | **0.5415**  | **0.5352** | **0.5383** |

- **Accuracy (0.6418):** Highest among all models.  
- **Precision (0.5415):** Best at reducing false positives.  
- **F1-Score (0.5383):** Most reliable overall.  

---

## 🔍 Model Insights & Recommendations  

### Feature Importance (Random Forest)  
- **pH** (most influential)  
- **Sulfate**  
- **Solids**  

### Key Takeaways (Partial Dependency Plots)  
- **pH:** Strong non-linear effect; neutral pH increases potability likelihood.  
- **Sulfate:** U-shaped effect, mid-range values reduce potability.  
- **Solids:** Mild positive effect.  

### Recommendations  
- Water treatment facilities should **prioritize controlling pH, sulfate, and solids**.  
- The model can assist **public health agencies** in early detection of unsafe water.  
- Integration with **IoT-based water sensors** is recommended for **real-time monitoring**.  

---
