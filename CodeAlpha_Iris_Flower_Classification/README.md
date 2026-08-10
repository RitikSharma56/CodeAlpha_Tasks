# Iris Flower Classification

## About the Project

This is a basic machine learning project based on the Iris dataset. The aim of the project is to classify an Iris flower into its species using its sepal and petal measurements.

I made this project to understand the basic workflow of a machine learning classification problem, including data analysis, visualization, model training, and evaluation.

## Dataset

The Iris dataset contains measurements of different Iris flowers.

### Features

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### Target

The target variable contains three Iris species:

- Iris-setosa
- Iris-versicolor
- Iris-virginica

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Project Steps

In this project, I worked on the following steps:

1. Loaded the Iris dataset.
2. Checked the dataset structure and values.
3. Performed basic data analysis.
4. Created visualizations to understand the data.
5. Separated features and target values.
6. Split the data into training and testing sets.
7. Trained a Logistic Regression model.
8. Made predictions using the trained model.
9. Evaluated the model performance.

## Machine Learning Model

### Logistic Regression

I used Logistic Regression as the classification algorithm.

The model uses the flower measurements to predict which species the Iris flower belongs to.

## Model Performance

The model was evaluated using the test dataset.

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score

The actual performance values are available in the Jupyter/Google Colab notebook.

> Note: The performance values are based on the train-test split used in this project.

## Project Structure

```text
Iris_Flower_Classification_ML/
│
├── Iris_Flower_Classification.ipynb
├── Iris_Flower_Classification.py
├── Iris.csv
└── README.md