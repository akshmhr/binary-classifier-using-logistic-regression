# Logistic Regression - Binary Classification  

## 📌 Task Overview  
This project is part of **AI & ML Internship (Task 4: Classification with Logistic Regression)**.  
The objective is to build a binary classifier using **Logistic Regression** on the Breast Cancer Wisconsin dataset.  

---

## 🛠 Tools & Libraries  
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  

---

## 📂 Dataset  
We used the **Breast Cancer Wisconsin Dataset** (from `sklearn.datasets`).  

- **Features:** 30 numeric features about cell nuclei.  
- **Target:** `0` = Malignant, `1` = Benign.  

---

## 🚀 Steps Implemented  

1. **Load Dataset**  
   - Used `sklearn.datasets.load_breast_cancer()`  
   - Converted into a Pandas DataFrame.  

2. **Train/Test Split**  
   - Split data into training (80%) and testing (20%).  

3. **Feature Scaling**  
   - Standardized features using `StandardScaler`.  

4. **Model Training**  
   - Fitted a **Logistic Regression** model (`scikit-learn`).  

5. **Evaluation**  
   - **Confusion Matrix**  
   - **Precision, Recall, F1-score**  
   - **ROC-AUC Score & Curve**  

6. **Sigmoid Function Visualization**  
   - Plotted the sigmoid curve to understand probability mapping.  

---

## 📊 Results  

- **Confusion Matrix:** Showed correct classification of most samples.  
- **Classification Report:** High precision & recall achieved.  
- **ROC-AUC Score:** ~0.99 (excellent performance).  
- **Sigmoid Curve:** Output between 0 and 1, demonstrating probability mapping.  

---

## 📈 Visualizations  

- ROC Curve  
- Sigmoid Function Plot  

---

## 📖 Interview Notes  

1. **Logistic vs Linear Regression:** Logistic → classification; Linear → regression.  
2. **Sigmoid Function:** Converts values into probabilities (0–1).  
3. **Precision vs Recall:**  
   - Precision: Correct positives out of predicted positives.  
   - Recall: Correct positives out of actual positives.  
4. **ROC-AUC Curve:** Measures separability of classes.  
5. **Confusion Matrix:** TP, TN, FP, FN values.  
6. **Imbalanced Classes:** Can bias results → fix using resampling or weights.  
7. **Threshold Selection:** Adjust depending on problem (e.g., medical diagnosis).  
8. **Multi-class Logistic Regression:** Possible via one-vs-rest or softmax.  

🔥 This project demonstrates the **core workflow of logistic regression**, model evaluation, and the importance of thresholding & metrics in binary classification.  
