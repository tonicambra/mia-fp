## Check your understanding

### Question 1 What actors in the movie As Good as It Gets were born after 1960? (Completed)

Complete the `WHERE` clause in this query to filter for the movie `title` `As Good as It Gets` and for actors `born` after `1960`.

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
WHERE
RETURN p.name
```

Select all the actors born after 1960:

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
WHERE
RETURN p.name
```

*Select all that apply.*

**Opciones:**

- Greg Kinnear ✓
- Helen Hunt ✓
- Jack Nicholson
- Cuba Gooding Jr. ✓

**Solution**

You can run the following query to find the answer:

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
WHERE m.title = 'As Good as It Gets' AND p.born > 1960
RETURN p.name
```

The actors born after 1960 are Helen Hunt, Greg Kinnear, and Cuba Gooding Jr.
