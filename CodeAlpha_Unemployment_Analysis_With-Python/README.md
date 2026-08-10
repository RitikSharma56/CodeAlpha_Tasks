# Unemployment Analysis in India

## About the Project

This project focuses on analyzing unemployment data in India using Python.

The main purpose of the project was to understand how unemployment rates changed over time and how they differed across regions and between rural and urban areas.

I also looked at the available 2020 data to understand the changes during the COVID-19 period.

## Dataset

I used two unemployment datasets for this project.

### Dataset 1

The first dataset contains information such as:

- Region
- Date
- Frequency
- Estimated Unemployment Rate (%)
- Estimated Employed
- Estimated Labour Participation Rate (%)
- Region.1
- Longitude
- Latitude

### Dataset 2

The second dataset contains similar unemployment information along with an `Area` column, which allows comparison between:

- Rural
- Urban

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab

## Project Workflow

In this project, I worked through the following steps:

1. Loaded the unemployment datasets.
2. Checked the structure and basic information of the datasets.
3. Cleaned the column names.
4. Checked for missing values.
5. Checked for duplicate records.
6. Converted the date column into a proper date format.
7. Created Year and Month columns for time-based analysis.
8. Analyzed the overall unemployment trend.
9. Analyzed monthly unemployment patterns.
10. Studied unemployment during the COVID-19 period.
11. Compared unemployment across different periods.
12. Compared unemployment rates across regions.
13. Found the highest and lowest unemployment observations.
14. Compared rural and urban unemployment rates.
15. Identified important findings and possible policy implications.
16. Summarized the results and limitations of the analysis.

## Data Analysis

The project includes different types of analysis to understand the unemployment data.

### Overall Trend

The average unemployment rate was analyzed over time to understand how unemployment changed during the available period.

### Monthly Analysis

Monthly unemployment rates were compared to identify months with relatively higher and lower unemployment.

### COVID-19 Analysis

The available 2020 data was studied to understand changes in unemployment during the COVID-19 period.

The analysis was based on the available data rather than assuming that COVID-19 was the only reason for changes in unemployment.

### Regional Analysis

Average unemployment rates were calculated for different regions to identify differences in unemployment across India.

### Rural vs Urban Analysis

The second dataset was used to compare average unemployment rates between rural and urban areas.

## Key Findings

Based on the analysis performed in the project:

- The overall average unemployment rate in the main 2020 dataset was approximately **12.24%**.
- The highest recorded unemployment rate was **75.85%** in **Puducherry** in April 2020.
- The lowest recorded unemployment rate was **0.50%** in **Karnataka** in August 2020.
- The average unemployment rate in the rural areas was approximately **10.32%**.
- The average unemployment rate in the urban areas was approximately **13.17%**.
- Unemployment rates varied considerably across different regions and time periods.

## Economic and Social Policy Insights

The analysis can be useful for understanding where employment-related support may be needed.

Some possible areas of focus are:

- Regions with higher unemployment may need targeted employment programs.
- Skill-development and vocational training can be strengthened in areas with higher unemployment.
- Differences between rural and urban unemployment can help in designing area-specific employment strategies.
- Periods of sharp increases in unemployment may require temporary employment and income support.
- Regular monitoring of unemployment data can help identify changes in the labour market.

These points are observations and possible policy considerations based on the available data.

## Visualizations

The project includes visualizations for:

- Overall unemployment trend
- Monthly unemployment trend
- COVID-19 period
- Regional unemployment comparison
- Highest and lowest unemployment rates
- Rural vs Urban unemployment comparison

## Limitations

- The main dataset covers a limited period of 2020 rather than a long-term time series.
- The analysis shows patterns in the available data but does not prove direct causes of unemployment.
- Other factors such as education, industry, income, and government policies were not included.
- The COVID-19 analysis should be interpreted as a comparison of the available data during the period rather than a complete causal study.

## Future Improvements

In the future, this project can be improved by:

- Using unemployment data from more years.
- Including additional demographic and economic factors.
- Building a model to forecast future unemployment rates.
- Creating an interactive dashboard for exploring unemployment trends.
- Adding more detailed analysis by age, education, industry, and gender if suitable data is available.

## Project Structure

CodeAlpha_Unemployment_Analysis_With-Python/
│
├── CodeAlpha_Task2_Unemployment_Analysis.ipyb
├── codealpha_task2_unemployment_analysis.py
├── README.md
├── Unemployment in India.csv
├── Unemployment_Rate_upto_11_2020.csv