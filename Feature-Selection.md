## Best Subset vs Forward Selection
* Best Subset: Choose best predictors across all different combination of predictors/features
* Forward Selection: Successively add one feature after the other to see if the error decreases. 

* Best Subset will give the same model as Forward selection if the features are uncorrelated. Otherwise Forward selection will typically have a  higher error (except for p=1 and p=p-all the features). 