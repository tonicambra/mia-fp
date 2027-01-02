## Check your understanding

### Question 1 of 3 1. Read data (Completed)

Which Cypher clause do you use to read data from Neo4j?

**Opciones:**

- FROM
- FIND
- MATCH ✓
- SELECT

**Solution**

You use the `MATCH` clause to define the pattern in the graph that you would like to search for.

### Question 2 of 3 2. Filtering (Completed)

What Cypher keyword can you use to filter the nodes retrieved during the execution of a `MATCH` clause?

**Opciones:**

- SELECT
- FROM
- FILTER
- WHERE ✓

**Solution**

Just like SQL, you use the `WHERE` clause to filter results in Cypher.

### Question 3 of 3 3. Retrieving a property (Completed)

We want to know what the tagline is for the movie, *The Matrix*.

Use the dropdown below to complete the query.

Once you have selected your option, click the **Check Answer** button to continue.

```cypher
MATCH (m:Movie)
WHERE m.title = 'The Matrix'
RETURN m.tagline
```

**Respuesta seleccionada en el desplegable:** `WHERE m.title = 'The Matrix'`

**Solution**

The `:Movie` node is aliased with `m`, and we are looking for any nodes with the `title` property equal to **The Matrix**.

Therefore, the answer will be `WHERE m.title = 'The Matrix'`.
