Predicting Vacation Budget using Linear Regression
Mountains vs. Beaches Preferences
1. Group Information

Group Name:

Members:

Mendoza, Jose Roart
Ragasa, Crist Gerrecho

Topic: Travel: Mountains vs. Beaches Preferences

Video Link:

2. Dataset

Dataset Title: Mountains vs. Beaches Preference (cleaned version, cleaned.csv)

Source (URL or reference):

Where the cleaned file came from: (midterm folder)

Number of rows and columns after cleaning: 52,444 rows and 14 columns. There are no missing values and no duplicate rows.

Column	Description
Age	Age of the traveler (18 to 69)
Gender	female / male / non-binary
Income	Annual income (20,001 to 119,999)
Education_Level	high school / bachelor / master / doctorate
Travel_Frequency	Number of trips (0 to 9)
Preferred_Activities	skiing / hiking / swimming / sunbathing
Vacation_Budget	Target: vacation budget (500 to 4,999)
Location	urban / suburban / rural
Proximity_to_Mountains	Distance to the nearest mountains
Proximity_to_Beaches	Distance to the nearest beaches
Favorite_Season	summer / fall / winter / spring
Pets	1 = has pets, 0 = no pets
Environmental_Concerns	1 = concerned, 0 = not concerned
Preference	1 = prefers mountains, 0 = prefers beaches
3. The Prediction Problem

Target column: Vacation_Budget

Input columns (13): Age, Gender, Income, Education_Level, Travel_Frequency, Preferred_Activities, Location, Proximity_to_Mountains, Proximity_to_Beaches, Favorite_Season, Pets, Environmental_Concerns, Preference. After one-hot encoding the five categorical columns, the model uses 21 numeric input features.

Is this a number or a class? A number. Vacation_Budget is a continuous value, so this is a regression problem.

4. Model

Model used: Linear Regression (scikit-learn LinearRegression), trained on an 80% training and 20% testing split (random_state=42).

Why this model fits our target column: The target is a continuous number, so a regression model is the right choice, and Linear Regression is the simplest one. Its coefficients are easy to interpret, since each one shows how much the budget changes when a feature changes. It also gives a clear baseline to compare against more complex models.

Feature scaling used: Yes. All features were standardized with StandardScaler (fitted on the training data only) so the coefficients are on the same scale and can be compared. Categorical columns were one-hot encoded with the first category dropped to avoid the dummy variable trap.

5. Results

Metrics:

Set	R²	Adjusted R²	MAE	MSE	RMSE
Train	0.0007	0.0002	1,122.08	1,680,852	1,296.48
Test	-0.0015	-0.0035	1,125.35	1,684,518	1,297.89
5-fold cross-validation R²: -0.0013, -0.0011, -0.0008, 0.0002, -0.0012 (mean -0.0009, standard deviation 0.0005)
Baseline RMSE (always predicting the average budget): 1,296.96
Strongest single predictor (simple regression): Preference, with the equation Vacation_Budget = 2748.56 - 23.01 x Preference and a test R² of about -0.0002

What the numbers mean for our topic: The model explains essentially none of the variation in vacation budget. The test R² is slightly negative and the test RMSE (1,297.89) is almost the same as the baseline (1,296.96), so it does no better than guessing the average budget for everyone. Mountain lovers (average budget about 2,731) and beach lovers (about 2,745) spend almost the same, so in this dataset a traveler's profile does not tell us how much they will spend.

Embed your result images here:

6. Testing on New Data

Each data point was entered and predicted one at a time in Section 10 of the notebook. The dataset's average budget is 2,741.80.

#	Input values	Predicted budget	Does it make sense?
1	Age 25, male, income 110,000, master's degree, 9 trips, skiing, urban, 20 from mountains, 280 from beaches, winter, no pets, environmental concerns yes, prefers mountains	2,714.96	No. A young, high-income, frequent traveler would be expected to budget more, but the prediction is slightly below the average.
2	Age 45, female, income 60,000, bachelor's degree, 4 trips, sunbathing, suburban, 250 from mountains, 10 from beaches, summer, has pets, environmental concerns no, prefers beaches	2,767.68	Partly. The value is plausible for a mid-income traveler, but it is close to the average and the model has no real reason for it.
3	Age 65, non-binary, income 22,000, high school, 0 trips, hiking, rural, 100 from mountains, 150 from beaches, fall, has pets, environmental concerns no, prefers mountains	2,773.03	No. A low-income person who never travels should have a lower budget, but this is the highest of the three predictions.

All three predictions fall within about 58 of each other and close to the dataset average. This matches the metrics: the model gives nearly the same answer for very different travelers.

7. Limitations and Responsible Use

What this model should not be used for: It should not be used to estimate real travelers' budgets, set prices or packages, decide who is offered deals, or make any financial decision about a person. Its predictions are almost the same as the average, so they carry no real information.

Who could be harmed if the prediction is wrong, and how badly: Travelers could be shown offers that don't fit their real budget, or be wrongly treated as low- or high-spending customers. The harm is low in a casual setting such as a travel suggestion, but it could become more serious if the prediction were used to deny a service or set a price. A business relying on it could also lose money by planning around a wrong number.

What in the data could make the model unfair or biased:

The dataset appears to be synthetic, with values spread evenly across their ranges, so it does not reflect how real people spend.
Only about 25% of records prefer mountains and 75% prefer beaches, so mountain travelers are less represented.
The data includes sensitive attributes such as Gender, Age, and Income. If a model were built on them, it could treat groups differently.
Some columns, such as Proximity_to_Mountains and Proximity_to_Beaches, have no clear unit.

What you would need before anyone could trust this in a real system:

Real survey or transaction data with a documented source and collection method.
A model that clearly beats the baseline on unseen data, which this one does not.
Testing of non-linear models and additional features, such as trip length, destination, and number of travelers.
Checks for fairness across gender, age, and income groups.
Human review of predictions and a plan for monitoring the model after deployment.
8. Key Insights
Linear Regression cannot predict Vacation_Budget from this dataset. The test R² is about -0.0015 and the test RMSE (1,297.89) matches the baseline (1,296.96).
No feature is meaningfully related to the budget. Every numeric feature has a correlation under 0.01 with Vacation_Budget, and even Income and Travel_Frequency show almost nothing.
Mountain lovers and beach lovers budget almost the same. The average budgets are about 2,731 and 2,745, a difference of around 14 against a standard deviation of about 1,297.
The model is not overfitting. Train and test metrics are nearly identical and cross-validation agrees, so the features simply carry almost no linear signal.
New-data predictions barely change. Three very different travelers received predictions within about 58 of each other and near the dataset average of 2,741.80.
9. How to Run
Open the notebook (Vacation_Budget_Linear_Regression.ipynb) in Google Colab.
Install dependencies from requirements.txt:
pip install -r requirements.txt

(Google Colab already includes these libraries, so this step is only needed if you run the notebook elsewhere.)

Run the upload cell and select cleaned.csv when prompted.
Run all cells from top to bottom (Runtime → Run all). Metrics appear in Section 8, and the new-data predictions are in Section 10.
