# Titanic-Survival-Prediction-ML

📌 Project Overview

This project predicts passenger survival on the Titanic using Machine Learning as part of the Kaggle Titanic - Machine Learning from Disaster competition.

🛠️ Tech Stack & Tools

• Language: Python
• Libraries: Pandas, NumPy, Scikit-Learn
• Platform: Kaggle Notebooks

⚙️ Approach & Model

1. Data Exploration: Analyzed key passenger features including Pclass, Sex, SibSp, and Parch.
2. Feature Engineering: Converted categorical variables into numerical format using one-hot encoding (pd.get_dummies).
3. Model Training: Trained a Random Forest Classifier (n_estimators=100, max_depth=5) to predict survival outcomes.

📊 Results

• Public Leaderboard Score: 0.77511 (~77.5% accuracy)

🚀 Future Improvements

• Handle missing values in Age and Fare features.
• Engineer new features like FamilySize and Title.
• Compare performance with XGBoost and LightGBM.
