# 📊 Applied Data Analytics & Machine Learning Portfolio

A comprehensive collection of Data Analytics, Machine Learning, and Natural Language Processing (NLP) projects developed in Python using Google Colab. 

This repository showcases the end-to-end data science lifecycle: from exploratory data analysis (EDA) and statistical inference to training advanced predictive models and building AI-driven recommendation engines.

## 🛠️ Technology Stack & Libraries
* **Language:** Python
* **Data Manipulation & Analysis:** `pandas`, `numpy`
* **Machine Learning & AI:** `scikit-learn` (Pipelines, GridSearchCV), `xgboost`
* **Natural Language Processing (NLP):** `nltk` (Lemmatization, Stopwords), TF-IDF, CountVectorizer
* **Statistical Inference:** `scipy.stats`, `statsmodels`
* **Data Visualization:** `matplotlib`, `seaborn`

## 📂 Project Breakdown

### 1. `Assignment_Classification_Advanced`
**Topic: NLP & Sentiment Analysis (Amazon Reviews)**
* **Goal:** Classify Amazon fine food reviews as positive or negative.
* **Methods:** Text cleaning, NLTK Lemmatization, TF-IDF vectorization.
* **Models:** Logistic Regression, Multinomial Naive Bayes, LinearSVC, **XGBoost**. Applied `GridSearchCV` for hyperparameter tuning, achieving over 95% accuracy with SVM.

### 2. `Assignment_Recommendation_System`
**Topic: AI Recommendation Engine (Book Recommender)**
* **Goal:** Build an AI-driven collaborative filtering recommendation system.
* **Methods:** Utilized `pandas` pivot tables to create a user-item matrix and computed `cosine_similarity` to recommend books based on user rating history and item similarities.

### 3. `Assignment_Regression_Advanced`
**Topic: Predictive Modeling (Heart Failure Clinical Records)**
* **Goal:** Predict medical outcomes using continuous clinical features.
* **Methods:** Built `scikit-learn` pipelines integrating `StandardScaler` and `PolynomialFeatures` with Linear Regression. Conducted deep residual analysis to evaluate model performance and identify heteroscedasticity.

### 4. `Assignment_Clustering_Advanced`
**Topic: Semantic Text Clustering (Wikipedia Biographies)**
* **Goal:** Discover similarities between Wikipedia biographies.
* **Methods:** Converted raw text into a Bag of Words matrix and applied `TfidfTransformer`. Reduced high-dimensional data using `TruncatedSVD` (Dimensionality Reduction) and calculated cosine distances to identify mathematically similar text structures.

### 5. `DataExploration_Advanced`
**Topic: Exploratory Data Analysis (Mental Health Survey)**
* **Goal:** Extract business insights from survey data.
* **Methods:** Extensive data wrangling using `pandas`. Created comprehensive visualizations (histograms, pie charts, stacked bar charts) to identify trends across demographics and company sizes.

### 6. `Assignment_StatInference`
**Topic: Statistical Inference & A/B Testing**
* **Goal:** Validate hypotheses regarding real estate prices and healthcare data.
* **Methods:** Proved the Central Limit Theorem via sampling simulations. Performed normality tests (Shapiro-Wilk), variance tests (Levene), and non-parametric tests (Mann-Whitney U) to confirm statistical significance between groups.

## 🚀 How to Explore
All projects are available as Jupyter Notebooks (`.py`). You can view the code directly here on GitHub or import the files into Google Colab to run the data pipelines interactively.
