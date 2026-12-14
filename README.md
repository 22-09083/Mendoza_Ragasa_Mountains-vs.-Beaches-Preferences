# Predicting Vacation Budget using Linear Regression

## 1. Group Information

* **Group Name:**
* **Members:** Mendoza, Jose Roart / Ragasa, Crist Gerrecho
* **Topic:** Travel: Mountains vs. Beaches Preferences
* **Video Link:**

## 2. Dataset

* **Dataset Title:** Mountains vs. Beaches Preference
* **Source (URL or reference):**
* **Where the cleaned file came from:** (midterm folder), saved as `cleaned.csv`.
* **Number of rows and columns after cleaning:** 52,444 rows and 14 columns (13 inputs and 1 target). There are no missing values and no duplicate rows after cleaning.

Cleaning steps:
*
*
*

## 3. The Prediction Problem

* **Target column:** `Vacation_Budget` (the amount a traveler plans to spend on a vacation, from 500 to 4,999)
* **Input columns:** `Age`, `Gender`, `Income`, `Education_Level`, `Travel_Frequency`, `Preferred_Activities`, `Location`, `Proximity_to_Mountains`, `Proximity_to_Beaches`, `Favorite_Season`, `Pets`, `Environmental_Concerns`, and `Preference` (1 = prefers mountains, 0 = prefers beaches). After the five categorical columns are turned into 0/1 columns, the model uses 21 input features.
* **Is this a number or a class?** A number, so this is a regression problem.

## 4. Model

* **Model used:** Linear Regression
* **Why this model fits our target column:** Vacation budget is a number, not a class or label, so we need a regression model. Linear regression predicts a number from several inputs, and its coefficients show how each input is related to the prediction.
* **Feature scaling used:** Yes. `StandardScaler` is applied to all input features, so their coefficients can be compared. Linear regression does not require it. The scaler is fitted on the training set only (80% train, 20% test, `random_state=42`).

## 5. Results

| Metric (test set, 20%) | Linear Regression | Guessing the average |
|---|---|---|
| R-squared | -0.0015 | -0.0000 |
| Adjusted R-squared | -0.0035 | |
| MAE (budget) | 1,125.35 | 1,124.89 |
| RMSE (budget) | 1,297.89 | 1,296.91 |

By our rule of thumb, an R-squared close to 0 is **very poor**: the model is no better than guessing.

The training R-squared is 0.0007 (adjusted 0.0002), and the 5-fold cross-validation R-squared averages -0.0009.

**What the numbers mean for our topic:** The model explains almost none of the variation in vacation budget. Predictions are typically off by about 1,125 on budgets that range from 500 to 4,999, which is the same error as guessing the average budget (about 2,743) for everyone. Mountain lovers (average about 2,731) and beach lovers (about 2,745) spend almost the same.

![Metrics]()

![Actual vs predicted]()

## 6. Testing on New Data

| Input | Traveler A | Traveler B | Traveler C |
|---|---|---|---|
| Age | 25 | 45 | 65 |
| Gender | male | female | non-binary |
| Income | 110,000 | 60,000 | 22,000 |
| Education level | master | bachelor | high school |
| Travel frequency | 9 | 4 | 0 |
| Preferred activity | skiing | sunbathing | hiking |
| Location | urban | suburban | rural |
| Proximity to mountains | 20 | 250 | 100 |
| Proximity to beaches | 280 | 10 | 150 |
| Favorite season | winter | summer | fall |
| Pets | No | Yes | Yes |
| Environmental concerns | Yes | No | No |
| Preference | Mountains | Beaches | Mountains |
| **Predicted vacation budget** | **about 2,715** | **about 2,768** | **about 2,773** |

Does each prediction make sense?
* **A:** No. A young, high-income person who travels 9 times is expected to budget more, but the prediction is slightly below the dataset average of 2,742.
* **B:** Partly. The value is believable for a mid-income traveler, but it is close to the average and the model has no real reason for it.
* **C:** No. A low-income person who does not travel should have a lower budget, but this is the highest of the three predictions.

All three predictions are within about 58 of each other, so the model gives nearly the same answer for very different travelers.

## 7. Limitations and Responsible Use

* **What this model should not be used for:** estimating a real person's budget, setting prices or packages, deciding who gets offers, or any decision about money.
* **Who could be harmed if the prediction is wrong, and how badly:** A travel business that plans around a wrong estimate could lose money, and travelers could be shown offers that do not match their real budget. The harm is low for a casual suggestion but could become more serious if the prediction were used to set a price or deny a service.
* **What in the data could make the model unfair or biased:** The values look evenly spread, which suggests the data is synthetic and not from real travelers. Only about 25% of people prefer mountains and 75% prefer beaches. The data includes gender, age, and income, so a model built on it could treat groups differently.
* **What you would need before anyone could trust this in a real system:** real survey or booking data with a known source, a model that clearly beats the guess-the-average baseline on new data, more useful inputs such as trip length and destination, checks across gender, age, and income groups, and human review of the predictions.

## 8. Key Insights

1. Linear regression cannot predict vacation budget from this dataset. The test R-squared is -0.0015, and the test RMSE (1,297.89) is almost the same as guessing the average (1,296.91).
2. No input is meaningfully related to the budget. Every numeric input has a correlation below 0.01 with `Vacation_Budget`, including income (-0.001) and travel frequency (0.004).
3. Mountain lovers and beach lovers budget almost the same: about 2,731 versus about 2,745.
4. Training R-squared (0.0007) and test R-squared (-0.0015) are close, so there is no sign of overfitting. The inputs simply carry almost no signal about the budget.
5. Three very different new travelers received predictions within about 58 of each other.

## 9. How to Run

1. Open `MENDOZA_RAGASA_Mountains vs. Beaches Preferences.ipynb` in Google Colab (**File > Upload notebook**).
2. Upload `requirements.txt` in the Files panel, then run this in a new cell:
   ```
   !pip install -r requirements.txt
   ```
3. Run the cells from top to bottom. When asked, upload `cleaned.csv`.
4. Near the end (Section 10), edit the values in each of the three prediction cells to test new travelers, then run them one at a time.
