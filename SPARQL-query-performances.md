A collection of resources which can help SPARQL users which are 'stuck'

## Starters 

Semaku John Walker SPARQL notes  https://semaku.com/post/ 
* Notes on SPARQL aggregates
* Using COALESCE and IF in SPARQL for nested If..Then..Else statements
* Using VALUES clause in SPARQL to map from URIs to a code list

SPARQL 1.2 community group https://github.com/w3c/sparql-12 and issues discussed there https://github.com/w3c/sparql-12/issues 

Pavel Klinov: Joins and NULLs in SPARQL https://www.stardog.com/labs/blog/joins-and-nulls-in-sparql/ 

Stardog Technical Lead on how SPARQL queries work https://www.youtube.com/watch?v=16eMswT2x2Y 

## Issues / Tips

### Query can fail quickly or not even when the size of results is expected to be small	

Stardog query plan pages
* https://www.stardog.com/blog/how-to-read-stardog-query-plans/ 
* https://www.stardog.com/blog/7-steps-to-fast-sparql-queries/ 
* https://www.stardog.com/blog/7-steps-to-fast-sparql-queries/2/ 

Other vendors also provides documentation for the query plan explain tool (a good source of information on what not to do)
https://graphdb.ontotext.com/documentation/standard/explain-plan.html 

### Nested queries	

https://stackoverflow.com/questions/28699799/sparql-use-of-curly-braces 

(for GraphDb) https://stackoverflow.com/questions/52061167/speeding-up-sparql-query-on-graphdb 

(for Stardog) https://community.stardog.com/t/aggregate-query-optimization/492/5 

### Use of OPTIONAL

Extra information here
http://www.snee.com/bobdc.blog/2014/10/dropping-optional-blocks-from.html  (to improve performances)

If you can't remove them, check if ordering the OPTIONAL differently is helpful (or nesting secondary ones into a main one)
https://stackoverflow.com/questions/25131365/sparql-optional-query?rq=1 

Order matters (in Blazegraph)
https://github.com/blazegraph/database/wiki/SPARQL_Order_Matters 

Pavel Klinov: Joins and NULLs in SPARQL https://www.stardog.com/labs/blog/joins-and-nulls-in-sparql/ 

Linking information to "missing" information in SPARQL https://www.bobdc.com/blog/linking-information-to-missing/ 

### Use of VALUES

http://www.snee.com/bobdc.blog/2013/07/using-values-to-map-values-in.html 
http://www.snee.com/bobdc.blog/2012/09/sparql-11s-new-values-keyword.html 

Semaku Using VALUES clause in SPARQL to map from URIs to a code list

### Use Stardog array solution

Blog https://www.stardog.com/blog/extending-the-solution/ (would like an update of this one) 

### Do not include the rdf:type Class fragment in the generated query when it is not needed i.e. when the property is only used in one place in the model.	

(for Virtuoso users)  https://stackoverflow.com/questions/39748060/complex-sparql-query-virtuoso-performance-hints/39751134#39751134 

### Group things together and attach all basic graph pattern fragments using semicolons ended lines to a single subject rather than in independent lines with their own subjects.

Pavel Klinov>
Lots of built-in functions in SPARQL produce errors under various conditions. It is pretty difficult (both to the user and the query engine) to conclude that a certain expression in a BIND will never produce an error so that the target variable is always bound.
This situation is not uncommon at all in various data linking/integration queries where joins keys are cleaned, transformed, and generated at query time. It is also not accidental that datasets for which queries are written tend to contain messy data which often defeats assumptions.

Pavel Klinov: Joins and NULLs in SPARQL https://www.stardog.com/labs/blog/joins-and-nulls-in-sparql/ 

Stardog 7.7.1+ provides a query profiler to help diagnose performance problems and identify computational bottlenecks in the query plan 
https://docs.stardog.com/operating-stardog/database-administration/managing-query-performance#sparql-profiler 

Semaku Using COALESCE and IF in SPARQL for nested If..Then..Else statements

### Property graphs queries

Fejza, A. (2023). On the Optimization of Recursive Plan Enumeration with an Application to Property Graph Queries (Doctoral dissertation, Université Grenoble Alpes https://theses.hal.science/tel-04128256/file/FEJZA_2023_archivage.pdf 

