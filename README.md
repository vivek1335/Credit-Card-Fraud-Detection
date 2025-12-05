# Credit-Card-Fraud-Detection

Credit Card Fraud Detection identifies potentially fraudulent credit card transactions using machine learning. It can help financial institutions detect suspicious activity in real-time or during batch analysis.

**Features**

Data Loading: Works with any transaction dataset containing transaction details and fraud labels.

Data Preprocessing: Handles missing values, scales features, and encodes categorical variables.

Imbalanced Data Handling: Uses techniques like SMOTE or class weighting to handle class imbalance.

Machine Learning Models: Trains models like Logistic Regression, Random Forest, or XGBoost.

Evaluation: Measures performance using accuracy, precision, recall, F1-score, and ROC-AUC.

Prediction: Allows predicting fraud on new transactions.

**Requirements**

Install the following Python packages:

pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn

imbalanced-learn helps handle imbalanced datasets (common in fraud detection).
