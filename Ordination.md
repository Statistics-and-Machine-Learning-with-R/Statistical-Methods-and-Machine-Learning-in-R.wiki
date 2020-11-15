# Ordination
Ordination is a collective term for multivariate techniques that summarize a multidimensional dataset in such a way that when it is projected onto a low-dimensional space, any intrinsic pattern the data may possess becomes apparent upon visual inspection.

![Ordination](https://user-images.githubusercontent.com/57228346/98506510-f738df80-225b-11eb-992e-e207d6dff341.PNG)

### Why is it necessary?
* It is impossible to visualize multiple dimensions simultaneously
* Saves time, in contrast to a separate univariate analysis
* Other than being a “dimension reduction technique”, by focusing on ‘important dimensions’, we avoid interpreting (and misinterpreting) noise. Thus, ordination is also a ‘noise reduction technique’

## Principal Component Analysis (PCA)
Principal Component Analysis, or PCA, is a dimensionality-reduction method that is often used to reduce the dimensionality of large data sets while preserving as much information as possible. PCA is used in exploratory data analysis and for making predictive models.

![PCA steps](https://user-images.githubusercontent.com/57228346/98507578-281a1400-225e-11eb-97e3-a2ca2d29503a.PNG)

### Characteristics
* "Easy to implement" tool for exploratory data analysis & for making predictive models
* Convenient visualization of high-dimensional data
* Highly affected by outliers in data
* Favours strong correlations

### Steps
![PCA steps 1](https://user-images.githubusercontent.com/57228346/98507792-9a8af400-225e-11eb-8f9a-6ff03be93283.PNG)

## Principal Coordinate Analysis (PCoA)
Principal Coordinate Analysis, or PCoA, is a method to explore and to visualize similarities or dissimilarities of data. It starts with a similarity matrix or dissimilarity matrix (= distance matrix) and assigns for each item a location in a low-dimensional space. 

![PCA steps](https://user-images.githubusercontent.com/57228346/98507578-281a1400-225e-11eb-97e3-a2ca2d29503a.PNG)

### Characteristics
* can handle wide range of data
* convenient visualization of high-dimensional data
* values of the objects along a PCoA axis of interest may be correlated

## PCA vs PCoA
![PCA vs PCoA](https://user-images.githubusercontent.com/57228346/98530968-ef8b3200-227f-11eb-80c5-6004a89ca48c.png)

Source: https://www.youtube.com/watch?v=HMOI_lkzW08&t=1s&ab_channel=StatQuestwithJoshStarmer

## Interpreting Principal Components
![PCA](https://user-images.githubusercontent.com/57228346/99188771-fcb38f80-275d-11eb-9507-c2eab487dc89.png)

* There is a Principal Component/Coordinate for each dimension
* If we have “n” variables, we would have “n” Principal Components/Coordinates
    * PC1/PCo1/Dim1 would span the direction of most variation
    * PCo2/PCo2/Dim2 would span in the direction of 2nd most variation
    * .
    * .
    * PC”n”/PCoA”n” would span in the direction of “n”th most variation
* Each axis has an eigenvalue whose magnitude indicates the amount of variation captured in that axis


## Non-metric MultiDimensional Scaling (NMDS)

* Non-Metric Multidimensional Scaling is fundamentally different than PCA, CA; more robust:  produces an ordination based on a distance or dissimilarity matrix.
* Ordination based on ranks rather than distance rather than object A being 2.1 units distant from object B and 4.4 units distant from object C, object C is the "first" most distant from object A while object C is the "second" most distant.
* Avoids assumption of linear relationships among variables

### Stress 
NMDS Maximizes rank-order correlation between distance measures and distance in ordination space. Points are  iteratively moved to minimize "stress". Stress is a measure of the mismatch between the two kinds of distance.

### Interpreting NMDS plots
![Interpreting NMDS Plot](https://user-images.githubusercontent.com/57228346/98532857-88bb4800-2282-11eb-8e1a-30d582c2f706.png)

## Shepard Diagram
![NMDS Shepard Diagram](https://user-images.githubusercontent.com/57228346/98532007-683ebe00-2281-11eb-9fa8-bcbb9b7f346b.png)
![NMDS Shepard Diagram 1](https://user-images.githubusercontent.com/57228346/98532017-6b39ae80-2281-11eb-94a6-7d488e50f797.png)

## Scree Plot (For PCA, PCoA or NMDS) 
![NMDS Scree Plot](https://user-images.githubusercontent.com/57228346/98532409-f024c800-2281-11eb-808c-bee63bcdb9c6.png)


