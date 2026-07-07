# 📧 Spam Email Detection using NLP

This project uses **Natural Language Processing (NLP)** and **Machine Learning** to classify email or SMS messages as **Spam** or **Not Spam (Ham)**.

## 📌 Project Overview

The objective of this project is to preprocess text messages, convert them into numerical features using the **Bag of Words** model, and train machine learning models to accurately identify spam messages.

## 📂 Dataset

- Dataset: Spam Email / SMS Dataset
- Target Variable:
  - `1` → Spam
  - `0` → Not Spam (Ham)

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- NLTK
- Scikit-learn

## 📚 NLP Preprocessing

The following preprocessing steps were performed:

- Converted text to lowercase
- Removed punctuation and special characters
- Tokenized the text
- Removed stopwords
- Applied Porter Stemming
- Created a cleaned corpus

## 🔤 Feature Extraction

Text data was transformed into numerical features using:

- **CountVectorizer (Bag of Words)**
- Maximum Features: **1600**

## 🤖 Machine Learning Models

### Gaussian Naive Bayes

- Trained using the Bag of Words features.
- Used to classify messages as spam or ham.

### Random Forest Classifier

Hyperparameter tuning was performed using **GridSearchCV**.

Parameters tuned:

- **Number of Estimators:** 25, 50, 75, 100, 125, 150, 175, 200
- **Criterion:** Gini, Entropy
- **Maximum Depth:** 3, 5, 10

## 🧪 Prediction Example

Example input:

```text
Congratulations! You have won a free prize. Click here to claim.
```

The input text is preprocessed using the same NLP pipeline before predicting whether it is **Spam** or **Not Spam**.

## 📁 Repository Structure

```
spam-email-detection/
│
├── Spam_Email_Detection.ipynb
├── spam.csv
├── README.md
└── requirements.txt
```

## 🚀 How to Run

1. Clone this repository.

```bash
git clone https://github.com/your-username/spam-email-detection.git
```

2. Install the required libraries.

```bash
pip install -r requirements.txt
```

3. Download the required NLTK resources.

```python
import nltk

nltk.download("stopwords")
nltk.download("punkt")
nltk.download("wordnet")
```

4. Open the notebook in Google Colab or Jupyter Notebook.

5. Run all cells.

## 📊 Workflow

- Load the dataset
- Preprocess text data
- Remove stopwords
- Apply stemming
- Convert text into Bag of Words features
- Train a Gaussian Naive Bayes classifier
- Tune a Random Forest classifier using GridSearchCV
- Predict whether new messages are spam or not

## 📚 Learning Outcomes

Through this project, I learned how to:

- Preprocess text using NLTK
- Perform text feature extraction with Bag of Words
- Train machine learning models for text classification
- Tune hyperparameters using GridSearchCV
- Predict spam and non-spam messages

## 🔮 Future Improvements

- Use TF-IDF Vectorization
- Apply Lemmatization
- Experiment with Logistic Regression, SVM, and XGBoost
- Explore word embeddings such as Word2Vec or GloVe
- Build a web application for real-time spam detection

## 👤 Author
##     Selvamalar

**Selvamalar U**

GitHub: https://github.com/Selvamalar-Udayakumar
