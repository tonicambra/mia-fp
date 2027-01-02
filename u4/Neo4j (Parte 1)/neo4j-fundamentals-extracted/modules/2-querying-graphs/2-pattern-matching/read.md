# Pattern Matching

In the previous lesson, you learned how [Cypher](/glossary/cypher) can be used to read data.

In this lesson, you will explore how you match data with [patterns](/glossary/pattern).

### Patterns

Cypher is a **declarative** query language that allows you to identify **patterns** in your data using an **ASCII-art style syntax** consisting of **brackets**, **dashes** and **arrows**.

This pattern finds all [nodes](/glossary/node) with a [label](/glossary/label) of `Person`, that have an *outgoing* `ACTED_IN` [relationship](/glossary/relationship) to a node with a label of `:Movie`:

![The Cypher pattern (p:Person)-[r:ACTED_IN]->(m:Movie)](images/pattern-1.png)

If you break this pattern down, it contains nodes, relationships and variables.

#### Nodes

Nodes in the pattern are expressed with parentheses - `( )`

![parenthesis ( ) highlighted](images/pattern-2.png)

Inside the parentheses you can define information about the node, for example the label(s) or [properties](/glossary/property) the node should contain.

![:Person and :Movie highlighted](images/pattern-3.png)

Labels are prefixed a colon - `(:Label)`

The pattern contains two nodes `(:Person)` and `(:Movie)`.

#### Relationships

Relationships are drawn with two dashes (`--`) and an arrow to specify the direction (`<` or `>`) - `- ->`.

![dashes - -> highlighted](images/pattern-4.png)

Relationship information is contained within square brackets -`[ ]`.

![:ACTED_IN highlighted](images/pattern-5.png)

The relationship type is prefixed with a colon - `[:TYPE]`

The pattern contains one relationship `-[:ACTED_IN]->` between `(:Person)` and `(:Movie)` nodes.

To recap, this pattern:

![The Cypher pattern (p:Person)-[r:ACTED_IN]->(m:Movie)](images/pattern-1.png)

Finds `(:Person)` nodes, that have an `-[:ACTED_IN]->` relationship, to `(:Movie)` nodes.

#### Variables

The nodes and relationships in the pattern are assigned to variables.

![p, r, n highlighted](images/pattern-6.png)

These variables are positioned before the information about the node or relationship.

- `p` - the `:Person` node
- `r` - the `:ACTED_IN` relationship
- `m` - the `:Movie` node

#### MATCH-ing

The `MATCH` clause is used to find patterns in the data.

Review this Cypher statement, you should be able to identify:

1. The pattern being used.
2. A `WHERE` clause which filters the results.
3. The variables used in the `RETURN` clause.

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Tom Hanks'
RETURN p,r,m
```

Patterns can be as simple as a single node, or contain multiple relationships.

This example finds all people who have acted in movies with 'Tom Hanks', and uses the `RETURN` clause to define the properties.

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)<-[r:ACTED_IN]-(p2:Person)
WHERE p.name = 'Tom Hanks'
RETURN p2.name AS actor, m.title AS movie, r.role AS role
```

The pattern uses the ACTED_IN relationship to find the movies Tom Hanks is in, and then a second time to find the actors in the movies with Tom Hanks.

The keyword `AS` is used to define an alias, for example, the property `p2.name` will be returned as `actor`.

### Try it yourself

[Emil Eifrem](https://www.wikidata.org/wiki/Q114060871), Neo4j's CEO, has added himself to the graph as an actor in his favorite movie. Can you find out which movie is his favorite?

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» activo** sobre la misma instancia de películas: 2 bloques `CYPHER` ejecutables con botón **Run** (patrones de `ACTED_IN`, actores que coinciden en una película y adaptación a «Emil Eifrem»).
- **Resultados** en grafo y tabla, con la opción de modificar y reejecutar las consultas.
- **«Check your understanding»:** 2 preguntas (opción múltiple y ordenar fragmentos para construir una consulta de pattern matching).
