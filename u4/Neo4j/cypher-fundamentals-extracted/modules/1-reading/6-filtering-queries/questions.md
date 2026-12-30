## Check your understanding

### Question 1 of 2 1. Filtering a value in a list (Completed)

Suppose you want to retrieve all movies that have a *released* property value that is 2000, 2002, 2004, 2006, or 2008. Here is an incomplete Cypher example to return the *title* property values of all movies released in these years.

What keyword do you specify in the `WHERE` clause?

Once you have selected your option, click the **Check Results** query button to continue.

```cypher
MATCH (m:Movie)
WHERE m.released IN [2000, 2002, 2004, 2006, 2008]
RETURN m.title
```

**Respuesta seleccionada en el desplegable:** `IN`

**Solution**

To check that a value is contained within a list, you use the `IN` predicate.

```cypher
MATCH (m:Movie)
WHERE m.released IN [2000, 2002, 2004, 2006, 2008]
RETURN m.title
```

### Question 2 of 2 2. Finding people born in the seventies. (Completed)

We want to write a `MATCH` clause to retrieve all *Person* nodes for people born in the years 1970 to 1979.

Select **all** `WHERE` clause that will filter this query properly:

```text
MATCH (a:Person)
RETURN a.name, a.born
```

```text
MATCH (a:Person)
RETURN a.name, a.born
```

*Select all that apply.*

**Opciones:**

- WHERE 1970 <= a.born < 1980 ✓
- WHERE a.born IN [1970,1971,1972,1973,1974,1975,1976,1977,1978,1979] ✓
- WHERE a.born >= 1970 AND a.born < 1980 ✓
- WHERE a.born = 1970 OR a.born = 1979

**Solution**

The following answers are the recommended ways of finding a number between two values:

`WHERE a.born >= 1970 AND a.born < 1980`

`WHERE 1970 <= a.born < 1980`

This answer is also correct, but the above methods are more efficient:

`WHERE a.born IN [1970,1971,1972,1973,1974,1975,1976,1977,1978,1979]`

This answer is incorrect, as the predicate is looking for a range of numbers, not just 1970 or 1979.

`WHERE a.born = 1970 OR a.born = 1979`
