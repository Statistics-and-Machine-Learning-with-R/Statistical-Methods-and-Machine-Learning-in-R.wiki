# [Click for R-Script](https://github.com/Statistics-and-Machine-Learning-with-R/Statistical-Methods-and-Machine-Learning-in-R/blob/master/Understand_R_Basics/Normalization%20%26%20Test%20for%20Normality.R)

# Theory:

<p align= "justify">

### Elimination of Units of Measurement for Easier Comparison of Data from Different Places

## Why do we do it?

### In Machine Learning, NORMALIZATION is only required when features have widely varying ranges 



<img width="600" alt="Screenshot 2020-11-13 at 4 43 37 PM" src="https://user-images.githubusercontent.com/49519053/99090856-681b2700-25cf-11eb-918a-9363ff5d28bb.png">





* Certain machine learning algorithms (such as SVM and KNN) are more sensitive to the scale of data than others since the distance between the data points is very important.

* In order to avoid this problem we bring the dataset to a common scale while keeping the distributions of variables the same. This is often referred to as min-max scaling.

  * Suppose we are working with the dataset which has 2 variables: height and weight, where height is measured in inches and weight is measured in pounds.
  * Even prior to running any numbers, you realize that the range for weight will have larger values than the range for height.
  * In our daily life we would think that the range for height can be somewhere between 65 and 75 inches (my assumption), while the range for weight can be somewhere between 120 and 220 pounds (also my assumption).


## Methods: 

* Standardization: Transforming data into a z-score or t-score i.e. transform data to have a mean of 0 and standard deviation of 1 
<br/>
<img width="400" alt="Screenshot 2020-11-13 at 4 49 20 PM" src="https://user-images.githubusercontent.com/49519053/99091940-d3192d80-25d0-11eb-9be8-bf8431a5b97b.png">
<br/> 
<br/> 
* Feature Scaling: Rescaling data to have values between 0 & 1.
<br/>
<img width="400" alt="Screenshot 2020-11-13 at 4 50 56 PM" src="https://user-images.githubusercontent.com/49519053/99091950-d6141e00-25d0-11eb-9c91-e77c1b816511.png">
<br/>
<br/> 
* Normalizing Moments: using the formula μ/σ.
<br/>
<img width="400" alt="Screenshot 2020-11-13 at 4 53 22 PM" src="https://user-images.githubusercontent.com/49519053/99091954-d7454b00-25d0-11eb-91f4-d415ce50fd53.png">
<br/>
<br/>
 
## Basic Implementation

## Implementation: 

Below are the steps we are going to take to make sure we do learn how to normalize data in R:

* Loading sample dataset: cars
* Creating a function to normalize data in R
* Normalize data in R
* Visualization of normalized data in R

### Part 1. Loading sample dataset: cars:

* The dataset I will use in this article is the data on the speed of cars and the distances they took to stop.
* It contains 50 observations on speed (mph) and distance (ft).
* This dataset is built into R so we don’t need to import it from any external source rather than just “call” it into our environment.
* I will store it as “mydata”: 
`mydata<-cars`
* Now you can take a look at the dataset and the variables it contains: `View(mydata)`

### Part 2. Creating a function to normalize data in R:

As I mentioned earlier, what we are going to do is rescale the data points for the 2 variables (speed and distance) to be between 0 and 1 (0 ≤ x ≤ 1).

What we need to do now is to create a function in R that will normalize the data according to the following formula:
<p align="center">
<img width="300" alt="Screenshot 2020-04-19 at 7 54 06 PM" src="https://user-images.githubusercontent.com/49519053/79695521-99b95300-8277-11ea-9a3d-87704417f04b.png"> </p>
 <br>

* Running this formula through the data in the column does the following: it takes every observation one by one, the subtracts the smallest value from the data. Then this difference is divided by the difference between the largest data point and the smallest data point, which in turn scales it to a range [0;1].

* Logically, the rescaled value of the smallest data point will be 0 and the rescaled value of the largest data point will be 1.

* Now, let's code this process out!

* I believe there are packages that have this command built-in by now, but when I was working on my first algorithm, I made my own function for it due to time constraints.

* Let's call our function `normalize()`.

`normalize <- function(x) {
return ((x - min(x)) / (max(x) - min(x)))
}`

* The above command will do exactly what I described with the formula. 

### Part 3. Normalize data in R: 

* I would prefer to create new columns in the same data frame with the normalized data for each of the variables.

* Let's call the new columns "speed_norm" and "dist_norm".

* The function will run through each row of the column we set it to work on and convert each data point to a normalized data point.

* The code for each of the columns is the following: <br>
`mydata$speed_norm<-normalize(mydata$speed)
mydata$dist_norm<-normalize(mydata$dist)`

* We have just created two new columns with normalized data for "speed" and "dist" variables.

* Take a look at your dataset now: <br>
`View(mydata)`

### Part 4. Visualization of normalized data in R:

* The difference can be found between normalized and un-normalized data by plotting them.
* Plot a Scatter graph between "speed and dist" & "speed_norm and dist_norm"
* The output result would be something like this: 

<img width="400" alt="Screenshot 2020-04-19 at 8 08 20 PM" src="https://user-images.githubusercontent.com/49519053/79695892-9e7f0680-8279-11ea-864c-8713c097f96b.png">

<img width="400" alt="Screenshot 2020-04-19 at 8 08 46 PM" src="https://user-images.githubusercontent.com/49519053/79695908-bce50200-8279-11ea-9032-9d0c10a9b870.png">



### The process of Normalization does not change the distribution of a variable as we can see above. It just scales the dataset and shifts the position on the coordinate axes


</p>