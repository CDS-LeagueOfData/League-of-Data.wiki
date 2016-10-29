## Random Forest (Amber)
### Description
Random Forest is an ensemble learning method which creates numerous decision trees and aggregates their results. The rationale behind using this method is that combining different models improves the accuracy of our predictions. 

### Decision Trees/Regression Trees
Each tree is created by taking a random subset of samples (game files). At each node of the tree, a random subset of variables (kills, deaths,...) is chosen. Then the tree is split into branches based on the variable that generated the best split. This splitting continues until all the samples reside in pure leaf nodes. 

The variable that generates the best split is the one that minimizes the sum of the Residual Sum of Squares error from the left and right branches.  

![](https://lh3.googleusercontent.com/dPeNAkHLy3cFXVziXQFcTJvEp15tQEddgkUjt1aOHkl8WraOD9ejUOhGT4jJQR5gOxSrD6fa1e78KoIyUdUafauI_wp2Y5DIQjo67XanxxEVEoWyLYcUCWJr_qmOuwg_6Q)

When given a test sample, each tree makes a prediction, and the prediction with the most votes among all trees is the one that the forest chooses. An average of the tree predictions can also determine what the forest will output. 

## Feature Engineering (Sam)
### Description
Feature Engineering is the art and science of selecting and/or generating the columns in a data table for a machine learning model. Feature engineering as a technique, has three sub categories of techniques: feature selection, dimension reduction and feature generation. 

### Feature Selection
Sometimes called feature ranking or feature importance, this is the process of ranking the attributes by their value to predictive ability of a model. Algorithms such as decision trees automatically rank the attributes in the data set. The top few nodes in a decision tree are considered the most important features from a predictive stand point.

### Dimension Reduction
This is sometimes called feature extraction. The attributes which "explain" the highest amount of variance in the data form the first few principal components and we can ignore the rest of the attributes if data dimensionality is a problem from a computational standpoint.

### Feature Generation or Feature Construction
This technique is the one which most people are actually referring to when they talk about feature engineering. Quite simply, this is the process of manually constructing new attributes from raw data. It involves intelligently (a.k.a. domain knowledge) combining or splitting existing raw attributes into new one which have a higher predictive power. 

For example a date stamp may be used to generate 2 new attributes such as AM and PM which may be useful in discriminating whether day or night has a higher propensity to influence the response variable. We may want to convert noisy numerical attributes into simpler nominal attributes, by calculating the mean value and determining if a given row is above or below that mean value. We may generate a new attribute such as number of claims a member has filed for in a given time period, by combining date attribute and a nominal attribute such as claim_filed (Y/N), for example. The possibilities are endless. Feature construction is essentially a data transformation process.