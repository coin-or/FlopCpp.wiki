
## Declaration
In FlopC++, the declaration of variables is fairly simple.

|MP_variable x(Dom), y;|
|----------------------|
|*_Example Variables.1*_|

It is possible to declare Variables with and without domains.


### Binary
|MP_variable y;|
|--------------|
|y.binary();|
|*_Example Variables.2*_|


### Integer
|MP_variable y;|
|--------------|
|y.integer();|
|*_Example Variables.3*_|


## Display
The display-statement is used to print out the values of a variable.

|y.display("Y");|
|---------------|
|*_Example Variables.4*_|


## Bounds
To bound a variable, an easy syntax can be used. 

|MP_variable y(Blink);|
|---------------------|
|y.lowerLimit(Blink) = 10;|
|y.upperLimit(3) = 500;|
|y.lowerLimit.display("Lower");|
|y.upperLimit.display("Upper");|
|*_Example Variables.5*_|

Similar to the syntax of data, a domain can be used to assign bounds as well as the direct assignment.


## Level
The level-statement equals the current value of the variable.

|cout<<y.level(1)<<endl;|
|-----------------------|
|*_Example Variables.6*_|

In this example, the value of the second element of y is printed out.


## Cardinality
|cout<<y.size()<<endl;|
|---------------------|
|*_Example Variables.7*_|

In this example, the cardinality of y is printed out.