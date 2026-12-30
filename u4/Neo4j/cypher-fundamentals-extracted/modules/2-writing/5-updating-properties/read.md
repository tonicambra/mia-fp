# Updating Properties

In this lesson you will learn how to write [Cypher](/glossary/cypher) code to update [properties](/glossary/property) of [nodes](/glossary/node) and [relationships](/glossary/relationship).

### Adding properties for a node or relationship

There are two ways that you can set a property for a node or relationship.

#### 1. Inline as part of the `MERGE` clause

You have already seen how to create the primary key property for a node. You can also set a property for a relationship inline as follows:

```cypher
MATCH (p:Person {name: 'Michael Caine'})
MERGE (m:Movie {title: 'Batman Begins'})
MERGE (p)-[:ACTED_IN {roles: ['Alfred Penny']}]->(m)
RETURN p,m
```

### Inline Property Setting Explained

- In this code, the actor, *Michael Caine* exists but the movie, *Batman Begins* does not.
- We find the *Person* node and we create the *Movie* node.
- Then, we create the *ACTED_IN* relationship between the *Michael Caine* node and the newly-created *Batman Begins* node. And we set the *roles* property for this relationship to an array of values - containing one value, *Alfred Penny*.
- Notice that for inline property setting, we use the JSON-style of adding the property key/value pairs in braces `{ .. }`, just like we did when we specified the property for the node.

### Using the `SET` keyword

We also have the option to use the `SET` keyword for setting a property value. In the context of particular `MERGE` or `MATCH` clause where you have defined a variable to reference the node or relationship, you can set property values.

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Michael Caine' AND m.title = 'The Dark Knight'
SET r.roles = ['Alfred Penny']
RETURN p, r, m
```

### Setting multiple properties

If you need to set multiple properties, you separate them with a comma (,). For example:

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Michael Caine' AND m.title = 'The Dark Knight'
SET r.roles = ['Alfred Penny'], m.released = 2008
RETURN p, r, m
```

### Updating properties

If you have a reference to a node or relationship, you can also use `SET` to modify the property. For example, if we wanted to modify *Michael Caine's* role to be something different, we could do the following:

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Michael Caine' AND m.title = 'The Dark Knight'
SET r.roles = ['Mr. Alfred Penny']
RETURN p, r, m
```

### Removing properties

You can remove or delete a property from a node or relationship by using the `REMOVE` keyword, or setting the property to `null`.

Here we remove the roles property of this relationship:

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Michael Caine' AND m.title = 'The Dark Knight'
REMOVE r.roles
RETURN p, r, m
```

### Alternative: Setting to null

Here we remove the *born* property from an actor by setting it to `null`:

```cypher
MATCH (p:Person)
WHERE p.name = 'Gene Hackman'
SET p.born = null
RETURN p
```

Protecting Primary Key Properties

You should never remove the property that is used as the primary key for a node.

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** añadir, actualizar y borrar propiedades en nodos y relaciones con `SET` y `REMOVE`.
- **Bloques Cypher ejecutables:** 6 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 6 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 3 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
