# Restaurant Review Sentiment Analysis using NLP and Logistic Regression

## 📖 Project Description

This project is a **Natural Language Processing (NLP)** based sentiment analysis system that predicts whether a restaurant review is **positive** or **negative**. The textual reviews are preprocessed using NLP techniques, transformed into numerical features using the **Bag of Words (CountVectorizer)** method, and classified using the **Logistic Regression** algorithm.

---

## 🎯 Project Objective

The objective of this project is to automatically classify customer reviews into positive and negative sentiments. This helps businesses understand customer feedback efficiently and improve customer satisfaction.

---

## 📂 Dataset Information

* **Dataset Name:** Restaurant Reviews Dataset
* **Dataset File:** Reviews.tsv
* **Total Records:** 1000
* **Features:**

  * **Review:** Customer review text
  * **Liked:** Target column (1 = Positive, 0 = Negative)

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* NLTK
* Scikit-learn
* CountVectorizer
* Logistic Regression
* Matplotlib

---

## 🔄 Data Preprocessing

The following preprocessing steps were performed:

* Imported the dataset using Pandas.
* Removed punctuation and special characters.
* Converted all reviews into lowercase.
* Tokenized each review.
* Removed English stopwords.
* Applied Porter Stemming to convert words into their root form.
* Created a cleaned corpus.
* Converted text into numerical vectors using CountVectorizer (Bag of Words).

---

## 🤖 Machine Learning Model

**Algorithm Used:**

* Logistic Regression

**Workflow:**

1. Import Dataset
2. Data Preprocessing
3. Text Cleaning
4. Stopword Removal
5. Stemming
6. Bag of Words using CountVectorizer
7. Train-Test Split
8. Logistic Regression Model Training
9. Prediction
10. Model Evaluation

---

## 📊 Model Evaluation

The model performance was evaluated using:

* Accuracy Score
* Confusion Matrix

---

## 📁 Project Structure

Restaurant-Review-Sentiment-Analysis/

* Reviews.tsv
* Restaurant_Review_Sentiment.ipynb
* README.md
* requirements.txt

---

## 🚀 Results

The Logistic Regression model successfully classified restaurant reviews into positive and negative sentiments after preprocessing the text using NLP techniques and converting it into numerical features with CountVectorizer.

---

## 🔮 Future Improvements

* Implement TF-IDF Vectorization
* Compare multiple machine learning algorithms such as Naive Bayes, Random Forest, and SVM.
* Perform Hyperparameter Tuning.
* Deploy the model using Streamlit or Flask.
* Develop a web interface for real-time sentiment prediction.

---

## 💡 Skills Demonstrated

* Natural Language Processing (NLP)
* Text Preprocessing
* CountVectorizer (Bag of Words)
* Logistic Regression
* Machine Learning
* Model Evaluation
* Python Programming
* Data Analysis
