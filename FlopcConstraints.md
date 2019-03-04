
## Constraints


### Constraint declaration and definition
Constraints must be declared and defined in separate statements. The keyword is _MP_constraint_ followed by the name and domain of one ore more groups of constraints being declared. 

|MP_constraint|
|-------------|
|   AP_AllIn(c,d,g),|
|   AP_OneGroup(c,d,t);|
| AP_AllIn(c,d,g).such_that(DG(d,g)&&DC(d,c)) = sum(r*t, x(r,t,d,g))==1;|
| AP_OneGroup(c,d,t).such_that(DC(d,c)) = sum(r*DG(d,g), x(r,t,d,g))<=1;|
| *_Example Constraint.1*_|
 
In the example above, _c_,_d_,_g_ and _t_are domains and _DG_ and _DC_ are sets. The operator _such_that_ has the same effects as described in the chapter _sets_, so that only the defined elements of the dynamic sets are used. In FlopC++, the operator _&&_ in the such_that statement is equivalent to the _and_-operator in combination with the _$_-operator. 

The relational operators have different meanings
 * <=  less than or equal to
 * >=  greater than or equal to
 * ==  equivalent

Right now, equations in FlopC++ are limited to five domains. 

|AP_AllIn(c,d,g,f,h,z).such_that(DG(_FAB_,g)) = sum(r*t, x(r,t,d,g))==1;|
|-----------------------------------------------------------------------|
|*_Example Constraint.2*_ |

In example 2, _AP_AllIn_ will be rejected, because it has six domains. 

Also in example 2 can be seen, considering that _AP_AllIn_ consists of less then six domains, that it is possible to use labels like _FAB_ in equations. In this case it effects that only the members of the dynamic set _DG_ are used, where _FAB_ and _g_ are defined.  


### Summation
The notation of summations in FlopC++ is fairly easy. As you can see in Example Constraint.1, after the _sum_-statement, two arguments follow, first the index of summation and then the summand. The operator * denotes, that for example a summation is done "over all r and t". _DG_ is a dynamic set, so that only its members which are defined are respected. 
Summation operators can also be used in direct assignment statements for data. 

|double nty;|
|-----------|
|nty = sum(i, x(i,j));|
|*_Example Constraint.3*_|


### Display
It is possible to print out the results of the constraints after the optimization is done.

|MP_constraint|
|-------------|
|   AP_AllIn(c,d,g),|
|   AP_OneGroup(c,d,t);|
| AP_AllIn(c,d,g).such_that(DG(d,g)&&DC(d,c)) = sum(r*t, x(r,t,d,g))==1;|
| AP_OneGroup(c,d,t).such_that(DC(d,c)) = sum(r*DG(d,g), x(r,t,d,g))<=1;|
| ...|
| AP_AllIn.display("AllIn");|
| *_Example Constraint.4*_|


### Names of constraints
There are several options to print out the results of an optimization. To make sure that no mix-ups occur, names can be given to constraints.

|MP_constraint|
|-------------|
|   AP_AllIn(c,d,g),|
|   AP_OneGroup(c,d,t);|
|...|
|AP_AllIn.setName("AllIn");|
|string neu;|
|neu = AP_AllIn.getName;|
|*_Example Constraint.5*_|


### Such that and equations
See section FlopcSets.
