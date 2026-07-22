## Kaggle - Company Bankruptcy Prediction

## Project Purpose:

Use various predictive models to see how accurate we can correctly predict which companies will face bankruptcy in the future.

## Dataset:

1. The data was collected from the Taiwan Economic Journal for the years 1999 to 2009.
2. Company bankruptcy was defined based on the business regulations of the Taiwan Stock Exchange.
3. no. of rows:  6819, no. of columns:  96
4. Bankrupt?: 0 - 6599, 1 - 220 i.e. Financially stable:  96.77 % of the dataset, Financially unstable:  3.23 % of the dataset.

## Goal:

1. The aim is to use given features to understand their impact/role on the selected models.
2. How they can help us recognize the companies that are close to bankruptcy.

## Results and Model Evaluation:

### Exploratory Data Analysis:

1. **Histograms**
- plotting histograms of all numerical columns to explore distributions, outliers and data quality for feature selection.
2. **Correlation Heatmap**
- using spearmen rank correlations between all pairs of numerical columns with skewed data to detect monotonic relationships.
3. **Boxplot**
- plotting important numerical columns(features) split by categorical column(Bankrupt?) to compare distributions.
4. **Histplot**
- plotting the feature distributions for companies close to bankruptcy.
5. **Correlation Bar graph**
- analyzing the six top positively and negatively correlated attributes.

### Predictive Models:

1. **Support Vector Machine(SVM) :**  (Precision: 97%, Accuracy: 97%, Recall: 100%, F1 Score: 98%)
2. **Support Vector Machine(SVM) - GridSearchCV:** (Precision: 97%, Accuracy: 96%, Recall: 100%, F1 Score: 98%) - with hyperparameter tuning.
3. **Logistic Regression** (Precision: 97%, Accuracy: 97%, Recall: 99%, F1 Score: 98%)
4. **Gaussian Naïve Bayes(NB) :** (Precision: 99%, Accuracy: 60%, Recall: 59%, F1 Score: 74%)
5. **Random Forest Classifier :** (Precision: 97%, Accuracy: 97%, Recall: 100%, F1 Score: 98%)
6. **Random Forest Classifier - RandomizedSearchCV :** (Accuracy: 97%) - with hyperparameter tuning.
7. **Gradient Boosting Classifier :** (Precision: 96%, Accuracy: 96%, Recall: 100%, F1 Score: 98%)
8. **Extra Trees Classifier :** (Precision: 97%, Accuracy: 97%, Recall: 100%, F1 Score: 98%)

### Support Vector Machine(SVM), Random Forest Classifier, Extra Trees Classifier :

1. **Precision:** Precision is \~97%, which means that we don't have a large amount of False Positives.
2. **Accuracy:** Accuracy is \~97% which means that the model correctly predicts 4.9/5 of the companies.
3. **Recall:** Recall is 100% which means that the model accurately predicts all True Positives.
4. **F1 Score:** The F1 score is \~98%, which is great since it takes into account both False Positives and False Negatives.

### Next Steps: Monitor performance and retrain predictive models with more data as more data becomes available.

### In Repository:

1. Data Dictionary
2. Jupyter Notebooks
-Company Bankruptcy Prediction -  EDA, (SVM - GridSearchCV), LogisticRegression, GaussianNB.ipynb
-Company Bankruptcy Prediction - (RandomForestClassifier - RandomizedSearchCV), GradientBoostingClassifier, ExtraTreesClassifier.ipynb

