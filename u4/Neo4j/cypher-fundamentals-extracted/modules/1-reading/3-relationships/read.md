# Finding Relationships

Our Goal

As a **movie fanatic**
 I would like to **find movies for a particular actor**
 So that I can **watch a movie this evening**

In the previous lesson, we used the `MATCH` clause to find the [node](/glossary/node) in our database that represented *Tom Hanks*.

```cypher
MATCH (p:Person {name: 'Tom Hanks'})
RETURN p
```

### Traversing Relationships

We can extend the [pattern](/glossary/pattern) in the `MATCH` clause to *[traverse](/glossary/traversal)* through all [relationships](/glossary/relationship) with a type of *ACTED_IN* to any node. Our domain model shows that the *ACTED_IN* relationship goes in an outgoing direction from the *Person* node so we can add the direction in our pattern. We often refer to this as a **traversal**.

```cypher:
MATCH (p:Person {name: 'Tom Hanks'})-[:ACTED_IN]->()
```

### Returning Related Nodes

Our [data model](/glossary/data-model) dictates that the node at the other end of that relationship will be *Movie* node, so we don't necessarily need to specify the *:Movie* [label](/glossary/label) in the node - instead we will use the variable *m*.

```cypher
MATCH (p:Person {name: 'Tom Hanks'})-[:ACTED_IN]->(m)
RETURN m.title
```

This code returns the titles of all movies that *Tom Hanks* acted in.

### Specifying Node Labels

If our graph had different labels, for example Television and *Movie* nodes this query would have returned all *Television* and *Movie* nodes that Tom Hanks acted in. That is, if we had multiple *types* of nodes at the end of the *ACTED_IN* relationships in our graph, we could make sure that we only return movies.

```cypher
MATCH (p:Person {name: 'Tom Hanks'})-[:ACTED_IN]->(m:Movie)
RETURN m.title
```

Because our graph only has *Movie* nodes that have incoming *ACTED_IN* relationships, this query returns the exact same results as the previous query.

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** recorrer relaciones `ACTED_IN` desde `Tom Hanks` mediante patrones con flecha y variables de relación.
- **Bloques Cypher ejecutables:** 3 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 4 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 2 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
