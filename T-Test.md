## What is T-Test 

## [Click for R-Script](https://github.com/Statistics-and-Machine-Learning-with-R/Statistical-Methods-and-Machine-Learning-in-R/tree/master/Significant%20Difference%20Tests/T_test%20%26%20Mann-Whitney-U_test):  

![t-test](https://user-images.githubusercontent.com/49519053/99195497-6c3d7500-2786-11eb-8058-4a133f796f96.png)


<p align="justify">
A t-test is a statistical hypothesis check which checks if two means/averages (of two groups) are reliably different from each other

### Why not just MEAN:
* Looking at mean may show a difference but we cannot be sure if it is a reliable difference.
* For example: If two-person(you and me) flip the coin 100 times and you get more heads,<br/> does that mean in the future you will again get more head? NO, because it's just a chance

<br>


![t-test2](https://user-images.githubusercontent.com/49519053/99196010-d6a3e480-2789-11eb-9d30-bd6d03263784.png)

<br>

* So, here comes the difference between **Descriptive Stat.** and **Inferential Stat**


| Descriptive Statistics | Inferential Statistics |
| :-------: | :-------: |
| It is a stat, such as mean, it describes data but does not goes beyond that. | It is a stat, such as **t-test**, that allows us to make inferences beyond our data.  |

<br>

## Example for T-test:
* The working of t-test can be understood by a test.
* Let's test a cholesterol control pill on two groups <br/> but in a way that half of them get the drug and rest half get the inactive drug.

<br>
 
<p align="left"> 

![t-test3](https://user-images.githubusercontent.com/49519053/99196228-626a4080-278b-11eb-9b0a-f7b7cc16cf70.png)



* So, the mean cholesterol of both groups is different. But Is the <br/> difference reliable? Is the drug working or not? There we can check by **T-test** analysis.

<br>


* Where difference between groups is 2 and difference with-in groups is 6 <br/> So, t=> 2/6 = 0.3 
* To, check the reliability of test *p-value* is used. Whereas, p-value tells <br/>that there is a real difference between two groups or its just a fluke.
* Usually if p-value is less the 0.05 (means 5%) or less <br/> then hen the effect is real otherwise not.
* But do not forget p-value depends upon Sample size. Bigger the sample size better the accuracy.

<br>

## Types of T-Tests:

 **Usually there are three main types of t-test**
1. Independent sample test.
2. Paired sample test(dependent sample test).
3. One sample test

<br>

| Independent sample test | Paired sample test | One sample test |
| :------: | :------: | :------: |
| Tests the mean of two different groups | Tests the mean of one group twice | Tests the mean of one group against a set mean|
| e.g. Testing the average quality of two different batches of beer | e.g. Testing balance of people before and after drinking alcohol | e.g. Testing IQ of group of people against a standard value 100

<br>

## Limitations in T-test:
1. Results can only be applied to a population that resembles the sample.<br/> e.g. Cholesterol drug test was conducted for adults, So i can not be true for children. 

2. Sample and Population should be roughly normal in distribution.

3. Each group should have the same numbers of data points. Otherwise, there will be inaccurate results.

4. All data should be independent.

<br>

## Overcoming T-Test:
* Non-parametric tests like **Mann-Whitney U-test**.
* It performs the same job as t-test, but it can work with normal distribution and ordered level data.

<br>

</p>

# [Click for R-Script](https://github.com/Statistics-and-Machine-Learning-with-R/Statistical-Methods-and-Machine-Learning-in-R/tree/master/Significant%20Difference%20Tests/T_test%20%26%20Mann-Whitney-U_test)

 
 





