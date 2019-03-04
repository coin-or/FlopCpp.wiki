
 Models can be very extensive, especially if they contain a lot of data. C++ offers a possibility to write desired parts of the model in separate files, which are included then. 

|MP_model m2(new OsiClpSolverInterface);|
|---------------------------------------|
|enum  {seattle, sandiego, numS}; |
|enum  {newyork, chicago, topeka, numD};|
|MP_set S(numS);          // Sources |
|MP_set D(numD);          // Destinations| 

|MP_set D(numD);          // Destinations |
|-----------------------------------------|
 
The enum-statements are saved in the file _Enum1.dat_ and included in the main file. Note that the files have to be included at the right positions within the model.


## Selection statements


### The if statement

|if ( condition ) { statement; }|
|-------------------------------|
|if ( condition ) { statement; } else { statement; }|

The first substatement is executed, if the first condition is true. The else part of the selection statement is optional. If it is used, the second substatement is executed, if the condition is false.

|If (x => 0)|
|-----------|
|{|
|y.display("y");|
|x++;|
|}|



|If (z > 1)|
|----------|
|{|
|y.display("y");|
|x--;|
|}|
|else|
|{|
|z++;|
|}|




### The switch statement

The  switch  statement causes control to be transferred to one of several statements depending on the value of a condition.
Using the if-statement, it is assumed that the condition has two possible values. If there are several values possible, the switch statement should be used. 



|switch ( condition )|
|--------------------|
|{|
|case constant1: statement;|
|break;|
|case constant2: statement;|
|break;|
|case constant3: statement;|
|break;|
|default: statement;|
|}|



The constants of the case-marks are compared with the switch-condition in order of their appearance within the programm code. If condition and constant are equal, the statement belonging to the case-mark is executed. If all comparisons turn out to be false, the statement belonging to default is executed. case  and  default labels in themselves do not alter the flow of control. The execution of the switch statement is continued to its end, unless it is stopped by the break statement.

|int i; |
|-------|
|switch (i)|
|{|
|case 1:|
|x.display("x");|
|break;|
|case 2:|
|y.display("y");|
|case 3:|
|z.display("y");|
|break;|
|default:|
|m.display("m");|
|}|




## Iteration statements

=== The while statement ===                       

While the value of the condition is true, the substatement of the while statement is executed repeatedly. This is tested each time before the execution of the substatement. 

|while ( condition )|
|-------------------|
|{|
|statement;|
|}|



|int i = 1;|
|----------|
|while ( i <= 5 )|
|{|
|x.display("x");|
|i++;|
|}|
 

### The do statement

While the value of the condition is true, the substatement of the do statement is executed repeatedly. In contrast to the while statement this is tested each time after the execution of the substatement.

|do|
|--|
|{|
|statement;|
|}|
|while ( condition );|



|int i = 1;|
|----------|
|do |
|{|
|x.display("x");|
|i++;|
|} while ( i <= 5 )|


### The for statement

The for statement is used, if the number of iterations is countable. First a variable is initialized. This variable will be reinitialized each iteration as long as the value of the condition is true. Each iteration, the substatement is executed.

|for (initialization; condition; reinitialization)|
|-------------------------------------------------|
|{|
|statement;|
|}|



|int zaehler;|
|------------|
|for (zaehler = 0; zaehler < 10; zaehler++)|
|{|
|cout <<zaehler<< endl;|
|}|


### Jump statements

Jump statements unconditionally transfer control.


#### Continue statement

To jump to the end of the iteration statement, the continue statement is used. The statements following to continue are not executed and the next iteration starts. 


#### Break statement

In contrast to the break statement used within the switch statement, the break statement within an iteration statement leaves the loop immediately. 


#### Return statement

To return to the caller of the function, the return statement is used.


#### Exit() statement

To quit the whole program at any desired place within the program, the exit()-statement is used. 


#### Goto statement

With the goto statement, the control is transferred unconditionally to the statement labeled by the identifier, which shall be a label located in the current function. 
