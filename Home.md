Welcome to the statistical_learning wiki!

### Confidence Interval 

Definition: 
> Confidence intervals are constructed at a confidence level, such as 95 %, selected by the user. What does this mean? It means that if the same population is sampled on numerous occasions and interval estimates are made on each occasion, the resulting intervals would bracket the true population parameter in approximately 95 % of the cases. 
Source: https://www.itl.nist.gov/div898/handbook/prc/section1/prc14.htm

*Tibshirani* 
> And what the theory tells us is that if I form, say, 100 confidence intervals, 100 of these brackets, 95% of the time, they will contain the true value.

Confidence intervals are sample specific. For every sample dataset, you obtain a different confidence interval. The X% confidence interval tells us that if estimate a parameter from a 100 different sample sets, I will obtain 100 different confidence intervals. And in X% of these confidence intervals will lie the true value of the parameter. 

Common misuse:
Once a confidence interval from a sample is obtained, it's sometimes said that the there's a 95% chance that the true parameter lies within that single confidence interval. 
