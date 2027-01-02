## Check your understanding

### Question 1 of 3 1. Creating, adding, removing properties (Completed)

Suppose you have a reference to a node. What keyword do you use to create, update, or remove a property of the referenced node?

**Opciones:**

- SET ✓
- UPDATE
- INSERT
- UPDATE PROPERTY

**Solution**

You use the `SET` clause to set a value to null in the graph.

### Question 2 of 3 2. Creating properties (Completed)

What are the ways that you can add a property to a node or relationship?

*Select all that apply.*

**Opciones:**

- Use the ADD PROPERTY clause if you have a reference to the node or relationship.
- Use the SET clause if you have a reference to the node or relationship. ✓
- Create an index for it by its property key.
- When you create it using MERGE where you specify the property in braces {..}. ✓

**Solution**

There are two ways to set property values in Cypher:

1. Specify the property values in the `{..}` when you create the node or relationship.
2. Use the `SET` clause to set values to a reference to the node or relationship.

You do not create an index to set property values.

There is no `ADD PROPERTY` clause in Cypher.

### Question 3 of 3 3. Removing properties (Completed)

Suppose we want to remove all *tagline* properties from all *Movie* nodes in the graph.

Use the dropdown below to complete the code.

```cypher
MATCH (m:Movie)
`REMOVE m.tagline`
RETURN  m
```

**Respuesta seleccionada en el desplegable:** ``REMOVE m.tagline``

**Solution**

`REMOVE m.tagline` is the correct answer. We have a reference to the Movie node so we can use the `REMOVE` clause to remove the property.

`REMOVE tagline` is incorrect, because we do not have a reference to the node.

There is no `DELETE` clause in Cypher.
