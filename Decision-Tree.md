# DECISION TREE 
![Picture1](https://user-images.githubusercontent.com/41183556/98440730-b6758500-20fa-11eb-80c5-19d70d818528.png)

## WHAT IS A DECISION TREE
A decision tree can be used to visually and explicitly represent decisions and decision making. As the name goes, it uses a tree-like model of decisions that have influenced a wide area of machine learning, covering both classification and regression.

## Hunt's Algorithm for Decision Tree Induction
![Picture2](https://user-images.githubusercontent.com/41183556/98440815-3bf93500-20fb-11eb-8979-2a29d968b894.png)

* If Dt contains records that belong the same class yt, then t is a leaf node labeled as yt. <Br/>
* If Dt is an empty set, then t is a leaf node labeled by the default class, yd. <Br/>
* If Dt contains records that belong to more than one class, use an attribute test to split the data into smaller subsets.

## SPLITTING CRITERIA
* **GINI IMPURITY** <Br/>
Gini impurity is a measure of how often a randomly chosen element from the set would be incorrectly labeled if it was randomly labeled according to the distribution of labels in the subset.

* **ENTROPY** <Br/>
Entropy is the measure of randomness in the universe of discourse.

## OVERFITTING IN DECISION TREES
![Picture3](https://user-images.githubusercontent.com/41183556/98466486-1be77580-21d0-11eb-87d6-879b0d1e66c4.png)

* Generally Data is split into Training data and Testing data for model training. <Br/>
* Model is trained on Training Data and later on, its accuracy is calculated on the basis of Results taken using Testing Dataset. <Br/>
* While training the model a very common complication occurs that is called OVER-fitting. <Br/>
* Basically, overfitting refers to a model which has learned the training data so well, that it fails to work accurately on Validation Set. <Br/>
* In actuality, the model learns the noise and details of training data, hence, it negatively impacts the performance of the model on new (test) data. <Br/>

## TREE PRUNING
* A Decision Tree is Pruned to reduce overfitting and attain better results. <Br/>
* Pruning reduces the size of decision trees by removing parts of the tree that do not provide power to classify instances.<Br/>
* At each stage of splitting the tree, we check the cross-validation error. If the error does not decrease significantly enough then we stop.

## REFERENCES
* https://en.wikipedia.org/wiki/Decision_tree_learning