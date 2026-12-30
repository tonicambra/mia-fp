## Check your understanding

### Verification Validate Results (Completed)

Once you have created the node, click the **Verify** button to check the database and continue.

```cypher
MERGE (p:Person {name: 'Daniel Kaluuya'})
```

**Solution**

To create the Person node you can either use the `CREATE` or `MERGE` keywords.

The `MERGE` statement in the query below will only create the node if it does not already exist in the graph.

Run this Cypher query to create a Person node for Daniel Kaluuya:

```cypher
MERGE (p:Person {name: 'Daniel Kaluuya'})
```
