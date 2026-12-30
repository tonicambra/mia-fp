## Check your understanding

### Question 1 Who directed the movie Cloud Atlas? (Completed)

Complete the Cypher query to find who directed the movie *Cloud Atlas*.

Replace the `?????` with the correct Cypher to:

1. `MATCH` using the `DIRECTED` relationship between `(:Person)` and `(:Movie)` nodes.
2. `RETURN` the `name` property of the `(:Person)` nodes.

```cypher
MATCH (m:Movie {title: "Cloud Atlas"})<-[:?????]-(p:?????)
RETURN p.?????
```

Select all the directors that apply:

```cypher
MATCH (m:Movie {title: "Cloud Atlas"})<-[:?????]-(p:?????)
RETURN p.?????
```

*Select all that apply.*

**Opciones:**

- Robert Zemeckis
- Tom Tykwer ✓
- Lilly Wachowski ✓
- Lana Wachowski ✓

**Solution**

You can use the following query to find who directed *Cloud Atlas*:

```cypher
MATCH (m:Movie {title: "Cloud Atlas"} )<-[:DIRECTED]-(p:Person)
RETURN p.name
```

The directors of *Cloud Atlas* are:

- Tom Tykwer
- Lana Wachowski
- Lilly Wachowski
