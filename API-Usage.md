# Notice

_As GraphLoom is still in its early development stage. The current API or state should not be treated as stable or as the final production version._

# Quick rundown

This is a more detailed run down of how the API functions and what to do to make it all work. As stated above, the early development stage means that this API will only have basic functionality till further on.

## Setting up your database interface

In order for GraphLoom to fetch the appropriate data from your database. You must provide an implementation using the InputSource interface. The implementation should handle all the necessary setup and connection to the data source; and provide access for the LogicalTable class to retrieve data using the functions in InputSource. 

```
InputSource myRelationDatabase = new YourInputSourceImpl();
```

The mapper implementation in GraphLoom will retrieve source data using the `getEntityRecords(f, i)` function from the InputSource interface. This function queries the source for a match of parameter: f and return a collection of _Records_ represented as _EntityRecord_. 

Parameter: i; is used to determine which batch to return if the InputSource implementation is setup to split the query results into smaller batches for handling. 

Do note that the LogicalTable will continue to ask for the next batch until the EntityRecord returns an empty collection.

`myRelationDatabase.getEntityRecords("STUDENT", 0);` as an example will return:

`List` of Student records.

| index-> | value->  |
|---------|----------|
|   0     | record_1 |
|   1     | record_2 |

`Map` of record_1: 

|KEY->  | ID       | FNAME | LNAME  | DOB        | YEAR |
|-------|----------|-------|--------|------------|------|
|VALUE->| 11245721 | JAKE  | WASTON | 10/10/1997 | 2    |

`Map` of record_2:

|KEY->  | ID       | FNAME | LNAME  | DOB        | YEAR |
|-------|----------|-------|--------|------------|------|
|VALUE->| 11384431 | LILLY | YANG   | 21/05/1999 | 2    |

## Providing a R2RML Map

This API currently uses [W3C R2RML](https://www.w3.org/TR/r2rml/), a language for customising mappings from a relational databases to RDF datasets. You must provide the R2RMLParser a Turtle syntax (.TTL) file that represents these customised mapping in order to map your database to a RDF dataset. 

Simple R2RML example
```
@prefix rr: <http://www.w3.org/ns/r2rml#>.
@prefix ex: <http://example.com/ns#>.

<#StudentTriplesMap>
    rr:logicalTable [ rr:tableName "STUDENT" ];
    rr:subjectMap [
        rr:template "http://data.example.com/student/{ID}";
        rr:class ex:Student;
    ];
    rr:predicateObjectMap [
        rr:predicate ex:name;
        rr:objectMap [ rr:column "FNAME" ];
    ].
```

The R2RMLParser will accept a filename or an absolute path to the file. Parser will parse through the file and return a R2RMLMap containing your mappings if successful.
```
R2RMLParser parser = new R2RMLParser();
R2RMLMap myR2RmlMap = parser.parse("my_r2rml_file.ttl");
```

## Executing the mapping process

This is the core feature of GraphLoom where the RDFMapper will be used for. It is the processor that takes in a given InputSource implementation and R2RMLMap to process and map the data from your database into a RDF dataset output. 

```
RDFMapper mapper = new RDFMapper();
Model rdfDataset = mapper.mapToGraph(myRelationDatabase, myR2RmlMap);
```

## The world is yours! 

If everything went well, you now have a partial or full RDF dataset of your database. With RDF, you can now explore through your dataset in ways not possible before from the increased flexible and higher degree of interconnectedness. 

Since the result is a Jena Model containing the RDF triples. You can use Jena API to further manipulate the Model to RDF file, TripleStore and much more.

* Writing Model to RDF : [https://jena.apache.org/documentation/io/rdf-output.html](https://jena.apache.org/documentation/io/rdf-output.html)

* What is RDF Triplestore : [https://www.ontotext.com/knowledgehub/fundamentals/what-is-rdf-triplestore/](https://www.ontotext.com/knowledgehub/fundamentals/what-is-rdf-triplestore/)

## Other Resources

* Jena RDF API : [https://jena.apache.org/documentation/rdf/index.html](https://jena.apache.org/documentation/rdf/index.html)

* SPARQL : [https://medium.com/virtuoso-blog/what-is-a-sparql-endpoint-and-why-is-it-important-b3c9e6a20a8b](https://medium.com/virtuoso-blog/what-is-a-sparql-endpoint-and-why-is-it-important-b3c9e6a20a8b)