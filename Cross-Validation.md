

1. Validation errors can have a high variance since you only have 2 splits (training vs testing). If training set is large, the model will have lower variance but the testing set will have a large variance. Vice versa. 

2. Leave one out cross-validation allows training set ~ full data set while testing every point. However, since the training set is almost identical in all the folds, the error across the N-1 folds are highly correlated, therefore the CV-error has high variance. 

3. SE for cross validation error can be used to estimate the confidence in the cross-validation error.

Ways you can snoop:

1. Doing the z-score (mean, variance) of the full data-set before doing training/testing split
2. Starting  with the full data-set to do variable selection first, then using cross-validation to optmise model with the variables chosen from the combined training and testing error.

Using the full data set to choose the best variables means that we do not pay as much price as we should for overfitting (since we are fitting to the test and training set simultaneously). This will lead us to underestimate test error for every model size, but the bias is worst for the most complex models. Therefore, we are likely to choose a model that is more complex than the optimal model.

 ## Bootstrapping
A way to approximate having a population. 
For bootstrapping with replacement, a sample can appear multiple times. 


Question
One way of carrying out the bootstrap is to average equally over all possible bootstrap samples from the original data set (where two bootstrap data sets are different if they have the same data points but in different order). Unlike the usual implementation of the bootstrap, this method has the advantage of not introducing extra noise due to resampling randomly. (You can use "^" to denote power, as in "n^2")

To carry out this implementation on a data set with n data points, how many bootstrap data sets would we need to average over?

Completely removing the bootstrap resampling noise is usually not worth incurring the extreme computational cost. If B is large, but still less than n^n, random resampling gives a good Monte Carlo estimate of the idealized bootstrap estimate for all n^n data sets.

* Bootstrap samples need to IID (or uncorrelated)
* For time-series, use block bootstraps since the data points are correlated. 
 

[To Read]
https://sebastianraschka.com/blog/2018/model-evaluation-selection-part4.html
