# <u>**post production notes:**</u>

<u>changes you had to make to your design and why</u>:

**difficulties:**

*  working with the parser and having to rewrite the db. Also getting the I/O to work with the Howdy Schedule
*  understanding exactly what ANTLR was doing for us
*  Thinking of a way to handle conditions
*  started with c++ which had little documentation in regards to working with ANTLR
*  tried using predicates to solve conditions

**solutions:** 

*  using a lot of containers. Figure out how to parse the data in the Howdy DB.
*  visualizing ANTLR's parsing by drawing the trees that it generated
*  instead of using predicates and lambda expressions, opted for recursively making the conditions an array of strings
   and letting the selection function parse the arguments there
*  switched to java
* used a more straight forward parsing approach as apposed to predicates

**lessons learned:**

*  abstract and consider the problem more in depth
*  work with a language that has more documentation
*  use more manpower on what is most important at any given time.
*  play to each individual members strengths