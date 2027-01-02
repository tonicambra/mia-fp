# Merge Processing

You have learned that you can use `MERGE` to create [nodes](/glossary/node) and [relationships](/glossary/relationship) in the graph. `MERGE` operations work by first trying to find a [pattern](/glossary/pattern) in the graph. If the pattern is found then the data already exists and is not created. If the pattern is not found, then the data can be created.

### Customizing `MERGE` behavior

You can also specify behavior at runtime that enables you to set [properties](/glossary/property) when the node is created or when the node is found. We can use the `ON CREATE SET` or `ON MATCH SET` conditions, or the `SET` keywords to set any additional properties.

In this example, if the *Person* node for *McKenna Grace* does not exist, it is created and the *createdAt* property is set. If the node is found, then the *updatedAt* property is set. In both cases, the *born* property is set.

### ON CREATE and ON MATCH Example

Run this [Cypher](/glossary/cypher) code at least 2 times to observe what properties are set. You can see the properties in table view.

```cypher
MERGE (p:Person {name: 'McKenna Grace'})

ON CREATE SET p.createdAt = datetime()

ON MATCH SET p.updatedAt = datetime()

SET p.born = 2006

RETURN p
```

### Setting multiple properties

If you want to set multiple properties for an `ON CREATE SET` or `ON MATCH SET` clause, you separate them by commas.

For example:

```cypher
ON CREATE SET
  m.released = 2020, m.tagline = 'A great ride!'
```

### Merging with relationships

You can use `MERGE` to create nodes or relationships:

Run this Cypher code:

```cypher
MERGE (p:Person {name: 'Michael Caine'})

MERGE (m:Movie {title: 'The Cider House Rules'})

MERGE (p)-[:ACTED_IN]->(m)
```

### Single Clause MERGE with Relationships

Another way your can create these nodes and relationship is as follows:

```cypher
MERGE (p:Person {name: 'Michael Caine'})-[:ACTED_IN]->(m:Movie {title: 'The Cider House Rules'})
RETURN p, m
```

### Single Clause MERGE with Relationships Explained

Here is what happens in the query processor:

1. Neo4j will attempt to find a *Person* node with the name *Michael Caine*.
2. If it does not exist, it creates the node.
3. Then, it will attempt to expand the *ACTED_IN* relationships in the graph for this node.
4. If there are any *ACTED_IN* relationships from this node, it looks for a Movie with the title 'The Cider House Rules'.
5. If there is no node for the Movie, it creates the node.
6. If there is no relationship between the two nodes, it then creates the *ACTED_IN* relationship between them.

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** usar `MERGE ... ON CREATE SET` y `ON MATCH SET` para distinguir creación y actualización con `datetime()`.
- **Bloques Cypher ejecutables:** 4 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 4 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 2 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
