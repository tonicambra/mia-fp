## Check your understanding

### Verification Validate Results (Completed)

Once you have run the MERGE statement twice, click the **Verify** button and we will check the database for you.

```cypher
MERGE (m:Movie {title: 'Rocketman'})
ON CREATE SET m.createdAt = datetime()
ON MATCH SET m.updatedAt = datetime()
SET m.tagline = "The Only Way to Tell His Story is to live His Fantasy.",
    m.released = 2019
RETURN m
```

**Solution**

The following query uses a `MERGE` clause to find or create a `:Movie` node with the title *Rocketman*.

When initially created, the `createdAt` property will be set but the `updatedAt` property will be null.

If the node already exists, the `createdAt` property will not be set, but a `updatedAt` property will be set.

```cypher
MERGE (m:Movie {title: 'Rocketman'})
ON CREATE SET m.createdAt = datetime()
ON MATCH SET m.updatedAt = datetime()
SET m.tagline = "The Only Way to Tell His Story is to live His Fantasy.",
    m.released = 2019
RETURN m
```

You will need to run this query twice to see the `createdAt and`updatedAt` properties.
