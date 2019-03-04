
## Static sets
A static set is a set, which members members are assigned directly by the user and do not change. The members are enumerated completely before and then linked to the set. The used _enum_-statement is not part of FlopC++ but of C++.

|enum  {Opladen, Suelz, numStat};|
|--------------------------------|
|MP_set Stat(numStat);          // Sources|
|*_Example Sets.1*_|

In example Sets.1, the members of set _Stat_ are _Opladen_, _Suelz_ and _numStat_. They equal three integer constants _0_(Opladen), _1_ (Suelz) and _2_ (numStat). There are some rules for the enumeration of the members.

 * It is not allowed to use multiword names like "_Op Laden_".
 * Members have to be unique.
 * Members have to be strings.
 * Members have to be enumerated completely.

To illustrate rule two and three, a small example is given.

|enum  {*Opladen*, Suelz, numStat};|
|----------------------------------|
|enum  {*Opladen*, _721_, _x721_, numDest};|
|MP_set Stat(numStat);          // Sources|
|MP_set Dest(numDest);          // Destinations|
|*_Example Sets.2*_|

In example Sets.2, _Opladen_ is a member of the sets _Stat_ and _Dest_. This is a redefinition and therefor not allowed, whereas for example _OpladenS_ in _Stat_ and _OpladenD_ in Dest are possible options.

The use of the label _721_ is not possible. Opladen is the first element of _Stat_, _Suelz_ the second element.  Generally enumerations start with index 0, so that _Opladen_ is equivalent to 0 and Suelz is equivalent to 1. So there are two ways the first member of a set can be addressed.

|enum  {Opladen, *721*, numStat};|
|--------------------------------|
|MP_set Stat(numStat);          // Sources|
|...|
|MP_data Test{Stat};|
|Test(Opladen)=345;|
|*OR* (Note: *OR* is used in this case to emphasize the two ways to assgin _345_ to _Test(Opladen))_|
|Test(0)=345;|
|*_Example Sets.3*_|

In example Sets.3, it can be seen, that _Test(Opladen)=345;_ and _Test(0)=345;_ are equivalent statements. As FlopC++ considers *721* not to be a string, it is logic, that _Test(*721*)=23;_ and _Test(*1*)=23;_ cannot be equivalent statements. A possible solution to this problem is to add a character like _x721_ or _721x_.

In GAMS, the operator _*_ can be used to shorten the enumeration of the members of a set.

|_GAMS Statement_|
|----------------|
|Set x months /mon1*mon12/;|
|*_Example Sets.4*_|

This means that set _x_ consists of twelve members. The name of the first member is _mon1_, the name of the last is _mon12_. In FlopC++, the operator _*_ can't be used to do something like that. So the members of each set have to be enumerated completely. In this case, the equivalent formulation is given in the following example.

|_C++/FlopC++ Statement_|
|-----------------------|
|enum {mon1, mon2, mon3, mon4, mon5, mon6, mon7,mon8, mon9, mon10, mon11, mon12, nMon};|
|MP_set x {nMon};|
|*_Example Sets.5*_|

Another use of the operator _*_ in GAMS is given in the following example.

|_GAMS Statement_|
|----------------|
|Set x  months /1*12/;|
|*_Example Sets.6*_|

In FlopC++ a way to declare sets without the explicit enumeration of each member is also offered.

|_FlopC++ Statement_|
|-------------------|
|MP_set x{12};|
|*_Example Sets.7*_|


----

In example Sets.1, _numStat_ has a couple of functions. It sizes the set _Stat_ and links its elements to the set _Stat_. It is allowed to use _numStat_ to create other sets.

|enum  {Opladen, Suelz, numStat};|
|--------------------------------|
|MP_set Stat(numStat);          // Sources|
|MP_set Kopie(numStat);         // Copy|
|*_Example Sets.8*_|

The syntax given in example Sets.8 should not be misunderstood as a FlopC++-Version of the Alias-Statement in GAMS.

