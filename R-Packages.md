# R Packages


* Many useful R functions come in packages
* They increase the power of R by improving existing base R functionalities
* They bundle together code, data, documentation, and tests
* There are thousands of packages available on the Comprehensive R Archive Network, or CRAN
* Commonly used R Packages are:  **dplyr, tidyr, ggplot2, shiny** etc.

<br>

## Installing R Packages

To install an R Package, type the following in the command line

![R package 1](https://user-images.githubusercontent.com/57228346/83496554-8ece2100-a4b9-11ea-9475-f8ab90a95e1f.png)

After it is installed, you can make its contents available by running:

![R package 2](https://user-images.githubusercontent.com/57228346/83496934-1025b380-a4ba-11ea-90c9-406ce0507e52.png)

You can also get help on them by   

 **help(package =“<the package’s name>”)**


# Example: tidyr

# [Click for RScript](https://github.com/Statistics-and-Machine-Learning-with-R/Statistical-Methods-and-Machine-Learning-in-R/blob/master/Understand_R_Packages/tidyr.R)

## What is Tidy Data?

A data set is called tidy when:
* Each column represents a variable, and
* Each row represents an observation

The opposite of tidy data is messy data, which corresponds to any other arrangement of the data.

<img width="270" alt="Screenshot 2020-11-13 at 4 20 56 PM" src="https://user-images.githubusercontent.com/49519053/99089207-491b9580-25cd-11eb-9211-ae7578b6b60f.png">
<img width="270" alt="Screenshot 2020-11-13 at 4 23 33 PM" src="https://user-images.githubusercontent.com/49519053/99089218-4b7def80-25cd-11eb-916a-86784fb8f93e.png">
<img width="270" alt="Screenshot 2020-11-13 at 4 28 01 PM" src="https://user-images.githubusercontent.com/49519053/99089221-4caf1c80-25cd-11eb-8b03-ca2052dc0488.png">

<br>

## Package to Manipulate Tidy-Data: tidyr()

Organize (or reshape) your data in order to make the analysis easier. This process is called tidying your data. 
* **gather()**: gather (collapse) columns into rows
* **spread()**: spread rows into columns.
* **separate()**: separate one column into multiple
* **unite()**: unite multiple columns into one

## Example of tidyr functions

Let us consider the following dataset

![Dataset](https://user-images.githubusercontent.com/57228346/99119125-0b346680-25f9-11eb-96af-e184aca4b91a.PNG)

### gather()
![Gather](https://user-images.githubusercontent.com/57228346/99119198-22735400-25f9-11eb-9a82-ccdd5183eb0a.PNG)

### spread() : reversing the gather() function
![Spread](https://user-images.githubusercontent.com/57228346/99119294-4afb4e00-25f9-11eb-9d36-c843ddefd6d5.PNG)

### unite()
![Unite](https://user-images.githubusercontent.com/57228346/99119347-5c445a80-25f9-11eb-9095-58af739e91bf.PNG)

### separate() : reversing the unite() function
![Separate](https://user-images.githubusercontent.com/57228346/99119480-957cca80-25f9-11eb-8106-e60a81e3c631.PNG)

<br>


## Implementing tidyr()

* **Installing** :
install.packages("tidyr")

* **Loading** :
library("tidyr")

* **Load-Dataset** :
my-data <- USArrests[c(1, 10, 20, 30),  ]    # [c(1,10,20,30), ] means specific rows and all columns

<img width="400" alt="Screenshot 2020-04-14 at 2 28 22 PM" src="https://user-images.githubusercontent.com/57228346/83545902-2eae9d80-a500-11ea-8a24-0b479db336cc.png">

***

* **Row names are states, so let’s use the function cbind() to add a column named “state”** 
* **In the data. This will make the data tidy and the analysis easier.**

My_data <- cbind(state = rownames(my_data), my_data)

my_data

<img width="400" alt="Screenshot 2020-04-14 at 2 28 22 PM" src="https://user-images.githubusercontent.com/57228346/83546809-8ef20f00-a501-11ea-9076-f977d2c58b21.png">


***

## gather() : collapse columns into rows [Replacement of MELT(reshape2)]

**Simplified format:**

		            gather(data, key, value, ...)

                        data: A data frame
                        key: Names of key
                        value: Value columns to create in output
                        …: Specification of columns to gather. 
                        Allowed values are: variable names

* if you want to select all variables between a and e, use a:e
* if you want to exclude a column name y use -y
* for more options, see: dplyr::select()

<br>

## spread() : spread two columns into multiple columns [Replacement of CAST(reshape2)]

### Features:
* The function spread() does the reverse of gather(). 
* It takes two columns (key and value) and  Spreads into multiple columns. It produces a “wide” data format from a “long” one.

**Simplified format:**

		              spread(data, key, value, ...)

                          data: A data frame
                          key: The (unquoted) name of the column whose values will be used as column headings
                          value: The (unquoted) names of the column whose values will populate the cells
                          …: Specification of columns to gather. 
                          Allowed values are: variable names

<br>


## unite() : The function unite() takes multiple columns and paste them together into one.


**Simplified format:**

                          unite(data, col, ..., sep = "_")
  
                          data: A data frame
                          col: The new (unquoted) name of column to add.
                          sep: Separator to use between values
                          …: Specification of columns to gather. 
                          Allowed values are: variable names

<br>

## separate() : separate one column into multiple : The function sperate() is the reverse of unite(). It takes values inside a single character column and separates them into multiple columns.   


**Simplified format:**

                separate(data, col, into, sep = "_")
    
                data: A data frame
                col: Unquoted column names
                into: Character vector specifying the names of new variables to be created.
                sep: Separator between columns:
