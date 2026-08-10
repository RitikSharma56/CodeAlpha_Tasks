# Used Car Price Prediction

## About the Project

This is a machine learning project where I worked on predicting the selling price of used cars based on different car-related features.

The main purpose of this project was to understand how a regression problem works and to practice the complete machine learning process, from data cleaning and analysis to model training and prediction.

## Dataset

The dataset contains information about used cars and their selling prices.

Some of the main columns are:

- Car Name
- Year
- Selling Price
- Present Price
- Kilometers Driven
- Fuel Type
- Selling Type
- Transmission
- Owner

I also created a new feature called **Car Age** from the year of the car.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Project Workflow

In this project, I worked through the following steps:

1. Loaded the car price dataset.
2. Checked the structure and basic information of the data.
3. Checked for missing values and duplicate records.
4. Performed exploratory data analysis.
5. Created graphs to understand the relationship between different features and selling price.
6. Created a `Car_Age` feature.
7. Separated the input features and target variable.
8. Converted categorical data into numerical values using one-hot encoding.
9. Split the data into training and testing sets.
10. Trained Linear Regression and Random Forest Regression models.
11. Evaluated both models.
12. Compared the model results.
13. Checked feature importance using Random Forest.
14. Used the selected model to make a sample price prediction.

## Machine Learning Models

### Linear Regression

Linear Regression was used as the first regression model. It provided a simple baseline for predicting the selling price.

### Random Forest Regression

Random Forest Regression was used as a second model to compare its performance with Linear Regression.

The better-performing model was selected based on the evaluation results.

## Model Performance

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Results

| Model | MAE | RMSE | R² Score |
|-------|-----|------|----------|
| Linear Regression | Add your result | Add your result | Add your result |
| Random Forest | Add your result | Add your result | Add your result |

The final model was selected by comparing the performance of both models on the test dataset.

> The values in the table are based on the results obtained from my notebook.

## Exploratory Data Analysis

Some of the analysis performed in this project includes:

- Distribution of selling prices
- Present price vs selling price
- Kilometers driven vs selling price
- Year vs selling price
- Fuel type vs selling price
- Car age vs selling price
- Actual vs predicted prices

These visualizations helped me understand the data before training the models.

## Feature Importance

Random Forest feature importance was used to understand which features were more useful for predicting the selling price.

This helped me get a better idea of which car characteristics had more influence on the model's predictions.

## Sample Prediction

After training the model, I tested it using an unseen car from the test dataset.

The predicted selling price was then compared with the actual selling price to see how close the model's prediction was.

## Project Structure

```text
Used_Car_Price_Prediction_ML/

├── car_data.csv
├── Used_Car_Price_Prediction.ipynb
├── Used_Car_Price_Prediction.py
└── README.md
