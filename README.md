# NLP-Natural-Language-Processing-Automotive-Repair-Complaints
This project demonstrates an end-to-end Natural Language Processing (NLP) workflow to automatically classify vehicle repair complaints into meaningful categories using text preprocessing, rule-based tagging, TF-IDF vectorization, and Machine Learning classification models.
![NLP Auto Tagging Banner](https://dummyimage.com/1200x250/4b79a1/ffffff&text=NLP+Project+:+Auto+Tagging+of+Repair+Complaints)

---

# 🛠️ NLP Project – Automated Tagging of Automotive Repair Complaints

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python)
![NLP](https://img.shields.io/badge/NLP-Text%20Processing-green)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-yellow)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML%20Models-orange?logo=scikitlearn)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

This project demonstrates an **end-to-end NLP + Machine Learning workflow** to automatically classify automotive repair complaints into categories like **Steering Issue, Noise Issue, Engine Issue**, etc.

📌 *Dataset is included in this repository.*

---

# 🎯 Project Objective

To build a fully automated workflow that transforms **raw, unstructured complaint text** into **meaningful issue tags** using:

- Text Preprocessing  
- Tokenization & Stopword removal  
- Keyword-based Tagging  
- TF-IDF Vectorization  
- Machine Learning Classification  
- Model Evaluation & Predictions  

---

# 📂 Datasets

📁 **Customer & Technician Verbatim Dataset**  
- Includes *Complaint Verbatim* + *Correction Verbatim*  
- Combined, cleaned, and preprocessed for NLP  
- Attached in repo under `/data`

---

# 📦 Project Workflow Summary

<details>
<summary><strong>📌 Click to Expand Workflow Steps</strong></summary>

### **Step 1: Load Data**
Import raw vehicle complaint notes.

### **Step 2: Text Cleaning**
- Lowercasing  
- Remove punctuation  
- Strip whitespaces  
- Clean unwanted symbols  

### **Step 3: NLP Preprocessing**
- Tokenization  
- Stopword removal  
- Build `Processed_Text` column  

### **Step 4: Rule-Based Tagging**
Apply domain keyword logic to generate initial labels.  
Example:  
- “noise”, “sound” → Noise Issue  
- “steering”, “pulling” → Steering Issue  

### **Step 5: Handle Rare Labels**
Filter labels that appear **less than 2 times**.

### **Step 6: TF-IDF Vectorization**
Convert cleaned text into ML-readable numeric format.

### **Step 7: Train ML Models**
Evaluate multiple models:
- Logistic Regression  
- SVM  
- Naive Bayes  
- Random Forest  

Choose **best model based on accuracy and F1-score**.

### **Step 8: Model Evaluation**
- Accuracy Score  
- Classification Report  
- Confusion Matrix  

### **Step 9: Predict New Complaints**
Use custom function:

```python
predict_tag("vehicle making squeaking noise from left wheel")

```

### **Step 10: Model Results Summary**

After evaluating multiple ML models (Logistic Regression, SVM, Naive Bayes, Random Forest), the best model was selected based on **Accuracy, Precision, Recall, and F1-Score**.

#### ⭐ Best Performing Model: **Logistic Regression**

| Metric | Score |
|--------|--------|
| Accuracy | 0.85 |
| Precision | 0.82 |
| Recall | 0.85 |
| F1-Score | 0.84 |

---

### **Step 11: Confusion Matrix**

The confusion matrix provides insight into how well the model performs for each issue category.

![Confusion Matrix](images/confusion_matrix.png)

---

### **Step 12: Key NLP & ML Concepts Used**

- Text Cleaning & Normalization  
- Tokenization  
- Stopword Removal  
- Regex-based Cleaning  
- TF-IDF Vectorization  
- Label Encoding  
- Stratified Train-Test Split  
- Model Evaluation (Accuracy, F1-score)  

---

### **Step 13: Project Structure**

project/
│
├── data/
│ └── complaints_dataset.csv
│
├── notebooks/
│ └── NLP_ML.ipynb
│
├── models/
│ ├── best_model.pkl
│ ├── tfidf_vectorizer.pkl
│ └── label_encoder.pkl
│
├── images/
│ └── confusion_matrix.png
│
└── README.md



---

### **Step 14: Predicting New Complaints**
predict_tag("steering wheel pulling to the right while driving")

---

### **Step 15: Tools & Technologies**
Python

pandas

numpy

scikit-learn

NLTK

Matplotlib / Seaborn

Jupyter Notebook

---

### Step 16: Final Notes
This end-to-end NLP project demonstrates how raw unstructured complaint text can be transformed into clean, structured labels using preprocessing, TF-IDF, and ML classification.

---

### **Author**
Sneha Busi
Data Analyst | NLP & Machine Learning Enthusiast
📍 India


Feel free to fork, modify, and enhance the model with deep learning or advanced NLP techniques!
