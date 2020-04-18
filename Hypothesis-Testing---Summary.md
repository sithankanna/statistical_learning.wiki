```python3
import statsmodels.api as sm
import numpy as np
import pandas as pd
```

### One Population Proportion
```python3
n = 1018
pnull = .52
phat = .56
```

`sm.stats.proportions_ztest(phat * n, n, pnull, alternative='larger')`

### Difference in Population Proportions
```python3
n1 = 247
p1 = .37
n2 = 308
p2 = .39

population1 = np.random.binomial(1, p1, n1)
population2 = np.random.binomial(1, p2, n2)
```
`sm.stats.ttest_ind(population1, population2)`



### One Population Mean
`sm.stats.ztest(df["CWDistance"], value = 80, alternative = "larger")`



### Difference in Population Means
`sm.stats.ztest(females["BMXBMI"].dropna(), male["BMXBMI"].dropna())`