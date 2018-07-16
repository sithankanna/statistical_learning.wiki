

1. Validation errors can have a high variance since you only have 2 splits (training vs testing). If training set is large, the model will have lower variance but the testing set will have a large variance. Vice versa. 

2. Leave one out cross-validation allows training set ~ full data set while testing every point. However, since the training set is almost identical in all the folds, the error across the N-1 folds are highly correlated, therefore the CV-error has high variance. 

3. SE for cross validation error can be used to estimate the confidence in the cross-validation error.