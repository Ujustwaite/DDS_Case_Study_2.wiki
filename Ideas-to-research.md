# Possible avenues of analysis

1. You can break up this data a number of ways, but it has a certain set of common characteristics. 

* Some of the data is about employee experiences (how they like their job, community, how long they are with supervisor, etc.) Much of the data is on the Likert scale. 
* Other data is more concrete and continuous. It has to do with income, rates, etc. 
* Some of the data that is "Yes/No", "Male/Female", etc. may need to be recoded in order to be useful for analysis. 

2. There is clearly some relationship between Job Satisfaction and Role, in particular in the HR department. This might be worth looking at more closely.

3. We need to understand what the "rate" variables mean. What is their relationship to income? There are some negative rate to income ratios in the dataset. Is this where the company is losing money? Maybe? 

4. I started to play with the "Attrition" value against other fields. There might be enough relationship between things like "YearsAtCompany", "YearsSinceLastPromotion", "JobLevel", "MonthlyIncome", and "DistanceFromHome" for us to build a model that will help to predict an employee's risk of attrition. 