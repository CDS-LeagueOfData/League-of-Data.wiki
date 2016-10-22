## Random Forest (Amber)
### Description
Random Forest is an ensemble learning method which creates numerous decision trees and aggregates their results. The rationale behind using this method is that combining different models improves the accuracy of our predictions. 

### Decision Trees/Regression Trees
Each tree is created by taking a random subset of samples (game files). At each node of the tree, a random subset of variables (kills, deaths,...) is chosen. Then the tree is split into branches based on the variable that generated the best split. This splitting continues until all the samples reside in pure leaf nodes.

![](http://jcsites.juniata.edu/faculty/rhodes/ida/images/regrtree.GIF)

When given a test sample, each tree makes a prediction, and the prediction with the most votes among all trees is the one that the forest chooses. An average of the tree predictions can also determine what the forest will output. 

## Feature Engineering (Sam)
### Description