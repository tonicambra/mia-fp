# Creating Relationships

In this lesson you will learn how to write [Cypher](/glossary/cypher) clauses to create [relationships](/glossary/relationship) between existing [nodes](/glossary/node) in the graph.

Just like you can use `MERGE` to create nodes in the graph, you use `MERGE` to create relationships between two nodes. First you must have references to the two nodes you will be creating the relationship for. When you create a relationship between two nodes, it must have:

- Type
- Direction

### Using MERGE to Create Relationships

If the *Person* and *Movie* nodes both already exist, we can find them using a `MATCH` clause before creating the relationship between them.

```cypher
MATCH (p:Person {name: 'Michael Caine'})
MATCH (m:Movie {title: 'The Dark Knight'})
MERGE (p)-[:ACTED_IN]->(m)
```

Here we find the two nodes that we want to create the relationship between. Then we use the reference to the found nodes to create the *ACTED_IN* relationship.

### Verifying the Relationship

We can confirm that this relationship exists as follows:

```cypher
MATCH (p:Person {name: 'Michael Caine'})-[a:ACTED_IN]-(m:Movie {title: 'The Dark Knight'})
RETURN p, a, m
```

Notice also that you need not specify direction in the `MATCH` [pattern](/glossary/pattern) since the query engine will look for all nodes that are connected, regardless of the direction of the relationship.

### Relationship Direction Matters

For example, if we specified this relationship pattern:

```cypher
MATCH (p:Person {name: 'Michael Caine'})<-[a:ACTED_IN]-(m:Movie {title: 'The Dark Knight'})
RETURN p, a, m
```

This query returns no nodes since there are no nodes with the *ACTED_IN* relationship to *Person* nodes in the graph.

### Creating nodes and relationships using multiple clauses

We can also chain multiple `MERGE` clauses together within a single Cypher code block.

```cypher
MERGE (p:Person {name: 'Chadwick Boseman'})
MERGE (m:Movie {title: 'Black Panther'})
MERGE (p)-[:ACTED_IN]-(m)
```

This code creates two nodes and a relationship between them. Because we have specified the variables *p* and *m*, we can use them in the code to create the relationship between the two nodes.

### Relationship Direction Defaults

Relationship Direction Defaults

Note that in this `MERGE` clause where we create the relationships, we did not specify the direction of the relationship. By default, if you do not specify the direction when you create the relationship, it will always be assumed left-to-right.

We can confirm that this relationship exists as follows:

```cypher
MATCH (p:Person {name: 'Chadwick Boseman'})-[a:ACTED_IN]-(m:Movie {title: 'Black Panther'})
RETURN p, a, m
```

### Using `MERGE` to create nodes and a relationship in single clause

What `MERGE` does is create the node or relationship if it does not exist in the graph.

This code successfully creates the nodes and relationship:

```cypher
MERGE (p:Person {name: 'Emily Blunt'})-[a:ACTED_IN]->(m:Movie {title: 'A Quiet Place'})
RETURN p, a, m
```

You can execute this Cypher code multiple times and it will not create any new nodes or relationships.

### Connect Yourself to Your Movie

Now connect yourself to your favorite movie in the graph. Fill in your details below, then click **Save and Run** to create the relationship.

Your name

Your favourite movie

Your rating (1–5)

```cypher
MERGE (m:Movie {title: "Arrival"})
MERGE (p:Person {name: "Toni"})
MERGE (p)-[r:RATED]->(m)
SET r.rating = 5
RETURN p, r, m
```

Save and Run

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** enlazar actores y películas con `MERGE (p)-[:ACTED_IN]->(m)` y comprobar dirección y propiedades de las relaciones.
- **Bloques Cypher ejecutables:** 6 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 7 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 3 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
