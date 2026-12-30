# Creating Nodes

In this lesson you will learn how to write [Cypher](/glossary/cypher) code to create [nodes](/glossary/node) in the graph.

Using the Movies [data model](/glossary/data-model), you will create and execute Cypher code to create actors and movies in our graph.

We use the `MERGE` keyword to create a *[pattern](/glossary/pattern)* in the database.

After the `MERGE` keyword, we specify the pattern that we want to create. Usually this will be a single node or a [relationship](/glossary/relationship) between two nodes.

### Creating a node

Suppose we want to create a node to represent *Michael Caine*. Run this Cypher code to create the node.

```cypher
MERGE (p:Person {name: 'Michael Caine'})
```

It creates a single node in the graph. Note that when you use `MERGE` to create a node, you must specify at least one [property](/glossary/property) that will be the unique primary key for the node.

Verify that the node was created.

```cypher
MATCH (p:Person {name: 'Michael Caine'})
RETURN p
```

### Executing multiple Cypher clauses

We can also chain multiple `MERGE` clauses together within a single Cypher code block.

```cypher
MERGE (p:Person {name: 'Katie Holmes'})
MERGE (m:Movie {title: 'The Dark Knight'})
RETURN p, m
```

This code creates two nodes, each with a primary key property. Because we have specified the variables *p* and *m*, we can use them in the code to return the created nodes.

### Using `CREATE` instead of `MERGE` to create nodes

Cypher has a `CREATE` clause you can use for creating nodes. The benefit of using `CREATE` is that it does not look up the primary key before adding the node. You can use `CREATE` if you are sure your data is clean and you want greater speed during import. We use `MERGE` in this training because it eliminates duplication of nodes.

### Create Your Movie Node

Now let's create a node for Arrival in the graph.

Your favourite movie

```cypher
MERGE (m:Movie {title: "Arrival"})
RETURN m
```

Save and Run

This creates a `:Movie` node with your film's title. Since we use `MERGE`, running it again is safe — it will find the existing node rather than creating a duplicate.

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** crear nodos `Person` y `Movie` con `MERGE` y comprobarlos con `MATCH ... RETURN`.
- **Bloques Cypher ejecutables:** 3 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 4 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 2 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
