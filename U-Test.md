## Why U-Test over [T-Test](https://github.com/Rizvix0/DE_Project_MetaProtStat/wiki/T-Test) : 

# [Click for R-Script](https://github.com/Statistics-and-Machine-Learning-with-R/Statistical-Methods-and-Machine-Learning-in-R/tree/master/Significant%20Difference%20Tests/T_test%20%26%20Mann-Whitney-U_test)


![u-test 1](https://user-images.githubusercontent.com/49519053/99196766-bde9fd80-278e-11eb-8c93-2a829a665271.png)
<p align="justify"> The two-sample t-test is one of the most used statistical procedures. Its purpose is to test the hypothesis that the means of two groups are the same. The test assumes that the variable in question is normally distributed in two groups. When this assumption is in doubt, the non-parametric Wilcoxon-Mann-Whitney (or rank-sum ) test is sometimes suggested as an alternative to the t-test (e.g. the Wikipedia page on the t-test), which doesn't rely on distributional assumptions. 

<br>
U-Test is to be used as an alternative to the two-sample t-test (for example because the normality assumption made by the latter is in doubt), it would seem a reasonable requirement that it ought to be testing the same 'thing'. What null and alternative hypotheses is U-Test testing? Although papers or books may present a single set of hypotheses, it turns out the WMW test is valid under a range of different sets of possible null and alternative hypotheses. But the commonly stated hypotheses are that the distributions in the two groups are the same (null) vs that the probability that a random observation from group 1 exceeds a random observation from group 2 differs from 0.5 (under the null this probability is 0.5).
</p>

## Functionality:

* It is non-parametric test equivalent of independent T-Test
* Unlike t-test, this test compares independent groups/samples by rank test. 
* Let's take a sample data of two groups 'Sales' person and 'Manager' person <br> (Figure-1) and categorize them in ranks based on their salary{in contrast to t-test number of data-points in groups are not equal}.
* And order them with respect to their ranks (Figure-2).

<br>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 'Figure-1' &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  'Figure-2'

<p align="center">
<img width="300" alt="Screenshot 2020-04-19 at 12 43 18 PM" src="https://user-images.githubusercontent.com/49519053/79685870-3958f000-823c-11ea-9b01-61a55e5efe64.png">
&nbsp; &nbsp; &nbsp; 


<img width="300" alt="Screenshot 2020-04-19 at 12 47 06 PM" src="https://user-images.githubusercontent.com/49519053/79685883-52fa3780-823c-11ea-8c75-f3606c6ff74c.png">
</p>

<br>

* U-Statistics is applied to this data to check the comparison of two groups with respect to their salaries in terms of rank.
  * Where U-stat states, Degree of overlap in ranks between the two groups.
  * Bigger U-value gives a bigger overlap between groups and vice versa.

<br>

![u-test2](https://user-images.githubusercontent.com/49519053/99196517-19b38700-278d-11eb-855a-8b3322f04ff8.png)

<br>
## Calculation of U: 

* We calculate 'sum of ranks' and 'mean rank' according to the position of the person (Figure-4).
* And underline the group with less value of 'sum of ranks', in this case, it is 'Sales'
* Now for each data point in that group, add up how many data-points in that group are smaller in rank.
* To understand the last point there are 3 different figures. Where first is with data used for this statement the other two are for general understanding.


<br>
<br>
<p align="center">

<img width="200" alt="Screenshot 2020-04-19 at 1 14 23 PM" src="https://user-images.githubusercontent.com/49519053/79686380-352ed180-8240-11ea-9630-6a05d293df18.png"> 

<img width="200" alt="Screenshot 2020-04-19 at 1 14 45 PM" src="https://user-images.githubusercontent.com/49519053/79686383-3a8c1c00-8240-11ea-947a-5863b18aa0c6.png">

<img width="200" alt="Screenshot 2020-04-19 at 1 15 05 PM" src="https://user-images.githubusercontent.com/49519053/79686404-6909f700-8240-11ea-9990-7845f03b8baf.png"> 
 </p>
  <br>
<br>

 * Now compare U-value with corresponding P-value{from U distribution table}. 
 * Where n1 and n2 are the number of data-points in group-1 and group-2. 
 * So, n1= 4 and n2 = 3 for Sales and Manager group respectively.
 * We are taking alpha= .05 and it is pre determined significance level.
<br>
<img width="900" alt="Screenshot 2020-04-19 at 1 32 29 PM" src="https://user-images.githubusercontent.com/49519053/79686649-47117400-8242-11ea-9d45-12f3d33af1b4.png">. 

<br>
<br>

* For n1 and n2, corresponding critical value is 0 (zero).
* And for U=1 and alpha = .05 we find that <br> p>.05; n.s (there is no significant difference between two groups.


<br>

# [Click for R-Script](https://github.com/Statistics-and-Machine-Learning-with-R/Statistical-Methods-and-Machine-Learning-in-R/tree/master/Significant%20Difference%20Tests/T_test%20%26%20Mann-Whitney-U_test)

