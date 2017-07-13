Overview:

This project consists of two parts. The task of the first part is to implement the core functions of a simple database management system (DBMS). In the second part, you will manually test the DBMS's basic functionality with real data. In both parts use Test-Driven Design and the Agile methodology.

Assignment Details:

Follow the Agile methodolgy as described in the slides, including: • a master burn-down list (project backlog) of remaining tasks and estimated time for each task • at least 2 "weekly" meetings to assign tasks from the burndown list to the next sprint backlog • at least 10 "daily" scrums (15-minute meetings) to report progress and problems and update the burn-down list items and time still needed • a graph of projected and actual burn-down rate

Phase 1:

Implement a DBMS that can support the DML specified above and parse commands and queries into an abstract syntax tree (AST). (Hint: Use a parser generator like ANTLR 4.) Design the interplay between the DBMS and the host language of your choice, and implement this functionality using Test-Driven Design. For example, a test harness could send command or query strings to the DBMS parser and compare the resulting AST to the expected AST by doing an in-order traversal of both trees. Design and thoroughly document the API of your DBMS library. Write a concise design document that describes your design and implementation choices, and give short rationale for them. For testing the parser you can output messages that will be executed in phase 2.

Phase 2:

Implement the DB engine to actually carry out the commands and queries by traversing the abstract syntax tree sent to it from the parser and evaluating the nodes. We will provide a set of test commands and expected outputs, in addition to the "animals" example above, to use in a Test-Driven Design like that of Phase 1. Your DBMS should process all of these commands correctly. Note that & will be tested for extra credit. Deliverables and Requirements • All teams must use github.tamu.edu. Also give access to the TA and the instructor. • Each team must maintain a development log (wiki page in github.tamu.edu titled "Development log") updated by the team members. This log will be graded. There is no designated format, except that you need to time stamp, write down the name, and write a brief description of the activity. We will check your daily progress. • Major routines should include unit testing. • Demo in the lab may be required.

