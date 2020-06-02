# Handle Tidy Data

## What is Tidy Data?

A data set is called tidy when:
* Each column represents a variable, and
* Each row represents an observation

The opposite of tidy data is messy data, which corresponds to any other arrangement of the data.

![Tidy Data](https://user-images.githubusercontent.com/57228346/83544807-c1e6d380-a4fe-11ea-95be-fc6ff1d88d89.png)


## Package to Manipulate Tidy-Data? (Tidyr)

Organize (or reshape) your data in order to make the analysis easier. This process is called tidying your data. 
* gather(): gather (collapse) columns into rows
* spread(): spread rows into columns.
* separate(): separate one column into multiple
* unite(): unite multiple columns into one

<img width="500" alt="Screenshot 2020-04-14 at 2 28 22 PM" src="https://user-images.githubusercontent.com/57228346/83545150-19853f00-a4ff-11ea-827b-bc0d491d3911.png">


## Implementing tidyr

**Installing** :
install.packages("tidyr")

**Loading** :
library("tidyr")

**Load-Dataset** :
my-data <- USArrests[c(1, 10, 20, 30),  ]    # [c(1,10,20,30), ] means specific rows and all columns

![tidyr data 1](https://user-images.githubusercontent.com/57228346/83545902-2eae9d80-a500-11ea-8a24-0b479db336cc.png)

