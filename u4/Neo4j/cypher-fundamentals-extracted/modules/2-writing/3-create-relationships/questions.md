## Check your understanding

### Question 1 of 3 1. Creating relationships (Completed)

From what you have learned thus far, what clause do you use to create a relationship?

**Opciones:**

- ADD RELATIONSHIP
- MATCH
- MERGE ✓
- ADD

**Solution**

You use the `MERGE` clause when you have a reference to the from node and the to node.

It prevents you from creating duplicate relationships between nodes.

### Question 2 of 3 2. Using `MERGE` for relationships (Completed)

Suppose you want to create the *LIKES* relationship between a reference to a node *a*, and a reference to a node *b* where the direction of the relationship is from *a* to *b*.

Which statements below will create the *LIKES* relationship from *a* to *b*?

*Select all that apply.*

**Opciones:**

- MERGE (a)-[:LIKES]->(b) ✓
- MERGE (a)-[LIKES]-(b)
- MERGE (a)-[LIKES]->(b)
- MERGE (a)-[:LIKES]-(b) ✓

**Solution**

`MERGE (a)-[:LIKES]->(b)` is correct where you are explicitly specifying the direction of the relationship between *a* and *b*.

`MERGE (a)-[:LIKES]-(b)` is also correct since direction of the relationship created between *a* and *b*, by default, is left to right.

These answers are incorrect, because the ":" must precede the relationship type:

`MERGE (a)-[LIKES]->(b)`

`MERGE (a)-[LIKES]-(b)`

### Question 3 of 3 3. Create relationship between two existing nodes (Completed)

Suppose our graph has a *Person* node for *Lucille Ball* and a *Movie* node for *Mame*.

How do we create the *ACTED_IN* relationship between these two nodes?

Use the dropdown below to complete the code.

Once you have selected your option, click the **Check Results** query button to continue.

```cypher
MERGE (p:Person {name: 'Lucille Ball'})
-[:ACTED_IN]->
(m:Movie {title: 'Mame'})
RETURN p, m
```

**Respuesta seleccionada en el desplegable:** `-[:ACTED_IN]->`

**Solution**

The answer is `-[:ACTED_IN]->`.

Person nodes may have one or more *outgoing* `ACTED_IN` relationships to a Movie node.
