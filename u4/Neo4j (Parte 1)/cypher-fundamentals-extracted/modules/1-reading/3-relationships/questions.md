## Check your understanding

### Question 1 of 2 1. Specifying the relationship direction (Completed)

Complete the following Cypher query that starts with the *Movie* node.

Use the dropdown below to select the correct relationship direction.

```cypher
MATCH (m:Movie)<-[:ACTED_IN]-(p:Person)
RETURN m.title, p.name
```

**Respuesta seleccionada en el desplegable:** `<-[:ACTED_IN]-`

**Solution**

In the graph, the `:ACTED_IN` relationship always goes **from** a `:Person` node **to** a `:Movie` node.

As the `:Movie` node is defined as the first node in the pattern, the answer is `<-[:ACTED_IN]-`.

```cypher

MATCH (m:Movie)<-[:ACTED_IN]-(p:Person)

RETURN m.title, p.name

```

### Question 2 of 2 2. Query using a pattern (Completed)

There is a `DIRECTED` relationship between the *Person* nodes and the *Movie* nodes - it represents the people who directed the movies.

Which `MATCH` clauses will return the names of people who directed movies? (Select all that apply)

*Select all that apply.*

**Opciones:**

- MATCH (m:Movie)-[:DIRECTED]->(p:Person) RETURN p.name
- MATCH (m:Movie)<-[:DIRECTED]-(p) RETURN p.name ✓
- MATCH (m:Movie)<-[:DIRECTED]-(p:Person) RETURN p.name ✓
- MATCH (m:Movie)--(p:Person) RETURN p.name

**Solution**

The two options below are valid options for finding the people who directed movies:

`MATCH (m:Movie)<-[:DIRECTED]-(p:Person) RETURN p.name`

`MATCH (m:Movie)<-[:DIRECTED]-(p) RETURN p.name`

The following query, will return the directors but because the relationship type or direction type is not defined, you will receive *all* people connected to that movie, including anyone who acted in the movie through the `:ACTED_IN` relationship.

`MATCH (m:Movie {title: 'The Matrix'})--(p:Person) RETURN p.name`

The following query won't return any results because the direction of the relationship is defined as `->` instead of `<-`.

`MATCH (m:Movie)-[:DIRECTED]->(p:Person) RETURN p.name`
