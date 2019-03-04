
## Data
In FlopC++, data can be entered either by tables or direct assignments.


### Data entry by direct assignment

|enum  {Opladen, Suelz, numStat};|
|--------------------------------|
|MP_set Stat(numStat);          // Sources|
|MP_data Orte(Stat);|
|MP_data Wege(Stat);|
|MP_data SUPPLY(Stat);| 
|Orte(Opladen)=5;|
|Orte(1)=3;|
|Wege(Stat)=4;|
|Wege(Stat).such_that(Stat>0)=5;|
|for (int i=0;i<=S.size();i++)|
|{SUPPLY(i) = 350 * (i+1);}|
|*_Example Data.1*_|

In example Data.1, four different ways to assign data directly are shown. The domain of _Orte_ is the set _Stat_, so that the index _Opladen_ can be used to find the right place to enter value at.
As _Suelz_ is the second member of the set, it is allowed to use the number "_1_" instead of the name _Suelz_ itself. In the last line, the use of _Stat_ consequences, that a _4_ is assigned to all elements of _Wege_.

As you can see in the last line of the example, the _such_that_-statement can be used to do conditional assignements. In this case to all elements of _Wege_ bigger than index _0_ a _5_ is assigned. It is allowed to use all syntax  related to _such_that_ as described in section *Sets*.

It is also allowed to use dynamic sets to size data. All this is similar to the techniques of assigning members to sets as shown in the recent section. Especially the syntax of multi-dimensional data follows the same rules.


### Data entry by arrays
The syntax of assigning data by tables is different. This is C++-Code, so for further question, it is useful to take a look in a C++-book.

|double atable[5][10] =|
|----------------------|
|    { {12,   8,  25,  17,  19,  22,   6,  22,  20,  25},|
|      { 5,  15,  15,  14,   7,  11,  14,  16,  17,  15},|
|      {21,  24,  13,  24,  12,  16,  23,  20,  15,   5},|
|      {23,  17,  10,   6,  24,  20,  15,  10,  19,   9},|
|      {17,  20,  15,  16,   5,  13,   7,  16,   8,   5}};|
|MP_data Nummern(&atable[0][0]);|
| *_Example Data.2*_|

The array _atable_ consists of ten columns and five rows. It is also possible to define constants first and to replace the numbers as shown in the next example. The only type that is allowed is double.
The reference & is important. The two zeros in the _atable[0][0]_-syntax mean, that all entries starting with the
_index [0][0]_ are included. If the index is _[1][1]_, all entries except the first row and the first column are included.

----

|const int numResources= 5; |
|---------------------------|
|const int numItems = 10;|
|MP_set  i(numResources), j(numItems);|
|double atable[numItems][numResources] =|
|     {{12,   8,  25,  17,  19,  22,   6,  22,  20,  25},|
|      { 5,  15,  15,  14,   7,  11,  14,  16,  17,  15},|
|      {21,  24,  13,  24,  12,  16,  23,  20,  15,   5},|
|      {23,  17,  10,   6,  24,  20,  15,  10,  19,   9},|
|      {17,  20,  15,  16,   5,  13,   7,  16,   8,   5}};|
|MP_data Nummern(i,j);|
|Nummern.value(&atable[0][0]);|
|*_Example Data.3*_|

The data can also be assigned with the value-statement.


### Scalars
Scalars do not have to be declared as explicit as in GAMS.

|double nty = 90;|
|----------------|
|COST(Link) = nty * COST(Link) / 1000.0;|
|*_Example Data.4*_|


### Display
To print out the values of a given Data, FlopC++ offers the display statement.
 
|MP_data DEMAND(D);|
|------------------|
|DEMAND(Suelz) = 200;|
|DEMAND(hier) = 300;|
|DEMAND.display("DEMAND");|
|*_Example Data.5*_|


### Cardinality and size
It is possible to check the cardinality of a data structure with the size-statement.

|enum  {Opladen, Suelz, numStat};|
|--------------------------------|
|MP_set D(numStat);  |
|MP_data DEMAND(D);|
|DEMAND.size();|
|*_Example Data.6*_|

In this example, the cardinality is _2_.
