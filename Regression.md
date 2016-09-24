## Data
> Value (# of people who agree this Value is important)  

* Kills (3)
* Deaths (4)
* Assists (3)
* Gold (3)
* minionsKilled (1)
* totalDamageDealtToChampions (1)
* wardPlaced (1)
* wardKilled (1)

## Multiple Linear Regression (Wilson)
### What does it do?
Linear Regression tells us how does a variable changes under the influence of one or more variables. The variable we analyze, usually denoted _y_, is called **_dependent variable_** or **_regressand_**; in our project, this would be our rating for the performance of the player; the one or more variables that determine our dependent variable is often denoted _X_, and are called **_independent variables_** or **_predictor variables_**, and are usually represented by a vector since there are multiple of them. Each entry in the _X_ vector would represent one value of factor that determines our final rating. They could very likely be the values listed above. 

### How does it work?
Linear Regression Model follows the mechanism of the following equation:
  
_y = XB+e_
  
Where _y_ is the _vector_ of dependent variables, _X_ is the _matrix_ of dependent variables, in which each _row_ is the set of independent variables associated with the corresponding dependent variable on the _y_ vector. _B_ is the vector indicating the coefficient of each independent variables; it determines how important each independent variable is to the final rating. Finally, the _e_ vector is the called the _error term_. It measures the error in the model.

## Generalized Linear Regression (Dilip)