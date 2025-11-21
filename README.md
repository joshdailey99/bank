Bank Marketing Subscription Prediction

**Project Overview**

This project applies exploratory data analysis and machine learning techniques to the Bank Marketing dataset to help a financial institution improve the effectiveness of its term deposit marketing campaigns. Using customer demographic features, call history, and past campaign outcomes, the goal is to predict which customers are most likely to subscribe to a term deposit.

The project covers data cleaning, exploratory data analysis (EDA), baseline modeling, multiple machine learning models, hyperparameter tuning, and final business recommendations.

The full analysis is available in the Jupyter Notebook:
[prompt_III.ipynb](https://github.com/joshdailey99/bank/blob/main/prompt_III.ipynb)

**Dataset Description**

The dataset includes customer characteristics and marketing interaction history. Subscription to the term deposit is the minority class, representing approximately 11% of customers. This class imbalance makes the prediction task challenging.

Key feature groups:

* Demographics (age, job type, marital status, education)

* Call details (duration, number of contacts in current campaign)

* Previous campaign outcomes

* Loan, housing, and default statuses

**Key Findings**

1. Baseline Performance

A naïve model predicting “no” for every customer achieves about 88% accuracy because of severe class imbalance.

→ Accuracy is therefore not a meaningful metric for evaluating this problem.

2. Model Performance (Default Settings)

Four models were evaluated:

* Logistic Regression

* K-Nearest Neighbors (KNN)

* Decision Tree

* Support Vector Machine (SVM)

Findings:

* All models achieved high accuracy similar to the baseline.

* Logistic Regression achieved the highest recall, identifying the most actual subscribers.

* KNN and SVM had relatively higher precision, meaning fewer false positives.

* The Decision Tree model overfit on default settings.

3. Model Performance (After Hyperparameter Tuning)

Hyperparameter tuning was performed using GridSearchCV with minority-class F1-score as the scoring metric.

Results:

* Performance improved only slightly, which is expected due to:

  * High class imbalance

  * Weak feature signal

  * Limited separability in the data

* Tuned Decision Tree achieved the highest recall (best at finding subscribers).

* Tuned SVM achieved the highest F1-score, but training time was extremely long (>500 seconds).

* Tuned Logistic Regression remained stable and interpretable.

4. Important Predictive Factors

From coefficients, correlations, and EDA:

* A positive outcome in a previous campaign is a strong indicator of future subscription.

* Customers contacted multiple times in the same campaign are less likely to subscribe, suggesting call fatigue.

* Age distributions differ between subscribers and non-subscribers.

* Campaign duration and recency have measurable effects on subscription likelihood.

**Interpretation for the Business**

Customer Targeting Strategy

* Prioritize customers with successful previous interactions.

* Avoid high-frequency calling within the same campaign—diminishing returns cause subscription probability to fall.

* Use the machine learning model to score and rank customers by predicted likelihood.

Model Selection should be based on Goals:

* Business Goal	-> Recommended Model
* Maximize number of subscribers found 	-> 	Tuned Decision Tree
* Minimize wasted calls -> KNN or SVM
* Balanced, fast, explainable model	-> Tuned Logistic Regression (best overall choice for deployment)

**Recommendations & Next Steps**

1. Improve Model Performance

* Optimize the classification threshold for recall or precision.

* Build additional engineered features:

  * Age buckets

  * Contact recency groups

  * Interaction features (e.g., job × education)

2. Operational Use

* Use the model to generate a rank-ordered lead list for outbound calling.

* Begin outreach with the customers having the highest predicted probabilities.

* Monitor subscription outcomes and retrain models quarterly.

3. Strategic Considerations

* Continue gathering additional customer attributes (digital behavior, historical product usage).

* Perform A/B testing between model-guided and non-guided campaigns.

* Expand modeling to other bank products (loans, credit lines, etc.) for cross-selling.
