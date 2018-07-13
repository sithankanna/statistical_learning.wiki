### Why is linear regression important to understand? 
* Linear regression is very extensible and can be used to capture nonlinear effects
* Simple methods can outperform more complex ones if the data are noisy
* Understanding simpler methods sheds light on more complex ones

## Background 
### F-statistic 
The F statistic tests the null hypothesis that none of the predictors has any effect. Rejecting that null means concluding that *some* predictor has an effect, not that *all* of them do.

### t-statistic 
 
## Interpretations 
1. In a linear regression with several variables, a variable has a positive regression coefficient does not automatically mean that its correlation with the response is positive. Positive correlation only means that the univariate regression has a positive correlation. 

### Coefficients & Transformations
* `y = beta_0 + beta_1*x + e` : For every one unit increase in `x`, `y` increases by `beta_1` units. 
* `ln(y) =  beta_0 + beta_1*x + e`: For every one unit increase in `x`, `y` increases by `beta_1`%. 


*First difference of log is approximately a percentage change* (http://people.duke.edu/~rnau/411log.htm)
### Questions 

1. Is R^2 = correlation coefficient between X and Y for multivariate X?