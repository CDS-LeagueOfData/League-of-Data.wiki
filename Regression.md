## Data
> Value (# of people who agree this Value is important)  

* Kills (5)
* Deaths (6)
* Assists (3)
* Gold (5)
* minionsKilled (3)
* totalDamageDealtToChampions (3)
* wardPlaced (2)
* wardKilled (2)
* lengthOfGame (2)
* objectParticipation (1)

### "Complex" Variables  

These are variables that may not be directly found in the JSONs and will need some pre-processing before we feed can it into the model.

* Longest killing spree (1)
* # of objectives taken (or damage on objectives)
* percentage damage dealt
* percentage gold
* percentage death
* kill participation (1)

We can potentially separate our model by roles. But I think we can push that thought aside for now until we've set up all our code.

## Multiple Linear Regression (Wilson)
### What does it do?
Linear Regression tells us how does a variable changes under the influence of one or more variables. The variable we analyze, usually denoted _y_, is called **_dependent variable_** or **_regressand_**; in our project, this would be our rating for the performance of the player; the one or more variables that determine our dependent variable is often denoted _X_, and are called **_independent variables_** or **_predictor variables_**, and are usually represented by a vector since there are multiple of them. Each entry in the _X_ vector would represent one value of factor that determines our final rating. They could very likely be the values listed above. 

### How does it work?
Linear Regression Model follows the mechanism of the following equation:
  
_y = XB+e_
  
Where _y_ is the _vector_ of dependent variables, _X_ is the _matrix_ of dependent variables, in which each _row_ is the set of independent variables associated with the corresponding dependent variable on the _y_ vector. _B_ is the vector indicating the coefficient of each independent variables; it determines how important each independent variable is to the final rating. Finally, the _e_ vector is the called the _error term_. It measures the error in the model.

### What do we need for variables?
For this project, we need to determine the rating for each player, which is the _y_ value. In our _X_ vector, we will put in the "value" which people think are important when deciding a player's performance; then we will set up the _B_ vector by deciding how important each value in _x_ vector would be; _B_ vector should also be scaling the values in _X_ down to a reasonable size in order to use it to calculate the final result.  

### The Math
We are trying to solve the equation ![](http://www.sciweavers.org/tex2img.php?eq=Ax%20%3D%20y%0A%0A&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0), which would be easy if A was a square matrix. However for us it isn't. So instead we look at ![](http://www.sciweavers.org/tex2img.php?eq=A%5ETA%0A%0A&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0), which _is_ a square matrix and invertable. Thus we have the following:

![](http://www.sciweavers.org/tex2img.php?eq=%0AA%5ETAx%20%3D%20A%5ETy%20%5C%5C%0A%20%20%20%20%20%20%20x%20%3D%20%5BA%5ETA%5D%5E%7B-1%7DA%5ETy%0A%0A&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

## Generalized Linear Regression (Justin)