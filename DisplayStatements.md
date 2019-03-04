In FlopC++, the display statement is simple way to print out results, sizes, constraints etc. of the given model. It is part of the syntax of the dynamic sets, constraints, data, variable and so on.

|MP_subset<2> Link(S,D);|
|-----------------------|
|Link.display("Link");|
_Prints out the members of the dynamic set "Link". Display is not part of the syntax of static sets._

|MP_data SUPPLY(S);|
|------------------|
|SUPPLY.display("Supply");|
_Prints out the inserted values of the given data._

|MP_variable x(Link);|
|--------------------|
|x.display("Solution");|
|x.lowerLimit.display("Lower");|
_x is the decision variable. The results and the lower limits are printed out with the display statement._

|MP_constraint supply(S);|
|------------------------|
|supply(S) =  sum( Link(S,D), x(Link) ) <= SUPPLY(S);|
|supply(S).display("Supply");|
_The display statement can also be used to print out the results of the constraints._