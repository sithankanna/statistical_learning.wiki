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
Which of the following are true statements? Select all that apply:

What can be said about the confidence interval 
A 95% confidence interval is a random interval that contains the true parameter 95% of the time
The true parameter (unknown to me) is 0.5. If I sample data and construct a 95% confidence interval, the interval will contain 0.5 95% of the time.

What cannot be said about the confidence interval
* I perform a linear regression and get a 95% confidence interval from 0.4 to 0.5. There is a 95% probability that the true parameter is between 0.4 and 0.5.
* The true parameter is a random value that has 95% chance of falling in the 95% confidence interval

Confidence interval is a frequentist measure and does treats the true parameter as deterministic 


### Difference Between Prediction and Confidence Intervals
> I have seen someone compute a confidence interval for the mean, and use it as if it was a prediction interval for a future observation. The trouble is, confidence intervals for the mean are much narrower than prediction intervals, and so this gave him an exaggerated and false sense of the accuracy of his forecasts. Instead of the interval containing 95% of the probability space for the future observation, it contained only about 20%. - Rob Hyndman

https://robjhyndman.com/hyndsight/intervals/

<a href="https://www.codecogs.com/eqnedit.php?latex=\text{SE}_{\hat{\mu}_x}(x)&space;=&space;\hat{\sigma}\sqrt{\frac{1}{n}&space;&plus;&space;\frac{x&space;-&space;\bar{x}}{(\sum_{i=1}^N&space;x_i&space;-&space;\bar{x})^2}}&space;\qquad&space;\text{SE}_{\hat{y}}(x)&space;=&space;\hat{\sigma}\sqrt{1&space;&plus;&space;\frac{1}{n}&space;&plus;&space;\frac{x&space;-&space;\bar{x}}{(\sum_{i=1}^N&space;x_i&space;-&space;\bar{x})^2}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\text{SE}_{\hat{\mu}_x}(x)&space;=&space;\hat{\sigma}\sqrt{\frac{1}{n}&space;&plus;&space;\frac{x&space;-&space;\bar{x}}{(\sum_{i=1}^N&space;x_i&space;-&space;\bar{x})^2}}&space;\qquad&space;\text{SE}_{\hat{y}}(x)&space;=&space;\hat{\sigma}\sqrt{1&space;&plus;&space;\frac{1}{n}&space;&plus;&space;\frac{x&space;-&space;\bar{x}}{(\sum_{i=1}^N&space;x_i&space;-&space;\bar{x})^2}}" title="\text{SE}_{\hat{\mu}_x}(x) = \hat{\sigma}\sqrt{\frac{1}{n} + \frac{x - \bar{x}}{(\sum_{i=1}^N x_i - \bar{x})^2}} \qquad \text{SE}_{\hat{y}}(x) = \hat{\sigma}\sqrt{1 + \frac{1}{n} + \frac{x - \bar{x}}{(\sum_{i=1}^N x_i - \bar{x})^2}}" /></a>

``\text{SE}_{\hat{\mu}_x}(x) = \hat{\sigma}\sqrt{\frac{1}{n} + \frac{x - \bar{x}}{(\sum_{i=1}^N x_i - \bar{x})^2}}
\qquad 
\text{SE}_{\hat{y}}(x) = \hat{\sigma}\sqrt{1 + \frac{1}{n} + \frac{x - \bar{x}}{(\sum_{i=1}^N x_i - \bar{x})^2}}``


Source: http://www.stat.wisc.edu/courses/st572-larget/Spring2007/handouts03-1.pdf


### Bootstrapping

If you can't find closed form equation for confidence interval, use bootstrapping to estimate it. 

### p-Values
We can interpret the result of a statistical hypothesis test using a p-value. The p-value is the
probability of observing the data, given the null hypothesis is true. A large probability means
that the H0 or default assumption is likely. A small value, such as below 5% (0.05) suggests
that it is not likely and that we can reject H0 in favor of H1, or that something is likely to be
different (e.g. a significant result) (Source: Jason Brownlee)




## Confidence Intervals in Classification Problems:

You have two options to calculate confidence intervals for classification problems:
* Parametric: [Using the standard error of proportion](https://machinelearningmastery.com/confidence-intervals-for-machine-learning/)
     * Another Khan Academy Classic: https://www.youtube.com/watch?v=Br067hrasc8
* Empirical (Non-Parametric): [Using Bootstrap](https://machinelearningmastery.com/calculate-bootstrap-confidence-intervals-machine-learning-results-python/)
