# Titanic Survival Analysis: Rose vs. Jack

# Overview

This project examines whether the survival outcomes of Rose and Jack in the movie Titanic reflect real survival patterns from the Titanic disaster.

Rose represents a first class female passenger, while Jack represents a third class male passenger. The analysis compares the survival rates between these two groups using historical Titanic passenger data.

# Research Question
Did first class female passengers (Rose) have significantly higher survival rates than third class male passengers (Jack) on the Titanic?

# Hypotheses
first class females passganers had higher rate of survival than thirse class male passangers

# Null Hypothesis (H₀)
There is no difference in survival rates between first class female passengers and third class male passengers.

# Alternative Hypothesis (H₁)
First class female passengers had a higher survival rate than third-class male passengers.

# Dataset

The dataset used for this project was from the Kaggle Titanic dataset:

https://www.kaggle.com/competitions/titanic/data

The primary file used in this analysis was `train.csv`.

Each observation in the dataset represents one passenger aboard the Titanic. The dataset contains passenger level information including:
- passenger class
- gender
- age
- fare
- family relationships
- and survival outcome

However, the data was cleaned and organized to only use the variables:
- Sex 
- Pclass
- Survived
This allowed me to focus on the first class female passengers (Rose) and third class males passangers (Jack). Also, Missing values in unrelated variables were not included in the analysis.

# Methods
This project used:

- Categorical Exploratory Data Analysis (EDA)
- Permutation Testing
- Bootstrapping

The analysis compared survival rate differences between:
- First class female passengers
- Third class male passengers

# Main Findings

The analysis found that first class female passengers had substantially higher survival rates than third class male passengers.

The categorical exploratory data analysis showed clear differences in survival outcomes between the two groups.

The permutation test produced a very small p-value, providing strong evidence against the null hypothesis.

Bootstrapping produced a confidence interval above zero, supporting the conclusion that first class females had significantly higher survival rates.

Overall, the findings suggest that the movie's portrayal of Rose surviving while Jack died was consistent with broader survival patterns observed in the real Titanic passenger data.

# Uncertainty Estimation

This project used 5,000 permutation resamples and 5,000 bootstrap resamples.

The permutation distribution was centered near zero under the null hypothesis, while the observed survival-rate difference appeared far outside the simulated distribution.

The bootstrap confidence interval remained above zero, suggesting that first class female passengers consistently had higher survival rates than third class male passengers.

# Limitations

This project focused only on two passenger groups and did not account for additional factors such as:
- age
- family size
- cabin location
- access to lifeboats

Additionally, the movie characters were simplified into passenger categories rather than exact historical individuals.


# References
- Kaggle Titanic Dataset  
  https://www.kaggle.com/competitions/titanic/data
-Titanic (1997 film), directed by James Cameron

# Python Libraries
- pandas
- numpy
- matplotlib
- seaborn

# Repository Contents
- final_analysis.ipynb
- README.md