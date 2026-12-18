# Abalone Age Prediction – Exploratory Data Analysis

## 1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Abalone dataset using Python.

The objective is to investigate the physical characteristics of abalones, understand their age distribution, identify relationships between variables, and examine potential data-quality issues.

Abalone age is estimated using the number of rings in its shell. The dataset documentation specifies the following calculation:

**Estimated Age = Number of Rings + 1.5 years**

The analysis explores how physical measurements such as length, diameter, height and weight relate to the estimated age of abalones.

## 2. Dataset Information

- **Dataset:** Abalone Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/1/abalone)
- **Observations:** 4,177
- **Original Features:** 9
- **Derived Features:** 1 (`Age`)

### Dataset Features

| Feature | Description |
|---|---|
| Sex | Male (M), Female (F), or Infant (I) |
| Length | Longest shell measurement (mm) |
| Diameter | Diameter measurement (mm) |
| Height | Height measurement (mm) |
| Whole weight | Whole abalone weight (g) |
| Shucked weight | Weight of meat (g) |
| Viscera weight | Weight of gut after bleeding (g) |
| Shell weight | Weight after being dried (g) |
| Rings | Number of shell rings |
| Age | Estimated age in years (Rings + 1.5) |

## 3. Tools and Technologies

- **Python:** Primary programming language.
- **JupyterLab:** Development environment.
- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical computations.
- **Matplotlib:** Data visualisation.
- **Seaborn:** Statistical visualisation.

## 4. Project Workflow

### 4.1 Initial Data Inspection

- Loaded the dataset into a Pandas DataFrame.
- Examined the first few observations.
- Checked dataset dimensions and column names.
- Inspected data types and descriptive statistics.
- Checked for missing values and duplicate observations.

### 4.2 Data Preparation

- Examined categorical and numerical variables.
- Created a derived `Age` column using the formula `Rings + 1.5`.
- Retained the original `Rings` column.
- Investigated the completeness and structure of the dataset.

### 4.3 Univariate Analysis

Examined individual numerical variables to understand their distributions and statistical properties.

The analysis included:

- Descriptive statistics, including mean, median, standard deviation, minimum and maximum values.
- Histograms to examine distributions.
- Skewness calculations to identify distribution asymmetry.
- Boxplots to visualise spread and potential outliers.
- Interquartile Range (IQR) calculations to identify statistical outliers.

Variables examined:

- Length
- Diameter
- Height
- Whole weight
- Shucked weight
- Viscera weight
- Shell weight
- Rings

### 4.4 Categorical Analysis

Explored the categorical variable `Sex` to understand the composition of the dataset.

The analysis included:

- Frequency counts and percentage distribution.
- Count plots to visualise category representation.
- Boxplots comparing ring distributions across categories.
- Boxplots comparing whole weight across categories.

### 4.5 Bivariate Analysis

Investigated relationships between physical measurements and the number of shell rings.

Scatter plots were created to examine:

- Length vs Rings
- Diameter vs Rings
- Height vs Rings
- Whole weight vs Rings
- Shucked weight vs Rings
- Viscera weight vs Rings
- Shell weight vs Rings

The visualisations were used to identify positive associations, distribution patterns and potential relationships between physical characteristics and estimated age.

### 4.6 Correlation Analysis

Used Pearson correlation to investigate the strength and direction of linear relationships between numerical variables.

The analysis included:

- Generating a correlation matrix.
- Visualising correlations using a heatmap.
- Identifying variables with stronger relationships to ring count.
- Examining high correlations between physical measurements and potential multicollinearity.

### 4.7 Estimated Age Analysis

Created and explored the derived `Age` variable to interpret findings in years.

The analysis included:

- Calculating estimated age from ring count.
- Examining descriptive statistics.
- Visualising the estimated age distribution using a histogram and KDE curve.
- Comparing estimated age distributions across sex categories.
- Investigating the relationship between shell weight and estimated age.

### 4.8 Data Quality and Outlier Investigation

Investigated potential data-quality issues using statistical methods and individual observations.

The analysis included:

- Identifying outliers using the IQR method.
- Calculating the number and percentage of outliers across numerical variables.
- Investigating zero-height observations.
- Examining unusually high height measurements.
- Assessing whether unusual observations could be confirmed as errors.

No observations were automatically removed during this analysis.

## 5. Key Findings

The exploratory analysis identified several notable patterns:

- The dataset contains 4,177 observations with no missing values or duplicate rows.
- Male, female and infant categories are relatively evenly represented.
- Ring count and estimated age distributions are positively skewed.
- Most observations are concentrated within the middle age range.
- Physical measurements generally demonstrate positive relationships with ring count.
- Shell weight has the strongest Pearson correlation with ring count, approximately 0.63.
- Length and diameter have a particularly strong correlation of approximately 0.99.
- Whole weight is also highly correlated with shucked weight, viscera weight and shell weight.
- Infant abalones generally have lower ring counts and substantially lower whole weights than adult abalones.
- Potential data-quality concerns were identified in the Height variable, including two zero values and two unusually high measurements.

## 6. Data Quality Considerations and Limitations

Although the dataset contains no missing values or duplicate observations, further investigation identified some unusual measurements.

Two observations have a height of zero, which is physically implausible for an abalone. Two other observations have unusually high height values relative to their other physical measurements.

These observations were retained because their validity could not be confirmed from the available data.

Additionally, estimated age is derived from shell ring count rather than directly measured chronological age. Therefore, it should be interpreted as an estimate.

Pearson correlation measures linear relationships and does not establish causation. Similarly, statistical outliers identified through the IQR method are not necessarily erroneous observations.

## 7. Conclusion

This project explored the Abalone dataset through univariate, categorical, bivariate and correlation analysis.

The analysis identified patterns in physical measurements, estimated age distributions and relationships between variables. It also highlighted strong correlations between several physical measurements and potential data-quality issues that warrant further investigation.

The findings provide a foundation for understanding the dataset and identifying relevant considerations for future predictive modelling.

## 8. Future Work

Potential extensions of this project include:

- Developing regression models to predict abalone age.
- Comparing different machine learning algorithms.
- Investigating feature selection and feature engineering.
- Evaluating model performance and prediction errors.
- Examining the impact of unusual observations on predictive performance.

## 9. Repository Contents

- `abalone_age_eda.ipynb` – Jupyter Notebook containing the exploratory data analysis, visualisations and findings.
- `README.md` – Project documentation.

## 10. Acknowledgements and Dataset Source

The dataset used in this project was obtained from the UCI Machine Learning Repository.

**Original dataset:** [Abalone Dataset – UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/1/abalone)

**Original research reference:**

Nash, W., Sellers, T., Talbot, S., Cawthorn, A. and Ford, W. (1994). *The Population Biology of Abalone (Haliotis species) in Tasmania. I. Blacklip Abalone (H. rubra) from the North Coast and Islands of Bass Strait.*

The dataset was originally used for predicting the age of abalones from physical measurements.
