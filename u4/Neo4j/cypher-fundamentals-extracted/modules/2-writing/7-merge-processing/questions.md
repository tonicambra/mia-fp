## Check your understanding

### Question 1 of 2 1. `MERGE` processing (Completed)

If there are no nodes in the graph, what would this Cypher statement do?

```cypher
MERGE (p:Person {name: 'Lucille Ball'})-[:ACTED_IN]->(m:Movie {title:
'Forever, Darling'})
```

```cypher
MERGE (p:Person {name: 'Lucille Ball'})-[:ACTED_IN]->(m:Movie {title:
'Forever, Darling'})
```

**Opciones:**

- It creates two nodes and no relationship.
- It does not modify the graph.
- It creates two nodes and one relationship. ✓
- It creates one relationship and no nodes.

**Solution**

It creates two nodes and one relationship.

This code will try to find the *Person* node for Lucile Ball. Since this graph has no *Person* node for Lucile Ball, it will create it. It will also try to find the *Movie* node for Forever Darling. It will not find it and create the Movie node. It will then create the relationship between the two newly-created nodes.

### Question 2 of 2 2. Update an existing node in the graph (Completed)

Our graph has a *Person* node for *Lucille Ball*.

Suppose we want to add the year that *Lucille Ball* was born to this node.

The *Person* node for *Lucille Ball* has only the *name* property set to *Lucille Ball*.

How can we update this code to include her birth year of 1911?

Use the dropdown below to complete the code.

```cypher
MERGE (p:Person {name: 'Lucille Ball'})
`ON MATCH`
SET p.born = 1911
RETURN p
```

**Respuesta seleccionada en el desplegable:** ``ON MATCH``

**Solution**

`ON MATCH` is the correct answer. We want the property set when the Lucille Ball node is found in the graph.

You use `ON CREATE` for behavior to execute if the node is created.

There are no `ON UPDATE` or `ON FOUND` clauses in Cypher.
