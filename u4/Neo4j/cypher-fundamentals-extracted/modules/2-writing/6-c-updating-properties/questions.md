## Check your understanding

### Verification Validate Results (Completed)

Once you have run the query, click the **Verify** button and we will check the database for you.

```cypher
MATCH (m:Movie {title: 'Get Out'})
SET  m.tagline = 'Gripping, scary, witty and timely!',
     m.released = 2017
```

**Solution**

You can run the following query to set the tagline and released properties for *Get Out*.

```cypher
MATCH (m:Movie {title: 'Get Out'})
SET  m.tagline = 'Gripping, scary, witty and timely!',
     m.released = 2017
```
