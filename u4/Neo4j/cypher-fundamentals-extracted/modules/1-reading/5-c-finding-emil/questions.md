## Check your understanding

### Question 1 Which movie has Emil Eifrem acted in? (Completed)

Update this Cypher query to only find movies that `Emil
Eifrem` has acted in.

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
RETURN m.title
```

Select the title of the movie:

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
RETURN m.title
```

**Opciones:**

- The Birdcage
- The Matrix ✓
- Cloud Atlas
- Hoffa

**Solution**

You can use the following query to find the title of the Movie that Emil is listed as acted in.

```cypher
MATCH (p:Person {name: "Emil Eifrem"})-[:ACTED_IN]->(m:Movie)
RETURN m.title
```

The answer is *The Matrix*.
