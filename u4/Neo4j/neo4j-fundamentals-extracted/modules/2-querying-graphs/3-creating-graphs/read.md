# Creating Graphs

You have used the `MATCH` clause to find [patterns](/glossary/pattern) and read data from Neo4j.

In this lesson, you will learn how to create data.

### The `MERGE` Clause

To create nodes and relationships in the database, you use the `MERGE` clause.

You can use the `MERGE` clause to create a pattern in the database. `MERGE` will only create the pattern if it doesn't already exist.

#### Create a Movie node

Review this Cypher statement, that uses `MERGE` to create a new node:

```cypher
MERGE (m:Movie {title: "Arthur the King"})
SET m.released = datetime('2024-01-01')
RETURN m
```

You should be able to identify that:

- The `MERGE` clause is used.
- The pattern creates a node with the [label](/glossary/label) `Movie` - `(m:Movie)`
- The `title` is included as part of the pattern - `{title: "Arthur the King"}`
- A single [property](/glossary/property) `released` is set - `SET m.released = datetime('2024-01-01')`

Run the statement to create the new node.

![The new node that was just created](images/merge-node.png)

The new node is returned and you can view the set properties.

#### Create a RATED relationship

Relationships are created by expressing a pattern that connects two nodes.

Review this Cypher statement:

```cypher
MERGE (m:Movie {title: "Arthur the King"})
MERGE (u:User {name: "Adam"})
MERGE (u)-[r:RATED {rating: 5}]->(m)
RETURN u, r, m
```

The statement creates:

- A `Movie` node — `MERGE (m:Movie {title: "Arthur the King"})`.
- A `User` node — `MERGE (u:User {name: "Adam"})`.
- A `RATED` relationship between them, that has a `rating` property of `5` — `MERGE (u)-[r:RATED {rating: 5}]->(m)`.

Run the statement to create the nodes and relationship.

![The new nodes and relationship](images/merge-relationship.png)

Merging

MERGE uses the properties in the pattern to identify an existing node or relationship before creating it.

Running this query multiple times would only result in the nodes and relationship being created once. `MERGE` checks to see if the pattern exists before creating it.

### Create your own movie

The database is out of date - the latest movie is [Saving Mr. Banks](https://www.themoviedb.org/movie/140823-saving-mr-banks) which was released in December 2013.

<details>
<summary>Search for the most recent movies</summary>

Run this query to return movies order by the most recent release date:

```cypher
MATCH (m:Movie)
WHERE m.released IS NOT NULL
RETURN m.title AS title, m.url AS url, m.released AS released
ORDER BY released DESC LIMIT 5
```

| title | url | released |
| --- | --- | --- |
| "Saving Mr. Banks" | "https://themoviedb.org/movie/140823" | "2013-12-20" |
| "Toy Story of Terror" | "https://themoviedb.org/movie/213121" | "2013-10-16" |
| "Captain Phillips" | "https://themoviedb.org/movie/109424" | "2013-10-11" |
| "Cloud Atlas" | "https://themoviedb.org/movie/83542" | "2012-10-26" |
| "Extremely Loud and Incredibly Close" | "https://themoviedb.org/movie/64685" | "2012-01-20" |

</details>

Modify this query to add your favourite movie and a user rating

```cypher
MERGE (m:Movie {title: "Movie title", released: date('2026-01-01')})
MERGE (u:User {name: "User name"})
MERGE (u)-[r:RATED]->(m)
RETURN u, r, m
```

When you are ready continue to the next module.

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» activo** (lección opcional): 4 bloques `CYPHER` ejecutables con **Run** para escribir datos con `MERGE` y `SET` (película *Arthur the King*, usuario `Adam`, relación `RATED` y plantilla para crear nodos/relaciones propios).
- **Desplegable «Click here to reveal the result»** para comprobar el resultado esperado.
- Sin cuestionario autocomprobable.
