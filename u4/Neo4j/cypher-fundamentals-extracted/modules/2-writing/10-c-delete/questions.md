## Check your understanding

### Verification Validate Results (Completed)

Once you have run the query, click the **Verify** button and we will check the database for you.

```cypher
MATCH (p:Person {name: "Emil Eifrem"})
DETACH DELETE p
```

**Solution**

The following query will find any `:Person` node with the name *Emil Eifrem* and then use the `DETACH DELETE` clause to remove each node and any relationships into our out from the node.

```cypher
MATCH (p:Person {name: "Emil Eifrem"})
DETACH DELETE p
```
