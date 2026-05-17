# Titanic Survival Analysis: Rose vs. Jack

# Overview

This project examines whether the survival outcomes of Rose and Jack in the movie Titanic reflect real survival patterns from the Titanic disaster.

Rose represents a first class female passenger, while Jack represents a third class male passenger. The analysis compares the survival rates between these two groups using historical Titanic passenger data.

# Research Question

Did first class female passengers have significantly higher survival rates than third class male passengers on the Titanic?

# Hypotheses
first class females passganers had higher rate of survival than thirse class male passangers
# Null Hypothesis (H₀)
There is no difference in survival rates between first class female passengers and third class male passengers.

# Alternative Hypothesis (H₁)
First class female passengers had a higher survival rate than third-class male passengers.

# Dataset

Kaggle Titanic Dataset:

https://www.kaggle.com/competitions/titanic/data

the datase is called train.csv
# Methods

This project used:

- Categorical Exploratory Data Analysis (EDA)
- Permutation Testing
- Bootstrapping

The analysis compared survival-rate differences between:
- First class female passengers
- Third class male passengers

# Main Findings

The analysis found that first class female passengers had substantially higher survival rates than third class male passengers.

The permutation test produced a very small p-value, providing strong evidence against the null hypothesis.

Bootstrapping produced a confidence interval above zero, supporting the conclusion that first class females had significantly higher survival rates.

Overall, the findings suggest that the movie's portrayal of Rose surviving while Jack died was consistent with broader survival patterns observed in the real Titanic passenger data.

## Repository Contents
- final_analysis.ipynb
- README.md