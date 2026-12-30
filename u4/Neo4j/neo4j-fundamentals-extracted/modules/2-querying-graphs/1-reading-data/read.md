# Reading Graphs

### Using Cypher

You can use the query language [Cypher](/glossary/cypher) to interact with a Neo4j graph database.

You are going to use Cypher to explore a graph database containing:

- Movies, actors and directors from [The Movie Database (TMDB)](https://www.themoviedb.org/).
- Movie ratings by users of the website.

The graph contains `Person` and `Movie` [nodes](/glossary/node). Each of `Person` node may have one or more outgoing `ACTED_IN` and `DIRECTED` [relationships](/glossary/relationship) to a `Movie` node.

![Movie and Genre nodes connected by IN_GENRE and RATED relationships.](images/schema-simple-2.png)

Movies are categorized into one or more genres, for example, Adventure, Animation, and, Comedy. `Movie` nodes are connected to `Genre` nodes by an `IN_GENRE` relationship.

![User and Movie nodes connected by RATED relationships.](images/schema-simple-3.png)

The graph also contains five `User` nodes and 162 movie ratings. `User` nodes are connected to `Movie` nodes by a `RATED` relationship.

![User and Movie nodes with rating relationships.](images/schema-simple-4.png)

### Explore the Graph

A Neo4j instance has been created for you. You can run queries and experiment using the Query pane on the right hand-side.

#### People

Run the following Cypher statement to find a `Person` node with the `name` attribute 'Tom Hanks'.

```cypher
MATCH (n:Person)
WHERE n.name = 'Tom Hanks'
RETURN n
```

Each `Person` node has an unique `name` [property](/glossary/property), as well as other properties such as `bio` and `born`.

View the node properties by selecting the node.

![The Tom Hanks node connected to Movie nodes with ACTED_IN relationships](images/tom-hanks.png)

Expand the node's relationships by doubling click the node.

![Tom Hanks node with ACTED_IN and DIRECTED relationships to Movie nodes](images/tom-hanks-rels.svg)

You will see that there are `ACTED_IN` and `DIRECTED` relationships to `Movie` nodes.

#### Movies

Each `Movie` node has a unique `title` property, as well as other properties including `plot`, `released` and `url`.

Run the following Cypher statement to find the movie 'Toy Story' and the people who acted in the movie.

```cypher
MATCH (m:Movie)<-[r:ACTED_IN]-(p:Person)
WHERE m.title = 'Toy Story'
RETURN m, r, p
```

![The Toy Story Movie node and Person nodes connected by ACTED_IN relationships](images/toy-story-actors.svg)

The query uses the `[ACTED_IN]` relationship to find `Person` nodes who have a connection to the `Movie` node.

This Cypher statement uses the `[IN_GENRE]` relationship to find related `Genre` nodes.

```cypher
MATCH (m:Movie)-[r:IN_GENRE]->(g:Genre)
WHERE m.title = 'Toy Story'
RETURN m, r, g
```

![The Toy Story Movie node and Genre nodes connected by the IN_GENRE relationship](images/toy-story-genres.svg)

You can return tabular data by including the properties of the nodes.

```cypher
MATCH (m:Movie)-[r:IN_GENRE]->(g:Genre)
WHERE m.title = 'Toy Story'
RETURN m.title, g.name
```

Experiment with these queries. Try and find different movies and people, for example, the `Movie` node `Little Women` or the `Person` node `Sandra Bullock`.

#### User Ratings

Review this Cypher statement before running it and predict what graph will be returned.

```cypher
MATCH (u:User)-[r:RATED]->(m:Movie)
WHERE u.name = "Mr. Jason Love"
RETURN u, r, m
```

<details>
<summary>Click here to reveal the result</summary>

The statement returns all the movies that have been rated by the user "Mr. Jason Love".

![A single User node connected to Movie nodes by RATED relationships.](images/user-ratings.svg)

</details>

The **rating** the user has given for the movie is stored as a property on the `RATED` relationship.

Run this Cypher statement to return a table of movie ratings:

```cypher
MATCH (u:User)-[r:RATED]->(m:Movie)
WHERE u.name = "Mr. Jason Love"
RETURN u.name, r.rating, m.title ORDER BY m.title LIMIT 5
```

The properties are defined in the `RETURN`, for example `u.name` will return the `name` property of the `User` node.

| u.name | r.rating | m.title |
| --- | --- | --- |
| "Mr. Jason Love" | 3 | "Addams Family Values" |
| "Mr. Jason Love" | 3 | "Aladdin" |
| "Mr. Jason Love" | 5 | "Apollo 13" |
| "Mr. Jason Love" | 3 | "Aristocats, The" |
| "Mr. Jason Love" | 5 | "Batman" |

Remove `LIMIT 5` to return all 76 ratings for this user.

---

## Referencias al simulador online (entorno interactivo del curso)

- **Instancia Neo4j real en el navegador:** el curso crea una base de datos de películas (`Person`, `Movie`, `Genre`, `User`; TMDB + 162 valoraciones) sin instalación local.
- **Panel «Query» a la derecha (abierto por defecto):** 6 bloques `CYPHER` ejecutables con botón **Run** y resultados visualizados como **grafo** o **tabla**; consultas sobre Tom Hanks, Toy Story y «Mr. Jason Love».
- **Interacción con el grafo:** seleccionar un nodo para ver sus propiedades y **doble clic** para expandir sus relaciones (`ACTED_IN`, `DIRECTED`, `IN_GENRE`, `RATED`).
- **Desplegable «Click here to reveal the result»:** predict-and-reveal antes de ejecutar una consulta.
- **«Check your understanding»:** 2 preguntas (selección múltiple y ordenación de fragmentos de Cypher).
