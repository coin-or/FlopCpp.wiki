
 First of all, the OSI has to be declared. There are a couple of interfaces, depending on which solver is used. 

|MP_model::default_model.setSolver(new OsiClpSolverInterface);|
|-------------------------------------------------------------|
|MP_model m1(new OsiClpSolverInterface);|
|MP_model m2(new OsiCpxSolverInterface);|
|...|
|MP_expression F;|
|...|
|F = sum(Link, COST(Link)*x(Link));|
|minimize(F);|
|m1.minimize(F);|
|m2.minimize(F);|
|*_Example Model.1*_|

In this example, _F_ is a variable which is unconstrainted in sign, has no domain and appears in an equation definition that equates it to the objective function. In the first three lines, the OSI are initialised. The first two statements are equivalent. Also, the results of the _minimize(F)_ and _m1.minimize_ statements will be the same. In this example, this should emphase the two different but equivalent possiblities of notification. 

The optimization statements are
 * minimize
 * maximze
 * minimize_max

_m1_ and _m2_ are just labels. _m1_ solves the problem with COIN-LP, whereas _m2_ solves the problem with CPLEX. It is possible to initialise as much models as possible as long as they do not initialise the same OSI. In the example above, _OSIClpSolverInterface_ is initialised twice, so that the first _minimize_-statement leads to an error. 


## Notification of the objective function
In example Model.1, variable _F_ is used to equal the objective function. But a more direct way is possible.
 
|minimize(sum(Link, COST(Link)*x(Link)));|
|----------------------------------------|
|m1.minimize(sum(Link, COST(Link)*x(Link)));|
|*_Example Model.2*_|


## Get Infinity, Reduced Cost, Row Activity, Solution, Row Price

### Get Infinity
FlopC++ offers a statement to get the solver's value for infinity

|MP_model m2(new OsiCpxSolverInterface);|
|---------------------------------------|
|double Inf;|
|Inf = m2.getInfinity();|
|*_Example Model.3*_|


### Reduced Cost
FlopC++ offers some arrays in which results or data are saved. To get pointer to them, you have to use specific statement.

|const double* rC;|
|-----------------|
|rC = m2.reducedCost;|
|cout<<rC[0]<<endl;|
|*_Example Model.4*_|

In this example, the first element of the array is printed out.

### Row Activity
According to the example above, getting a pointer to the array of row activity levels is similar.

|const double* rA;|
|-----------------|
|rA = m2.rowactivity;|
|cout<<rA[1]<<endl;|
|*_Example Model.5*_|


### Solution
The solution of a model is saved in an array.

|const double* sol;|
|------------------|
|sol = m2.solution;|
|cout<<sol[1]<<endl;|
|*_Example Model.6*_|


### Row Price
The dual prices are saved in an array.

|const double* rP;|
|-----------------|
|rP = m2.solution;|
|cout<<rP[1]<<endl;|
|*_Example Model.7*_|


## Display statements
Generally, FlopC++ prints out the results of an optimization. The decides between a default, shortened or extended version. 
 
|m2.silent;  //Short|
|-------------------|
|m2.verbose; //Extended|
|*_Example Model.8*_|

If it there is no statement, the default version is printed out.


## Using the OSI
OSI offers a lot of functions, which can be used in FlopC++. The following syntax is necessary to get access.

|m2.Solver->...;|
|---------------|
|*_Example Model.9*_|

About the functions and possibilites of OSI, please take a look to the download center of COIN, where a lot of documentation can be found.
