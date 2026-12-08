# Formative Assessment 7

The activity is to use models to analyze the Concrete Compressive Strength dataset.
The goal is to identify which variables are necessary in predicting concrete strength and determine which regression model performs better. 

## Dataset 
* Number of observations: 1,030

* Number of variables: 9

* Missing values: 0

The dataset contains concrete ingredients and age as explanatory variables, while Concrete Strength is the response variable.

## Packages Used

The following R packages were used:

* readxl – used to import the Excel dataset.

* ggplot2 – used to create graphs.

* knitr – used to display tables.

## Steps Performed
1. Installing and Loading Packages - Install and load the packages needed for the analysis
2. Reading the Dataset - Download the excel file and import in intro R for analysis.
3. Initial Model Regression - Fit the multiple linear regression model using all the eight explanatory variables.
4. Model Selection - Compare the candidate models using Adjusted R-squared, Mallows' Cp, AIC, AICc, and BIC.
5. Cross-Validation - Compare the predictive performance of the selected models.
6. Interpretation - Review the results and determine how well the selected model predicts concrete strength.

## Tools Used 
* RStudio (Posit Cloud)
