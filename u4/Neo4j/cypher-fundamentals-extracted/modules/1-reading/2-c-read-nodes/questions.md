## Check your understanding

### Question 1 When was Kevin Bacon born? (Completed)

Complete the Cypher query to find the year that `Kevin
Bacon` was born.

This value is stored in the `born` property.

Replace the `?????` with the correct Cypher to find the year `Kevin Bacon` was `born`.

```cypher
MATCH (p:Person {name: "?????"})
RETURN p.?????
```

Select the correct year:

```cypher
MATCH (p:Person {name: "?????"})
RETURN p.?????
```

**Opciones:**

- 1958 ✓
- 1962
- 1966
- 1954

**Solution**

To find the answer, run the following query:

```cypher
MATCH (p:Person {name: "Kevin Bacon"})
RETURN p.born
```

This query will return `1958`, the `born` property of the `(:Person)` node with the `name` property of `Kevin Bacon`.
