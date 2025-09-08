🍽️ Restaurant Intelligence System using Machine Learning

A Restaurant Intelligence System built with Python and Machine Learning that aims to make the restaurant industry smarter and more data-driven.

This project solves three key problems:

⭐ Rating Prediction – Predict restaurant ratings using ML models.

🏙️ Restaurant Recommendation – Suggest restaurants to users based on preferences.

🍜 Cuisine Classification – Automatically classify restaurants into cuisines.

It demonstrates how data science and machine learning can be applied to the food & hospitality industry for real-world impact.


🎯 Project Objectives

Build a predictive model for restaurant ratings to estimate customer satisfaction.

Create a recommendation system to help users discover restaurants they’ll love.

Develop a classification system to organize restaurants based on cuisines.

Perform end-to-end ML pipeline: Data cleaning → Feature engineering → Model training → Evaluation.


📊 Dataset Information

The project uses a dataset (Dataset.csv) containing restaurant-related attributes such as:

Restaurant Name & Location

Cuisines Offered

Cost Information

Aggregate Ratings & Votes

Customer Reviews

The dataset undergoes cleaning, preprocessing, and feature engineering before being used for modeling.


📌 Tasks Breakdown
🔹 Task 1: Rating Prediction

Goal: Predict restaurant ratings based on various features.

Steps Involved:

Data Cleaning & Preprocessing

Handle missing values.

Encode categorical variables.

Normalize/scale numerical features.

Feature Engineering

Extract useful insights from cuisines, location, and price range.

Create meaningful input variables for ML models.

Model Building

Algorithms: Linear Regression, Decision Trees, Random Forest, Gradient Boosting.

Hyperparameter tuning using GridSearchCV/RandomizedSearchCV.

Evaluation

Metrics: RMSE, MAE, R² Score.

Outcome: A model that can predict customer ratings for any restaurant.


🔹 Task 2: Restaurant Recommendation

Goal: Recommend relevant restaurants to users based on their preferences.

Steps Involved:

Data Preprocessing

Extract features like cuisine, location, and price range.

Process textual data using TF-IDF / CountVectorizer.

Similarity Computation

Used Cosine Similarity to measure how similar two restaurants are.

Recommendation System

Content-Based Filtering: Suggests restaurants similar to the ones user likes.

User can input preferences and get top-N recommendations.

Outcome: Personalized recommendations that improve user dining experiences.


🔹 Task 3: Cuisine Classification

Goal: Classify restaurants into cuisine categories based on text data.

Steps Involved:

Text Preprocessing

Tokenization, stopword removal, lemmatization.

Vectorization using Bag of Words / TF-IDF.

Model Training

Algorithms: Logistic Regression, Naive Bayes, Random Forest, SVM.

Train-test split for validation.

Evaluation

Metrics: Accuracy, Precision, Recall, F1-score.

Outcome: Automated cuisine classification that helps in organizing and filtering restaurants.


🛠️ Tech Stack

Python 3.7+

Jupyter Notebook

Libraries:

Data Handling → pandas, numpy

Visualization → matplotlib, seaborn

ML Models → scikit-learn

NLP → nltk, scikit-learn (TF-IDF, CountVectorizer)


⚙️ Installation & Setup

Clone the repository:

    git clone https://github.com/Prajjwalsen/Restaurant-Intelligence-System-using-Machine-Learning.git
    cd Restaurant-Intelligence-System-using-Machine-Learning


Install dependencies:

    pip install -r requirements.txt


(If requirements.txt is missing, manually install: pandas, numpy, scikit-learn, matplotlib, seaborn, nltk.)

Launch Jupyter Notebook:

    jupyter notebook


Open and run:

Task 1: Cognifyz_Task1_RatingPrediction.ipynb

Task 2: Cognifyz_Task2_RestaurantRecommendation.ipynb

Task 3: Cognifyz_Task3_CuisineClassification.ipynb

All Tasks Combined: All_Tasks.ipynb

📂 Project Structure
Restaurant-Intelligence-System-using-Machine-Learning/
│
├── All_Tasks.ipynb                          # Combined notebook for all tasks
├── Cognifyz_Task1_RatingPrediction.ipynb    # Task 1 - Rating Prediction
├── Cognifyz_Task2_RestaurantRecommendation.ipynb # Task 2 - Recommendation System
├── Cognifyz_Task3_CuisineClassification.ipynb    # Task 3 - Cuisine Classification
├── Dataset.csv                              # Restaurant dataset
├── requirements.txt                         # Dependencies
└── README.md                                # Project documentation


🚀 Workflow Summary

Data Understanding → Explore dataset (EDA, visualization).

Preprocessing → Clean, normalize, encode, handle missing values.

Feature Engineering → Extract insights from textual & categorical features.

Modeling → Apply ML algorithms for regression, classification, and recommendation.

Evaluation → Use appropriate metrics to assess performance.

Deployment-ready notebooks → Organized tasks for reproducibility.


📊 Expected Outcomes

✅ Accurate rating prediction system.

✅ Effective restaurant recommendation engine.

✅ Reliable cuisine classification model.

✅ Practical demonstration of ML applications in the food industry.


🙌 Author

Prajjwal Sen

