## Check your understanding

### Question 1 of 2 Which movie is Emil's favorite? (Completed)

This Cypher statement returns the roles and movies 'Tom Hanks' has acted in.

You will need to modify it to use the `name` '`Emil
Eifrem`'.

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Tom Hanks'
RETURN p.name AS person, m.title AS title, r.role AS role
```

What movie is returned?

**Opciones:**

- Matrix, The ✓
- Back to the Future
- Blade Runner
- Gravity

**Solution**

You can use the following query to find the title of the Movie that Emil is listed as acted in.

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Emil Eifrem'
RETURN p.name AS person, m.title AS title, r.role AS role
```

Click the **Run** button to reveal the answer in the Query pane.

### Question 2 of 2 Build a pattern matching query (Completed)

Arrange the fragments to return the titles of the movies that 'Emil Eifrem' has acted in.

**Orden de la respuesta:**

1. MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
2. WHERE p.name = 'Emil Eifrem'
3. RETURN m.title

**Solution**

The `ACTED_IN` relationship points from a `Person` to a `Movie`, so the pattern is `(p:Person)-[:ACTED_IN]->(m:Movie)`. Filter by the person's `name`, then return the movie `title`. The fragment with the reversed arrow is a distractor.
