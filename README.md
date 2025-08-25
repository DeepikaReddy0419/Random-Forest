This project uses a Random Forest Classifier to predict customer churn in a telecommunications dataset. The Jupyter Notebook provides a comprehensive and practical guide to solving a classification problem, from data preprocessing to hyperparameter tuning and model evaluation.

Data Loading and Preprocessing: The notebook starts by loading the Telco-Customer-Churn.csv dataset. Key steps include handling missing values, encoding categorical variables using One-Hot Encoding and Label Encoding, and splitting the data into training and testing sets.

Model Building and Training: A RandomForestClassifier is instantiated and trained on the preprocessed training data. The model's parameters are initially set to default values to establish a baseline performance.

Hyperparameter Tuning: To optimize the model's performance, Randomized Search with Cross-Validation is used. This method efficiently searches a wide range of hyperparameter combinations (such as n_estimators, max_depth, min_samples_split, and min_samples_leaf) to find the most effective configuration.

Model Evaluation: The performance of both the baseline and the tuned Random Forest models is evaluated on the test set. The notebook utilizes a confusion matrix to visualize predictions and a classification report to provide detailed metrics like accuracy, precision, and recall, highlighting the impact of hyperparameter tuning on the final results.
