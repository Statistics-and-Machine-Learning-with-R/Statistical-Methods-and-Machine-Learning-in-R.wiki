## What is T-Test:  

![independent-samples-t-test_orig](https://user-images.githubusercontent.com/57228346/81626814-0cdc6200-93fd-11ea-9163-e9a379a2dfcd.jpg)

<p align="justify">
A t-test is a statistical hypothesis check which checks if two means/averages (of two groups) are reliably different from each other

### Why not just MEAN:
* Looking at mean may show a difference but we cannot be sure if it is reliable difference.
* For example: If two person(you and me) flip the coin 100 times and you gets more heads,<br/> does that mean in future you will again get more head? NO, because its just a chance

<br>
<p align="left"> <img width="600" alt="Screenshot 2020-04-14 at 6 17 51 PM" src="https://user-images.githubusercontent.com/49519053/79248743-86c01080-7e7c-11ea-827d-07460c07bb48.png"> </p>


<br>

* So, here comes the difference between **Descriptive Stat.** and **Inferential Stat**


| Descriptive Statistics | Inferential Statistics |
| :-------: | :-------: |
| It is stat, such as mean, it describes data but does not goes beyond that. | It is stat, such as **t-test**, that allow us to make inferences beyond our data.  |

<br>

## Example for T-test:
* The working of t-test can be understand by a test.
* Let's test a cholesterol control pill on two groups <br/> but in a way that half of them get the drug and rest half get the inactive drug.

<br>
 
<p align="left"> 
<img width="500" alt="Screenshot 2020-04-14 at 6 36 19 PM" src="https://user-images.githubusercontent.com/49519053/79250629-3e562200-7e7f-11ea-990e-31c69e55da2c.png">. 

* So, the mean cholesterol of both group is different. But Is the <br/> difference reliable? Is the drug working or not? There we can check by **T-test** analysis.

<br>

<p align="left"> <img width="400" alt="Screenshot 2020-04-14 at 6 54 21 PM" src="https://user-images.githubusercontent.com/49519053/79252171-7cecdc00-7e81-11ea-8dae-25492136f0de.png">. 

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
1. Results can only be applied to population that resembles the sample.<br/> e.g. Cholesterol drug test was conducted for adults, So i can not be true for children. 

2. Sample and Population should be roughly normal in distribution.

3. Each group should have same number of data points. Otherwise there will be inaccurate results.

4. All data should be independent.

<br>

## Overcoming T-Test:
* Non-parametric tests like **Mann-Whitney U-test**.
* It performs the same job as t-test, but it can work with normal distribution and ordered level data.

<br>

</p>


 
 





