B1. Problem Formulation
(a)The target variable is items_sold. The candidate input features that could be chosen are store_id, store_size, location_type,month, seasonality, is_festival, is_weekend,promotion_type,competition_density. This is supervised learning Regression problem because the goal is to predict a continuous numeric value(items_sold).

(b)Item sold is the more reliable target variable for this problem because the total revenue as the target is influenced by price changes, not just demand. Sometimes the pricing strategies may lead to increase in volumes but decrease in revenue. Where as items_sold measures customer response to promotions. And the target variable should align with what we want to achieve interms of our business objective.

(c) Running one single global model across all 50 stores is not ideal because all the stores don't respond in a similar way to promotions. Since they vary interms on customers choices, locations,seasions etc it would be nice choice to have hierarchical models that takes into account store-level or location-level effects or segmented models that takes into account location type.

B2. Data and EDA Strategy 

(a)
1.Transactions table 
contains transaction_date, store_id, items_sold
2.Store attributes table
join on store_id
3.Promotion details table
join on (store_id, transaction_date,promotion_id)
4.Calendar table
join on transaction_date
(adding is_weekend, is_festival, etc.)
I would choose a store–month grain(one-row=one store X one month) for better promotion optimization.
Target:
items_sold → sum

Other aggregations:
footfall → sum or average
promotion_type → most frequent
competition_density → static 
is_weekend → proportion of weekend days in that month
is_festival → binary (any festival in month = 1)

(b)
1.Promotion Type vs Items Sold-Bar chart
Helps to understand which promotion type helps in increase in item sales. It helps to understands interaction terms.
2.Location Type vs Sales Distribution-Boxplot
Distribution of sales across different stores. It justifies segmented models or interaction features
3.Time Series Trend of Sales
It helps us to understand growth or decline of the sales over time. It helps us to add promotions/seasonal features based on the observation from this.
4.Heatmaps to understand the correlation between various features. We can look for multicollinearity through this. It will help in deciding model selection and feature selection

(c)This could cause as problem as our model would become biased against the no promotion case and underestimate the effect of promotions and would perform to promotion scenarios.
One way to handle this would be to add new binary row called has_promotions to include the effects on promotions as well

B3. Model Evaluation and Deployment 
(a)
Train set: First 2–2.5 years
Test set: Most recent 6–12 months
Random split causes data leakage for time series where it mixes and future and past data. Hence we split the data to train using past data so that it can do predictions for future data.
We could use following evaluation metrics
1.RMSE (Root Mean Squared Error)-It Penalizes large errors heavily. It helps us to prevent high or low stocking mistakes.
2.MAE (Mean Absolute Error)-It measures average absolute deviation. It directly relates to inventory planning accuracy.

(b)The model recommendation will be different for both the months because there will be difference in seasonality, customers demands etc. We can use the model like random forest to understand the feature importance or principle component analysis to understand the important features.
I would communicate to the business that in December, customers are already in a high-spending, festivity mood hence loyalty rewards encourage repeat purchases.
In March, demand is lower, so direct price discounts are more effective in driving volume.

(c)Methods to save the model would be using tools like pickle or joblib. This would save the model, its processing steps and feature  transformations. Every month start latest input would be collected like store attributes, festivals etc.

we can generate recommendations for-
For each store:
Create input rows for all promotion options
Predict items_sold for each option

Data can be fed using automation pipelines-
monthly batch job which would load saved model, Preprocess new data, generate predictions and give output recommendations.

Monitoring of model performance could be done-
Actual vs predicted sales 
calculate RMSE / MAE over time and if error increases that it must be trained again.
