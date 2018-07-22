### Why is linear regression important to understand? 
* Linear regression is very extensible and can be used to capture nonlinear effects
* Simple methods can outperform more complex ones if the data are noisy
* Understanding simpler methods sheds light on more complex ones

## Background 
### F-statistic 
The F statistic tests the null hypothesis that none of the predictors has any effect. Rejecting that null means concluding that *some* predictor has an effect, not that *all* of them do.

### t-statistic 
 
## Interpretations 
### Coefficients & Transformations
1. `y = beta_0 + beta_1*x + e` : For every one unit increase in `x`, `y` increases by `beta_1` units. 
2. `ln(y) =  beta_0 + beta_1*x + e`: For every one unit increase in `x`, `y` increases by `beta_1` percent. 
3.  `ln(y) =  beta_0 + beta_1*ln(x) + e`:  For every one percent increase in `x`, `y` increases by `beta_1` percent. 

In a linear regression with several variables, a variable has a positive regression coefficient does not automatically mean that its correlation with the response is positive. Positive correlation only means that the univariate regression has a positive correlation. So, the interpretations of 1. - 3. only apply if the multiple x variables are independent. 


#### References:
1. [StackExchange: How to interpret regression equations with logarithms, based on log difference being approximate to percentage change?](https://stats.stackexchange.com/questions/199256/how-to-interpret-regression-equations-with-logarithms-based-on-log-difference-b?rq=1)

2. [StackExchange: Interpreting percentage units regression](https://stats.stackexchange.com/questions/16747/interpreting-percentage-units-regression)

3. [First difference of log is approximately a percentage change](http://people.duke.edu/~rnau/411log.htm)

### Questions 

1. Is R^2 = correlation coefficient between X and Y for multivariate X?


## Ridge regression

* Scaling the input doesn't change the linear regression (since the coefficients can rescale to compensate the scaling of of the input)
* With ridge regression you have to be careful, since the coeffeicents are part of the ccost function. 
* One way to compensate for this is to z-score the input.


## Step Functions
* You discretize X into several buckets and fit a linear regression for each  band.  

## Splines 
* Cubic Spline = Fit local regression with cubic function + enforce continuity of the 1st and 2nd order derivative. 
* Linear spline = Fit local regression with cubic function + enforce continuity of the 0th derivative. 