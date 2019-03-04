*= Homepage of FLOPC++ =
 = (Formulation of Linear Optimization Problems in C++) =


### An open source algebraic modelling language implemented as a C++ class library.

Using FLOPC++, linear optimization models can be specified in a declarative style, similar to algebraic modelling languages such as GAMS and AMPL, within a C++ program. As a result the traditional strengths of algebraic modelling languages are preserved, while embedding linear optimization models in software applications is facilitated.

FLOPC++ can be used as a substitute for traditional modelling languages, when modelling linear optimization problems, but its principal strength lies in the fact that the modelling facilities are combined with a powerful general purpose programming language. This combination is essential for implementing efficient algorithms (using linear optimization for subproblems), integrating optimization models in user applications, etc.


## News
 * The latest stable version of FlopC++ is ![](htdocs:FlopC++-latest-stable.png).
 * The latest release version of SYMPHONY is ![](htdocs:FlopC++-latest-release.png).
 * Click [here](https://projects.coin-or.org/FlopC++/log/) to see the current change log.

February 10, 2012
 * FlopC++ [1.1.2](https://projects.coin-or.org/FlopC++/browser/releases/1.1.2) has been released.

November 5, 2011
 * FlopC++ [1.1.1](https://projects.coin-or.org/FlopC++/browser/releases/1.1.1) has been released.

August 25, 2011
 * New stable version [1.1](http://projects.coin-or.org/FlopC++/browser/stable/1.1) and stable release [1.1.0](http://projects.coin-or.org/FlopC++/browser/releases/1.1.0)


## Getting started
You can obtain the FLOPC++ source code either via subversion or in form of nightly generated [tarballs](http://www.coin-or.org/download/source/FlopC++).  
The recommended method is to use subversion because it makes it easier to obtain updates. The following commands may be used to obtain and build FLOPC++ from the source code using subversion:
 1. ` svn co https://projects.coin-or.org/svn/FlopC++/stable/1.2 coin-FlopCpp `
 1. ` cd coin-FlopCpp `
 1. ` ./configure `
 1. ` make `
 1. ` make test `
 1. ` make install `

Step 1 issues the subversion command to obtain the source code. Besides FLOPC++, the sources of [these](https://projects.coin-or.org/FlopC++/browser/trunk/Externals?format=raw) required Coin projects will also be retrieved.

Step 3 runs a configure script that generates the make file.

Step 4 builds the FLOPC++ library.

Step 5 builds and runs the FLOPC++ unit test program.

Step 6 installs libraries, executables and header files in directories coin-FlopCpp/lib, coin-FlopCpp/bin and coin-FlopCpp/include.

The [BuildTools](http://projects.coin-or.org/BuildTools/wiki) project has additional details on downloading, building, and installing.

The [MSVisualStudio](http://projects.coin-or.org/MSVisualStudio) project has information about building on Windows in the Microsoft Development Studio.




## Mailing list
To join the FLOPC++ mailing list, register at  
    http://list.coin-or.org/mailman/listinfo/flopcpp 

To send a mail to the list use flopcpp`@`list.coin-or.org


## Reporting a bug
To report a bug (or request a new feature), you can send an email to the FLOPC++ mailing list or create a new ticket directly by following [this link](http://projects.coin-or.org/FlopC++/newticket)




## `Doxygen` Documentation

If you have `Doxygen` available, you can build the html documentation by typing

 `make doxydoc` 

in the directory
`coin-FlopCpp`. Then open the file `coin-FlopCpp/doxydoc/html/index.html` with a browser.


## Documentation
 * [User documentation](./DocumentationPage)
 * [FlopC++ html Doxygen documentation](http://www.coin-or.org/Doxygen/FlopC++/)
 * [ FAQ (Frequently Asked Questions)](./FrequentlyAskedQuestions)


## New developments
StochasticProgrammingModelling
---

Attachments:
 * [orbit.pdf](Home/orbit.pdf)
 * [hultbergSlides.pdf](Home/hultbergSlides.pdf)
 * [slides.pdf.gz](Home/slides.pdf.gz)
