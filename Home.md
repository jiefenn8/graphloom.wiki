Welcome to the graphloom wiki!

GraphLoom Roadmap: 
* Full R2RML implementation.
* RDF output API:
  * RDF syntax file support.
  * TripleStore support.
* RML support.

R2RML Implementation Status:

| Keys: |                                  |
|-------|:--------------------------------:|
| not   |    Feature is not implemented    |
| part  | Feature is partially implemented |
| full  |   Feature is fully implemented   |

| Class              |      Status     |              |     |
|--------------------|:---------------:|--------------|-----|
| TriplesMap         |       part      |              |     |
| GraphMap           |       not       |              |     |
| Join               |       not       |              |     |
| LogicalTable       |       part      |              |     |
|                    | BaseTableOrView |     part     |     |
|                    | R2RMLView       |      not     |     |
| SubjectMap         |       full      |              |     |
| PredicateObjectMap |       part      |              |     |
|                    | PredicateMap    |     full     |     |
|                    | ObjectMap       |     part     |     |
|                    |                 | RefObjectMap | not |
| TermMap            |       part      |              |     |
