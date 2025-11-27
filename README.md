# sms-spam-classifier
This project detects whether a message is Spam or Not Spam using machine learning. The system preprocesses text, extracts features with TF-IDF, and classifies messages using models like Naive Bayes and XGBoost.
# 📩 SMS Spam Classifier  
A machine learning project that classifies text messages as **Spam** or **Not Spam (Ham)** using Natural Language Processing (NLP) techniques.

## 🚀 Project Overview  
This project detects whether a message is spam or not using multiple machine learning models.  
It includes complete preprocessing, feature extraction using **TF-IDF**, and model evaluation with accuracy and precision scores.

## 📂 Dataset  
The dataset contains two columns:  
- **v1** – Label (spam or ham)  
- **v2** – The SMS message text  

Sample rows:

| Label | Message |
|-------|---------|
| ham | Ok lar... Joking wif u oni... |
| spam | Free entry in 2 a wkly competition... |
| ham | U dun say so early hor... |

## 🛠️ Tech Stack  
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- NLTK (optional)  
- TF-IDF Vectorizer  
- Machine Learning Models (Naive Bayes, SVC, Logistic Regression, etc.)

## 🧹 Data Preprocessing  
- Lowercasing  
- Removing punctuation  
- Removing stopwords  
- Tokenization  
- Stemming (optional)  
- Converting text to numerical features using TF-IDF

## 🤖 Machine Learning Models Used  
- Naive Bayes  
- Support Vector Classifier (SVC)  
- Logistic Regression  
- K-Nearest Neighbors  
- Decision Tree Classifier  
- XGBoost (optional)  

## 📊 Model Performance  
Accuracy and precision metrics were compared across models. Example:

| Model | Accuracy | Precision |
|--------|----------|-----------|
| SVC | **0.97** | **0.93** |
| Naive Bayes | 0.96 | 0.99 |
| Logistic Regression | 0.94 | 0.86 |
| Decision Tree | 0.93 | 0.81 |
| KNN | 0.89 | 1.00 |

SVC and Naive Bayes provided the best results.

## 🧠 Key Learnings  
- Importance of preprocessing in NLP  
- TF-IDF improves performance significantly  
- Naive Bayes is extremely effective for spam detection  
- Evaluating models based on both accuracy *and* precision is crucial  

## 🎯 Conclusion  
The project successfully classifies SMS messages as spam or ham with high accuracy and precision.  
This lays a strong foundation for NLP-based text classification systems.

## 📎 Future Enhancements  
- Deployment using Streamlit  
- Experiment with BERT / LSTM models  
- Improve UI for message testing  
- Add real-time SMS detection  

## 📁 Project Files  
- `spam.csv` – Dataset  
- `notebook.ipynb` – Full code  
- `README.md` – Project documentation  
