Bank Marketing - Personal Assessment


# 1. Business understanding and ML objective

The bank has limited marketing resources. Therefore, it aims to prioritize customer calls by identifying those who are more likely to subscribe to a term deposit during a marketing campaign.
Applying machine learning is a suitable approach for identifying patterns and relationships between customer data, campaign-related information, and the outcome. Based on these patterns, the model will predict whether a customer is likely to subscribe to a term deposit and estimate the probability of subscription.



# 2. Prediction unit, inputs and outputs

Based on the describiton, each prediction is not for a unique customer but for a record or as was mentioned (Marketing Observation)


## Inputs

**job** -> The customer's job category might influence their willingness to invest. For instance, unemployed customers or students might be less likely to invest in a term deposit than retired or self-employed customers.

**balance** -> The average yearly account balance may indicate the customer's financial capacity and whether they have sufficient funds to invest in a term deposit.

**loan and housing** -> Having to pay off debts may reduce a customer's willingness or ability to invest in a term deposit.

**month** -> The end of the year might contribute to a higher likelihood of investment, as customers may receive annual incentives. Seasonality might also influence the success of the campaign.

**previous** -> The number of contacts made before the current campaign might provide useful information about the customer's responsiveness. It may also be related to the poutcome feature.

**poutcome** -> Whether the previous campaign was successful might influence the likelihood of accepting the current offer. If the previous campaign was unsuccessful, the customer might be less likely to invest this time.


## Outputs

**y** → Whether the specific Marketing Observation resulted in a subscription to a term deposit (yes or no).

The model should also estimate the probability of a positive outcome for each observation, allowing the bank to rank observations and prioritize scheduled calls.



# 3. Data Quality and Leakage

Based on the initial inspection of the dataset, several fields contain (NaN) values. Additionally, some categorical fields contain the value 'unknown', which should be distinguished from actual missing values.
There is also a risk of data leakage if features that are unavailable immediately before the scheduled call, but become available after the call, are used during training. Therefore, the availability of each feature at prediction time must be carefully examined.



# 4. Data Partitioning

Since the dataset does not have ordering, I would consider a random split, allocating 80% of the observations to the training/validation set and 20% to the test set. The 80% is then used for train\validation set using 5-fold cross-validation(4 for train, 1 for validation)
Furthermore, since the dataset is imbalanced, with only approximately 12% of the observations belonging to the positive class "yes", I would suggest using stratified splitting to preserve approximately the same class proportions in both sets.



# 5. Baseline and Evaluating Metrics


## Suggested Baseline

Logistic regression would be my first choice since the problem is a binary classification that also needs probabilities. Additionally, its coefficients later might help better understanding of relationships between features


## Evaluating Metrics

- Accuracy can be calculated ,however, because of class imbalance it can be misleading.

**Precision** --> for understanding what proportion of the people were called, are likely to subscribe.
**Recall** --> for understanding what proportion of the people likely to subscribe, were chosen by the model to be contacted



# 6. Planning and scheduling

Due to time constraints, I am mostly working on EDA, a simple data cleaning and probably only implementing the Logistic Regression model.
In the end I would try to evaluate the model and document the dependencies.
My estimated time allocation would be 3 hours for EDA and data cleaning, and 2 hours for implementing and evaluation.
Documentation might take up to an hour.