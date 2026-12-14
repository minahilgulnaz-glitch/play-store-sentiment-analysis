# 📱 Google Play Store Reviews – Sentiment Analysis (R)

Sentiment analysis of **~30,000 Google Play Store user reviews** using R. This project explores what users say about apps, measures how well different sentiment methods work, and finds the main reasons behind negative reviews.

> Data Science group project – BSCS, Fazaia Bilquis College of Education for Women, PAF Nur Khan, Rawalpindi

---

## 👩‍💻 Team Members

| Name | Roll No. |
|------|----------|
| Minahil Gulnaz | 78 |
| Tayyaba Amjad | 03 |
| Nimra Tariq | 80 |
| Aleezay Imran | 72 |

---

## 📂 Dataset

- **File:** `googleplaystore_user_reviews.csv` (Google Play Store Apps dataset, Kaggle)
- **Raw size:** 64,295 rows × 5 columns
- **Columns:** `App`, `Translated_Review`, `Sentiment`, `Sentiment_Polarity`, `Sentiment_Subjectivity`
- **After cleaning:** 29,692 reviews across 865 apps

| Sentiment | Reviews |
|-----------|---------|
| Positive  | 19,015 |
| Negative  | 6,321  |
| Neutral   | 4,356  |

---

## 🛠️ Tools & Libraries

**Language:** R (Jupyter Notebook)

`tidyverse` · `tidytext` · `syuzhet` · `tm` · `wordcloud` · `e1071` · `caret` · `text2vec` · `glmnet`

---

## 🔄 Project Workflow

1. **Data Cleaning:** removed missing reviews and duplicates
2. **Text Preprocessing:** tokenization, stop-word removal, number removal
3. **Exploratory Analysis:**
   - Top 20 most frequent words
   - Word clouds (overall, positive vs negative)
   - Emotion analysis with the NRC lexicon (joy, trust, anger, fear, etc.)
   - Apps with the most and least positive reviews
   - Polarity vs subjectivity plots
4. **Sentiment Classification:**
   - Bing lexicon (rule-based)
   - Naive Bayes (Document-Term Matrix)
   - Naive Bayes with negation words kept (`not`, `never`, `no`…)
   - Logistic Regression with TF-IDF unigrams + bigrams
5. **Negative Review Insights:** common bigrams, log-odds analysis, and complaint themes
6. **Interactive Dashboard:** exported as `sentiment_dashboard.html`

---

## 📊 Results

### Model Accuracy

| Method | Accuracy |
|--------|----------|
| Bing Lexicon | 58.52% |
| Naive Bayes | 76.95% |
| Naive Bayes (with negation) | 77.01% |
| **Logistic Regression + Bigrams (TF-IDF)** | **88.11%** ✅ |

### F1 Score of the Best Model (Logistic Regression)

| Class | Precision | Recall | F1 |
|-------|-----------|--------|----|
| Negative | 0.897 | 0.679 | 0.773 |
| Neutral  | 0.863 | 0.797 | 0.829 |
| Positive | 0.881 | 0.968 | 0.922 |

### Why Users Leave Negative Reviews

Share of reviews that mention each theme:

| Complaint Theme | Negative Reviews | Positive Reviews |
|-----------------|------------------|------------------|
| Money / payments | 13.1% | 8.8% |
| Crashes / bugs | 12.9% | 5.8% |
| Updates | 9.8% | 7.1% |
| Ads | 9.2% | 5.3% |
| Lag / loading | 7.5% | 3.2% |
| Login / account | 6.0% | 3.0% |
| Boring | 2.3% | 0.3% |

- The most common negative bigram is **"waste time"**.
- Strong negative words include *annoying, disappointed, hate, terrible, useless*.
- Many reviews that start with "love game" are still labelled negative. Users like the game but complain about a specific problem.

---

## 💡 Key Findings

- Simple lexicon methods (Bing) miss context and reach only ~59% accuracy.
- Machine learning performs much better, and **bigrams + TF-IDF with Logistic Regression** gave the best result (88%).
- **Payments, crashes and ads** are the biggest reasons for negative reviews, which is useful feedback for app developers.

---

## ▶️ How to Run

1. Download `googleplaystore_user_reviews.csv` from the Kaggle *Google Play Store Apps* dataset.
2. Place it in the same folder as the notebook.
3. Open the `.ipynb` file in Jupyter or Google Colab with an **R kernel**.
4. Run all cells. The required packages are installed in the first cells.
