# Analysis of Similarities

![ANOSIM](https://user-images.githubusercontent.com/57228346/80886521-258e9e80-8cbe-11ea-812e-71b4dd6cbd5e.jpg)

ANOSIM tests whether distances between groups are greater than within groups. Given a matrix of rank dissimilarities between a set of samples, each solely belong to one treatment group, the ANOSIM tests whether we can reject the null hypothesis that the similarity between groups is greater than or equal to the similarity within the groups.


The ANOSIM test is similar to an ANOVA hypothesis test, but it uses a dissimilarity matrix as input instead of raw data. It is also non-parametric, meaning it doesn’t assume much about your data (like normal distribution etc), so it’s a good bet for often-skewed microbial abundance data.

<br>

![Anosim](https://user-images.githubusercontent.com/57228346/81042622-d2c90880-8eb0-11ea-8f59-e79a0d820f71.png)

<br>