|enum  {Opladen, Suelz, numStat};|
|--------------------------------|
|MP_set Stat(numStat);          // Sources|
|MP_index Stattilde;|
|*_Example Sets.9*_|

Further information about the use of MP_index in equations etc. are given in the following.


## Dynamic sets
A dynamic set is a set, whose membership can change. In FlopC++, dynamic sets are called subsets. The number between the "<>" denotes the dimension of the subset. Right now, FlopC++ has a limit of five dimensions.

|enum  {Opladen, Suelz, numStat};|
|--------------------------------|
|MP_set Stat(numStat);          // Sources|
|MP_subset<2> SD(Stat,4);|
|MP_subset<1> S(Stat);|
|MP_subset<3> SDREI(Stat,4,2);|
|SD.insert(Opladen,0);|
|SD.insert(Suelz, 1);|
|S.insert(Stat);|
|SDREI.insert(Stat,2,1);|
|*_Example Sets.10*_|

In general, the membership to dynamic sets are assigned by insert. This is equivalent to the yes-Syntax in GAMS. Unfortunately, there is no _no_-Syntax in GAMS yet. In example Sets.10 the insert-Syntax effects, that only the combinations of Opladen and 0 and of Suelz and 1 are members of SD.

It is possible to do assignments over the domain of dynamic sets. In the example Sets.10, all possible members are assigned to S. In the last line, a combination of the two described options is given.


## Set operations


## Set projection

|MP_set Cities(10);|
|------------------|
|MP_set Products(10);|
|MP_subset<3> Routes(Products,Cities,Cities);|
|MP_subset<2> Suppliers(Products,Cities);|
|...|
|Suppliers(p,o) <<= Routes(p, o, MP_index::Any);|
|*_Example Sets.11*_|

Members have been inserted into set _Routes_. A part of this set is now projected into set _Suppliers_. As these two sets are of different dimensions, _MP_index::Any_ is used to suppress unnecessary dimension.


## Such that
In GAMS, the dollar controls are important to do indexed operations like _sum_ and _prod_. In FlopC++, the equivalent to $ is such_that.

|enum  {Opladen, Suelz, numStat};|
|--------------------------------|
|enum  {London, Cali, Paris, numDest};|
|MP_set Stat(numStat);          // Sources|
|MP_set Dest(numDest);          // Destinations|
|MP_subset<2> SD(Stat,Dest);|
|SD.insert(Opladen,Cali);|
|SD.insert(Suelz, Paris);|
|MP_data cost(Stat, Dest);|
|MP_data total(Dest);|
|cost(Stat,Dest)=24;|
|total(Dest)=sum(Stat.such_that(SD(Stat,Dest)), cost(Stat,Dest));|
|*_Example Sets.12*_|

The such_that statement effects that only the members of SD are respected and not all members of Stat. The results are
_total(London)=0_, _total(Cali)=24_, _total(Paris)=24_. Otherwise all results are 48.

The last expression can be shortened to _total(Dest)=sum(SD(Stat,Dest), cost(Stat,Dest));_. Note that
syntax like _SD(Stat,Cali), SD(Opladen, Cali) or SD(0,1)_ are also allowed.


### Such that and alias statement
To use another name to a previously declared set, it is necessary to use MP_index. This is equivalent to an Alias-Statement in GAMS.

|enum  {Opladen, Suelz, numStat};|
|--------------------------------|
|enum  {London, Cali, Paris, numDest};|
|MP_set Stat(numStat);          // Sources|
|MP_set Dest(numDest);          // Destinations|
|MP_subset<2> SD(Stat,Dest);|
|SD.insert(Opladen,Cali);|
|SD.insert(Suelz, Paris);|
|MP_data cost(Stat, Dest);|
|MP_data total(Dest);|
|MP_index Stattilde;|
|cost(Stat,Dest)=24;|
|total(Dest)=sum(Stat(Stattilde).such_that(SD(Stattilde,Dest)), cost(Stat,Dest));|
|*_Example Sets.13*_|

