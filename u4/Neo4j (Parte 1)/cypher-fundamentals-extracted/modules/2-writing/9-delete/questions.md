## Check your understanding

### Question 1 of 2 1. Delete an existing node in the graph (Completed)

Suppose we've decided that we do not want the actor *River Phoenix* in our database who may have relationships to movies in our database.

Complete the code below for removing this actor from the database.

Use the dropdown below to complete the code.

```cypher
MATCH (p:Person {name: 'River Phoenix'})
`DETACH DELETE p`
```

**Respuesta seleccionada en el desplegable:** ``DETACH DELETE p``

**Solution**

`DETACH DELETE p` is the correct answer.

If you were to attempt `DELETE p`, it would fail because it has relationships and Cypher prevents you from deleting nodes without first deleting its relationships.

There is no `REMOVE p` clause in Cypher.

### Question 2 of 2 2. Cleaning up graph (Completed)

Which Cypher code deletes all nodes and relationships from the graph?

**Opciones:**

- MATCH (n) DELETE n
- DELETE ALL
- DELETE NODES, RELATIONSHIPS
- MATCH (n) DETACH DELETE n ✓

**Solution**

`MATCH (n) DETACH DELETE n` is the correct answer as it first deletes relationships to/from a node, then the node.

`MATCH (n) DELETE n` will fail because you cannot delete nodes without first deleting the relationships.

There are no such clauses `DELETE NODES, RELATIONSHIPS` and `DELETE ALL` in Cypher.
