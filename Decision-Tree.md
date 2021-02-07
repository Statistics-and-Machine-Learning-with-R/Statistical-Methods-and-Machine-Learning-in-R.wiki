# DECISION TREE 

# [Click for R-Script](https://github.com/Statistics-and-Machine-Learning-with-R/Statistical-Methods-and-Machine-Learning-in-R/tree/master/Supervised%20Learning/Decision_Tree)

![hunts (1)](https://user-images.githubusercontent.com/57228346/99192673-5de65d80-2774-11eb-949c-57e8d3db31dc.png)

## WHAT IS A DECISION TREE
A decision tree can be used to visually and explicitly represent decisions and decision making. As the name goes, it uses a tree-like model of decisions that have influenced a wide area of machine learning, covering both classification and regression.

## Hunt's Algorithm for Decision Tree Induction
![Hunt](https://user-images.githubusercontent.com/57228346/99194138-e3224000-277d-11eb-9481-b0e9acf0fb27.png)

* If Dt contains records that belong the same class yt, then t is a leaf node labeled as yt. <Br/>
* If Dt is an empty set, then t is a leaf node labeled by the default class, yd. <Br/>
* If Dt contains records that belong to more than one class, use an attribute test to split the data into smaller subsets.

## SPLITTING CRITERIA
* **GINI IMPURITY** <Br/>
Gini impurity is a measure of how often a randomly chosen element from the set would be incorrectly labeled if it was randomly labeled according to the distribution of labels in the subset.

* **ENTROPY** <Br/>
Entropy is the measure of randomness in the universe of discourse.

Source: https://en.wikipedia.org/wiki/Decision_tree_learning


## OVERFITTING IN DECISION TREES
![Picture3](https://user-images.githubusercontent.com/41183556/98466486-1be77580-21d0-11eb-87d6-879b0d1e66c4.png)

Source: https://www.semanticscholar.org/paper/Image-Classification-and-Text-Extraction-using-Deepa-Lalwani/6a4095ad8df6bbcc5cdf8f586ca2b420381df5ce

* Generally Data is split into Training data and Testing data for model training. <Br/>
* Model is trained on Training Data and later on, its accuracy is calculated on the basis of Results taken using Testing Dataset. <Br/>
* While training the model a very common complication occurs that is called OVER-fitting. <Br/>
* Basically, overfitting refers to a model which has learned the training data so well, that it fails to work accurately on Validation Set. <Br/>
* In actuality, the model learns the noise and details of training data, hence, it negatively impacts the performance of the model on new (test) data. <Br/>

## TREE PRUNING
* A Decision Tree is Pruned to reduce overfitting and attain better results. <Br/>
* Pruning reduces the size of decision trees by removing parts of the tree that do not provide power to classify instances.<Br/>
* At each stage of splitting the tree, we check the cross-validation error. If the error does not decrease significantly enough then we stop.

# [Click for R-Script](https://github.com/Statistics-and-Machine-Learning-with-R/Statistical-Methods-and-Machine-Learning-in-R/tree/master/Supervised%20Learning)
