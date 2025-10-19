# Inflation Research Abstracts Classification

## 📘 Overview
This project classifies research paper abstracts related to inflation into different thematic categories using Natural Language Processing (NLP) and Machine Learning. It helps automatically organize research documents based on their textual content.

## 📊 Dataset
- Source: Inflation-related research abstracts (collected dataset)
- Format: Text data (.json)
- Preprocessing: Cleaning, tokenization, stopword removal, lemmatization

## ⚙️ Models Used
- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  

Each model was tuned and evaluated using metrics such as Accuracy, Precision, Recall, and F1-score.

## 🧠 NLP Techniques
- Text preprocessing using regex and NLTK  
- TF-IDF vectorization (with bigrams) for feature extraction  
- SMOTE for class imbalance handling  

## 🚀 How to Run
1. Open `ClassifyAbstracts.ipynb` in Jupyter Notebook  
2. Install dependencies:
   ```bash
   pip install pandas scikit-learn nltk imbalanced-learn
