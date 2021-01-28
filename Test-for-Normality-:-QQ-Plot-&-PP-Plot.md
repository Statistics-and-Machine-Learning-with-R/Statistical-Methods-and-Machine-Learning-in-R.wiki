# [Click for R-Script for PP-Plot](https://github.com/Statistics-and-Machine-Learning-with-R/Statistical-Methods-and-Machine-Learning-in-R/blob/master/Significant%20Difference%20Tests/PP%20Plot.R)

# [Click for R-Script for QQ-Plot](https://github.com/Statistics-and-Machine-Learning-with-R/Statistical-Methods-and-Machine-Learning-in-R/blob/master/Understand_R_Basics/QQ%20Plot.R)

# [Click for R-Script for Shapiro-Wilks-Test](https://github.com/Statistics-and-Machine-Learning-with-R/Statistical-Methods-and-Machine-Learning-in-R/blob/master/Understand_R_Basics/Normalization%20%26%20Test%20for%20Normality.R)


## QQ Plot

![qq plot](https://user-images.githubusercontent.com/57228346/101380783-3c314f80-38b6-11eb-95b3-699b6c566857.png)

**The line does not pass closely from all the points. 2 points are fairly distant. This shows that the distribution is not normally distributed**

Q-Q Plot,  (Quantile-Quantile Plot), is a is a probability plot, which is a graphical method for comparing two probability distributions by plotting their quantiles against each other.  If both sets of quantiles came from the same distribution, we should see the points forming a line that's roughly straight

## PP Plot

![pp plot](https://user-images.githubusercontent.com/57228346/101383139-0c377b80-38b9-11eb-9f1f-af2208764a6e.jpg)

 P-P (probability–probability) plot is a visualization that plots CDFs of the two distributions (empirical and theoretical) against each other.

* P-P plots are well suited to compare regions of high probability density (centre of distribution) because in these regions the empirical and theoretical CDFs change more rapidly than in regions of low probability density.
* P-P plots can be used to visually evaluate the skewness of a distribution.

_Source : https://towardsdatascience.com/explaining-probability-plots-9e5c5d304703_

## Shapiro-Wilk Test

The Shapiro-Wilk test examines if a variable is normally distributed in some population.

![SHapiro Test code#](https://user-images.githubusercontent.com/57228346/101418224-a0bbd100-38ed-11eb-99f2-a7602b4f42ef.png)

**Shapiro-Wilk Test Result in R**
* If W is very small then distribution is probably not normal
* p-value > 0.05 implies that the distribution of the data are not significantly different from normal distribution. 