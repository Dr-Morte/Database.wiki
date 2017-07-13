| Date        | Test Performed           | Results |
| ------------- |:-------------:| -----:|
| 6/27      | Parser Code | Could generate java files from ANTLR correctly, and obtained overall understanding of grammar |
| 6/28 | traversing the parse tree | tree appears to be traversed correctly given a query or command. Fixed a couple of leaves and lower end nodes that were missing an override|
| 6/30      | DB Engine      |   Logic figured out for 5/7 RA functions, condition remains buggy |
| 7/1 | Modify DB Engine     |   Database command logic worked out, database is in alpha |  
| 7/1 | selection function   |   Selection included an error that threw an exception on last map iteration | 
| 7/1 | condition            |   condition result from parser couldn't see correct vars. Predicate ditched. Solution: Wrote database function to parse a string array. ANTLR parser now returns ArrayList<String> instead. |
| 7/2 | projection function  |   null pointer when it goes through the map, is skipping the first entry. No solution found. |  
| 7/2 | renaming function    |   keyname not changing, fixed with resetNames function |  
| 7/2 | Reader and Writer for class schedule     |    Can read the class schedule and write it to relations according to Dept names |
| 7/3 | database      |    most functions work fine |
| 7/3 | Reader and Writer | Writer works, reader throws error, no solution found | 
| 7/3 | overall | no integration between parser and engine, parser get null nodes after certain point, no solution found |
| 7/3 | complete integration | database and parser have been connected and tests have been run resulting in some quick and sneaky bug fixes|
| 7/3 | executable | had an issue with executable finding the txt file that it needed to read, project had to be turned in as the due date was upon us. pls help|
