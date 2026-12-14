# Task 3: Linear Regression
Elevate Labs – AI & ML Internship

## Dataset
House Price Prediction dataset (Housing.csv)

## What I Did
1. Loaded the dataset and checked for missing values
2. Converted yes/no columns to 1/0 and one-hot encoded furnishingstatus
3. Split the data into train and test sets (80/20)
4. Built a simple linear regression model (area → price)
5. Built a multiple linear regression model using all features
6. Evaluated both models using MAE, MSE and R²
7. Plotted the regression line and interpreted the coefficients

## Results
| Model | MAE | MSE | R² |
|-------|-----|-----|----|
| Simple (area) | 1,474,748 | 3.68 × 10¹² | 0.27 |
| Multiple (all features) | 970,043 | 1.75 × 10¹² | 0.65 |

## Key Findings
- Area alone explains only about 27% of price variation; using all features raises R² to about 65%
- Bathrooms has the largest positive effect on price, followed by air conditioning, hot water heating and preferred area
- Unfurnished and semi-furnished houses are predicted to be cheaper than furnished ones

## Tools
Python, Pandas, Scikit-learn, Matplotlib

## Author
Shreyash Kamble

## Interview Questions

**1. What assumptions does linear regression make?**
It assumes a linear relationship between the inputs and the output, independent errors, constant variance of the errors (homoscedasticity), errors that are roughly normally distributed, and no strong correlation between the input features (no multicollinearity).

**2. How do you interpret the coefficients?**
A coefficient tells how much the predicted output changes when that feature increases by one unit, keeping all other features fixed. For example, in my model each extra bathroom increased the predicted price by about 1.09 million. The sign shows the direction: positive means price goes up, negative means it goes down.

**3. What is R² score and its significance?**
R² shows what fraction of the variation in the target is explained by the model. It ranges up to 1, and higher is better. In this task, area alone gave R² of 0.27, while all features together gave 0.65, which shows the extra features help a lot.

**4. When would you prefer MSE over MAE?**
MSE squares the errors, so large mistakes are punished much more. I prefer it when big errors are especially costly and should be avoided. MAE is easier to read because it is in the same unit as the target and is less affected by outliers.

**5. How do you detect multicollinearity?**
By checking the correlation matrix for features that are highly correlated with each other, or by calculating the Variance Inflation Factor (VIF). A VIF above about 5 to 10 is usually a warning sign.

**6. What is the difference between simple and multiple regression?**
Simple regression uses one input feature to predict the output, while multiple regression uses two or more. In this task, the simple model used only area, and the multiple model used all the house features, which gave much better results.

**7. Can linear regression be used for classification?**
Not properly. Linear regression gives continuous values that can go below 0 or above 1, so it does not work well as a probability. For classification, logistic regression is the right choice.

**8. What happens if you violate regression assumptions?**
The coefficients can become unreliable or biased, the standard errors and significance tests become wrong, and the predictions may be poor. For example, strong multicollinearity makes the coefficients unstable, and non-linear data makes the straight-line model a bad fit.