The last line can be shortened to _total(Dest)=sum(SD(Stattilde,Dest), cost(Stat,Dest));_.


### Such that in equations
Such_that conditions can also be used in equations to restrict the equation over the domain of a dynamic set.

|AP_AlleEinplan(d,g).such_that(DG(d,g))= sum(d*g,x(d,g))==1;|
|-----------------------------------------------------------|
|*_Example Sets.14*_|


### Such that and any
The any-statement assures that no member of a set is used.

|enum  {Opladen, Suelz, numS};|
|-----------------------------|
|enum  {hier, jetzt, nachher, numD};|
|MP_set S(numS);|      
|MP_set D(numD);|
|MP_subset<2> Bink(S,D);|
|Bink.insert(S, D.*Any*);|
|*OR*|
|forall(S.such_that(S==0)*D.such_that(D>1),Bink.insert(S,D));|
|*_Example Sets.15*_|

As all members of _S_ and no members of _D_ are used, membership in set _Bink_ is only given to the combinations _(0,0)_ and _(1,0)_ representing _(Opladen, hier)_ and _(Suelz, hier)_.
The combination of _forall_ and the _such that_-statement, only _(0,2)_ representing _(Opladen, nachher)_ are assigned to Bink. Any can be used with static sets as well as with dynamic sets.


### Such that and &&
The &&-syntax is equivalent to the _and_-statement in GAMS.

|forall(S.such_that(S==0 && D>1),Bink.insert(S,D));|
|--------------------------------------------------|
|*_Example Sets.16*_|


### Such that and !
The !-syntax is equivalent to the _not_-statement in GAMS.

|forall(S.such_that(S==0 && !(D>1)),Bink.insert(S,D));|
|-----------------------------------------------------|
|*_Example Sets.17*_|


## Other syntax


### Check
The check-syntax gives back the desired index-number of a label of dynamic or static sets. 
 
|enum  {Opladen, Suelz, numS}; |
|------------------------------|
|enum  {hier, jetzt, nachher, numD};|
|MP_set S(numS);  |     
|MP_set D(numD);|
|MP_subset<2> Bink(S,D);|
|int idx, idx2; |
|idx = S.check(Opladen);|
|idx2 = Bink.check(nachher);|
|*_Example Sets.18*_|

The value of idx is _0_, the value of idx2 is _2_.


### Cyclic
Some sets have to be cyclic because they represent for example seasons or times.

|enum {spring, summer, fall, winter, numSeasons);|
|------------------------------------------------|
|MP_set Seasons(numSeasons);|
|Seasons.cyclic();|
|*_Example Sets.19*_|


### Instantiation
Sets can be instantiated or uninstantiated. In FlopC++, this can be checked.

|enum {spring, summer, fall, winter, numSeasons);|
|------------------------------------------------|
|MP_set Seasons(numSeasons);|
|Seasons.instantiate(); *OR* Seasons.uninstantiate();|
|bool chk;|
|chk = Seasons.isinstantiated();|
|*_Example Sets.20*_|


### Cardinality
To get the cardinality of a set, the _size_-statement is used.

|enum {spring, summer, fall, winter, numSeasons);|
|------------------------------------------------|
|MP_set Seasons(numSeasons);|
|int sze; |
|sze = Seasons.size();|
|*_Example Sets.21*_|

The value of _sze_ in this example is 4.


### Display

With the _display_-statement, the members of a dynamic set are printed out.

|enum {spring, summer, fall, winter, numSeasons);|
|------------------------------------------------|
|MP_set Seasons(numSeasons);|
|MP_subset<1> CKG(Seasons);|
|CKG.insert(summer);|
|CKG.display("CKG members");|
|*_Example Sets.22*_|

As _summer_ is the only member of _CKG_, it is the only element to be printed out.

