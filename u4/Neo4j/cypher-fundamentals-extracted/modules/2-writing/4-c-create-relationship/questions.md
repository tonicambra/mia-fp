## Check your understanding

### Verification Validate Results (Completed)

Once you have run the query, click the **Verify** button and we will check the database for you.

```cypher
MATCH (p:Person {name: 'Daniel Kaluuya'})
MERGE (m:Movie {title: 'Get Out'})
MERGE (p)-[:ACTED_IN]->(m)
```

**Solution**

You can run the following query to create the relationship between *Daniel Kaluuya* and *Get Out*:

```cypher
MATCH (p:Person {name: 'Daniel Kaluuya'})
MERGE (m:Movie {title: 'Get Out'})
MERGE (p)-[:ACTED_IN]->(m)
```
