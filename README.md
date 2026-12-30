
East_Africa_Small_Shop_Sales_Helper.ipynb
East_Africa_Small_Shop_Sales_Helper.ipynb_
East Africa Small Shop Sales Helper: Kakuma First Test
SDG 8 Decent Work
Small shop owners in East Africa find it hard to know how much stock to buy because sales change every day. My model predicts daily sales from distribution period, rainy weather, and temperature, so that they can buy enough stock without waste. I test it first with Kakuma example data.

Data source: Made-up data created in Python in this notebook, based on Kakuma shop experience. It is not real shop records. It shows my skills, it does not prove real sales.

AI help: I used Meta AI to explain steps slowly and check code. I will explain every step in the walkthrough.


[ ]


[ ]

Rows before cleaning: 153
        date day_of_week is_distribution_period rainy  temperature  \
0 2026-06-01      Monday                     No    No         34.0   
1 2026-06-02     Tuesday                     No    No         33.0   
2 2026-06-03   Wednesday                     No   Yes         37.0   
3 2026-06-04    Thursday                   yes     No         38.0   
4 2026-06-05      Friday                    Yes    No         34.0   

   daily_sales_kes  
0           4894.0  
1           4807.0  
2           3328.0  
3           5102.0  
4           6828.0  
C2 Load and Inspect
I notice sales may be higher in distribution period. Temperature is hot, 31 to 40 degrees, like Kakuma.


[ ]
print(df.head())
print("Shape:", df.shape)
df.info()
print(df.describe())
print("Missing values:")
print(df.isna().sum())
        date day_of_week is_distribution_period rainy  temperature  \
0 2026-06-01      Monday                     No    No         34.0   
1 2026-06-02     Tuesday                     No    No         33.0   
2 2026-06-03   Wednesday                     No   Yes         37.0   
3 2026-06-04    Thursday                   yes     No         38.0   
4 2026-06-05      Friday                    Yes    No         34.0   

   daily_sales_kes  
0           4894.0  
1           4807.0  
2           3328.0  
3           5102.0  
4           6828.0  
Shape: (153, 6)
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 153 entries, 0 to 152
Data columns (total 6 columns):
 #   Column                  Non-Null Count  Dtype         
---  ------                  --------------  -----         
 0   date                    153 non-null    datetime64[ns]
 1   day_of_week             153 non-null    object        
 2   is_distribution_period  153 non-null    object        
 3   rainy                   153 non-null    object        
 4   temperature             151 non-null    float64       
 5   daily_sales_kes         153 non-null    float64       
dtypes: datetime64[ns](1), float64(2), object(3)
memory usage: 7.3+ KB
                                date  temperature  daily_sales_kes
count                            153   151.000000       153.000000
mean   2026-08-13 01:24:42.352941056    35.496689      6297.836601
min              2026-06-01 00:00:00    31.000000      3252.000000
25%              2026-07-06 00:00:00    33.000000      4451.000000
50%              2026-08-13 00:00:00    35.000000      5102.000000
75%              2026-09-20 00:00:00    38.000000      7273.000000
max              2026-10-28 00:00:00    40.000000     98000.000000
std                              NaN     3.010812      7621.237573
Missing values:
date                      0
day_of_week               0
is_distribution_period    0
rainy                     0
temperature               2
daily_sales_kes           0
dtype: int64
C4 Clean
I fix messy text, remove duplicates, fill missing temperature with median, and remove outlier sales above KES 20000. I show rows before and after.


[ ]
rows_before = len(df)

df["is_distribution_period"] = df["is_distribution_period"].str.strip().str.title()
df["rainy"] = df["rainy"].str.strip().str.title()
df["date"] = pd.to_datetime(df["date"])

print("Duplicates:", df.duplicated().sum())
df = df.drop_duplicates()

df["temperature"] = df["temperature"].fillna(df["temperature"].median())
df = df[df["daily_sales_kes"] < 20000]

print("Rows before:", rows_before)
print("Rows after:", len(df))
print(df.head())
Duplicates: 3
Rows before: 153
Rows after: 149
        date day_of_week is_distribution_period rainy  temperature  \
0 2026-06-01      Monday                     No    No         34.0   
1 2026-06-02     Tuesday                     No    No         33.0   
2 2026-06-03   Wednesday                     No   Yes         37.0   
3 2026-06-04    Thursday                    Yes    No         38.0   
4 2026-06-05      Friday                    Yes    No         34.0   

   daily_sales_kes  
0           4894.0  
1           4807.0  
2           3328.0  
3           5102.0  
4           6828.0  
C3 Ask Questions
Q1 groupby: Is average sales higher in distribution period? Q2 filter: What happened on rainy days? Q3 sort: Which days had highest sales?


[ ]
print("Q1 Average sales by distribution period:")
print(df.groupby("is_distribution_period")["daily_sales_kes"].mean())
print()

print("Q2 Rainy days:")
print(df[df["rainy"] == "Yes"][["date", "temperature", "daily_sales_kes"]].head())
print()

print("Q3 Highest sales days:")
print(df.sort_values("daily_sales_kes", ascending=False).head())
Q1 Average sales by distribution period:
is_distribution_period
No     4511.790698
Yes    7373.428571
Name: daily_sales_kes, dtype: float64

