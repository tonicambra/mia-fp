## Check your understanding

### Question 1 of 2 Node Labels (Completed)

Which of the following are **node labels** that are used in the Movie recommendations graph?

*Select all that apply.*

**Opciones:**

- DIRECTED
- Person ✓
- ACTED_IN
- Movie ✓

**Solution**

The graph has `Person` and `Movie` **node** labels.

`ACTED_IN` and `DIRECTED` are **types** of relationship used to connect people to movies.

### Question 2 of 2 Build a query to find a person (Completed)

Arrange the fragments to build a query that returns the `Person` node whose `name` is 'Tom Hanks'.

**Orden de la respuesta:**

1. MATCH (p:Person)
2. WHERE p.name = 'Tom Hanks'
3. RETURN p

**Solution**

You `MATCH` the `Person` pattern, filter the results with `WHERE p.name = 'Tom Hanks'`, then `RETURN p`. `CREATE` writes new data and is not used to read existing nodes, so it stays in the bank.