Q2 Rainy days:
         date  temperature  daily_sales_kes
2  2026-06-03         37.0           3328.0
7  2026-06-08         33.0           4574.0
14 2026-06-15         35.0           6332.0
18 2026-06-19         39.0           3507.0
21 2026-06-22         40.0           6953.0

Q3 Highest sales days:
          date day_of_week is_distribution_period rainy  temperature  \
90  2026-08-30      Sunday                    Yes    No         40.0   
13  2026-06-14      Sunday                    Yes    No         40.0   
6   2026-06-07      Sunday                    Yes    No         40.0   
143 2026-10-22    Thursday                    Yes    No         40.0   
26  2026-06-27    Saturday                    Yes    No         39.0   

     daily_sales_kes  
90            8456.0  
13            8438.0  
6             8409.0  
143           8342.0  
26            8317.0  
C5 Charts
Insight 1: Average sales are much higher in distribution period than normal days.


[ ]
avg_sales = df.groupby("is_distribution_period")["daily_sales_kes"].mean()

plt.figure(figsize=(7, 5))
sns.barplot(x=avg_sales.index, y=avg_sales.values)
plt.title("Average Daily Sales by Distribution Period")
plt.xlabel("Distribution Period")
plt.ylabel("Average Daily Sales (KES)")
plt.show()

Insight 2: Rainy days have lower sales because customers move less and roads are hard.


[ ]
plt.figure(figsize=(7, 5))
sns.boxplot(data=df, x="rainy", y="daily_sales_kes")
plt.title("Daily Sales on Rainy and Non-Rainy Days")
plt.xlabel("Rainy")
plt.ylabel("Daily Sales (KES)")
plt.show()

Insight 3: Hotter days have slightly higher sales, but distribution period makes bigger difference than temperature.


[ ]
plt.figure(figsize=(7, 5))
sns.scatterplot(data=df, x="temperature", y="daily_sales_kes", hue="is_distribution_period")
plt.title("Temperature and Daily Sales")
plt.xlabel("Temperature (Celsius)")
plt.ylabel("Daily Sales (KES)")
plt.show()

C6 Features and Target
Target is daily_sales_kes, the number I predict. Features are is_distribution_period, rainy, and temperature, things I know before the day. Words Yes/No become numbers 1/0 using get_dummies, because model needs numbers.

C7 Train and Test Split
I keep 20% rows for testing. Model never sees test rows while learning, like exam questions not seen before.


[ ]
from sklearn.model_selection import train_test_split

X = pd.get_dummies(
    df[["is_distribution_period", "rainy", "temperature"]],
    columns=["is_distribution_period", "rainy"],
    drop_first=True
)
y = df["daily_sales_kes"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

print("Feature columns:", list(X.columns))
print("Train rows:", len(X_train))
print("Test rows:", len(X_test))
print(X.head())
Feature columns: ['temperature', 'is_distribution_period_Yes', 'rainy_Yes']
Train rows: 119
Test rows: 30
   temperature  is_distribution_period_Yes  rainy_Yes
0         34.0                       False      False
1         33.0                       False      False
2         37.0                       False       True
3         38.0                        True      False
4         34.0                        True      False
C8 Train Model
I use LinearRegression because target is a number. fit means model learns weights from train rows. predict means model guesses sales for test rows.

C9 Measure and C10 Compare
MAE is mean absolute error, average mistake in KES. I compare model with simple guess using average sales.


[ ]
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error

model = LinearRegression()
model.fit(X_train, y_train)

predictions = model.predict(X_test)

mae = mean_absolute_error(y_test, predictions)
baseline_mae = mean_absolute_error(y_test, [y_train.mean()] * len(y_test))

print("Model MAE: KES", round(mae))
print("Simple average guess MAE: KES", round(baseline_mae))
print("My model is wrong by about KES", round(mae), "per day on test data.")
Model MAE: KES 314
Simple average guess MAE: KES 1601
My model is wrong by about KES 314 per day on test data.
Prediction for Tomorrow
Example: tomorrow is distribution period, not rainy, temperature 35 degrees. Owner can use prediction to decide stock. Do not trust model during curfew, stock shortage, or aid delay, because those are not in data.


[ ]
tomorrow = pd.DataFrame([{
    "temperature": 35,
    "is_distribution_period_Yes": 1,
    "rainy_Yes": 0
}])[X.columns]

prediction = model.predict(tomorrow)[0]
print("Tomorrow prediction: KES", round(prediction))
Tomorrow prediction: KES 7509
Stretch S1 Classification
Busy day means sales above KES 6500, yes or no. This is classification, predicting group not number.

Stretch S2 Two Models
Compare LinearRegression and DecisionTreeRegressor on same test rows. Smaller MAE wins.

Stretch S3 Learning or Memorising
Compare train MAE and test MAE. If train is much smaller, model memorised.


[ ]

S2 Linear MAE: 314
S2 Tree MAE: 326
S3 Train MAE: 381
S3 Test MAE: 314

S1 Busy day accuracy: 0.9
S1 Confusion matrix:
[[10  3]
 [ 0 17]]
Precision: 0.85
Recall: 1.0
Colab paid products
-
Cancel contracts here
