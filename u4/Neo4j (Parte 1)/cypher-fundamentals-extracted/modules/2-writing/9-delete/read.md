# Deleting Data

In a Neo4j database you can delete:

- [Nodes](/glossary/node)
- [Relationships](/glossary/relationship)
- [Properties](/glossary/property)
- [Labels](/glossary/label)

To delete any data in the database, you must first retrieve it, then you can delete it.

You have already learned how to remove or delete properties from nodes or relationships.

### Deleting a node

Suppose you have created a *Person* node for *Jane Doe*.

Run this [Cypher](/glossary/cypher) code to create the node:

```cypher
MERGE (p:Person {name: 'Jane Doe'})
```

You delete this node as follows where you first retrieve the node. Then with a reference to the node you can delete it.

```cypher
MATCH (p:Person {name: 'Jane Doe'})
DELETE p
```

### Deleting a relationship

Suppose we had our *Jane Doe* node again where she was added as an actor in the movie, *The Matrix*. Run this code to create the node and the relationship.

```cypher
MATCH (m:Movie {title: 'The Matrix'})
MERGE (p:Person {name: 'Jane Doe'})
MERGE (p)-[:ACTED_IN]->(m)
RETURN p, m
```

This code creates one node and the relationship from *Jane Doe* to *The Matrix*.

### Removing Only the Relationship

To leave the *Jane Doe* node in the graph, but remove the relationship we retrieve the relationship and delete it.

```cypher
MATCH (p:Person {name: 'Jane Doe'})-[r:ACTED_IN]->(m:Movie {title: 'The Matrix'})
DELETE r
RETURN p, m
```

### Cannot Delete Nodes with Relationships

Run this Cypher code that recreates the relationship:

```cypher
MATCH (p:Person {name: 'Jane Doe'})
MATCH (m:Movie {title: 'The Matrix'})
MERGE (p)-[:ACTED_IN]->(m)
RETURN p, m
```

### Try to Delete a Node with Relationships

If we attempt to delete the *Jane Doe* node, we will receive an error because it has relationships in the graph.

Try running this Cypher code:

```cypher
MATCH (p:Person {name: 'Jane Doe'})
DELETE p
```

You should receive an error. Neo4j prevents orphaned relationships in the graph.

### Deleting a node and its relationships

Neo4j provides a feature where you cannot delete a node if it has incoming or outgoing relationships. This prevents the graph from having orphaned relationships.

Run this Cypher code:

```cypher
MATCH (p:Person {name: 'Jane Doe'})
DETACH DELETE p
```

This code deletes the relationship and the *Person* node.

### Deleting all nodes and relationships

You can also delete all nodes and relationships in a database with this code.

Keep Data for Next Challenge

Do NOT delete all nodes and relationships in the graph as you need them for the next challenge!

```cypher
MATCH (n)
DETACH DELETE n
```

Use with Caution on Large Databases

You should only do this on relatively small databases as trying to do this on a large database will exhaust memory.

### Deleting labels

A best practice is to have at least one label for a node.

Run this Cypher code to create this Person node in the graph:

```cypher
MERGE (p:Person {name: 'Jane Doe'})
RETURN p
```

Next, run this code to add a new label to this node:

```cypher
MATCH (p:Person {name: 'Jane Doe'})
SET p:Developer
RETURN p
```

### Removing Labels

To remove the newly-added label, Developer, you use the `REMOVE` clause. Run this code:

```cypher
MATCH (p:Person {name: 'Jane Doe'})
REMOVE p:Developer
RETURN p
```

The Jane Doe node has two labels, Person and Developer. You can use a `MATCH` to find that node.

Note that you could have specified `MATCH (p:Developer {name: 'Jane Doe'})` or `MATCH (p:Person:Developer {name: 'Jane Doe'})` to find the same node. Once we have a reference to that node, we can remove the label with the `REMOVE` clause.

### Cleanup and Listing Labels

And finally, delete the Jane Doe node by running this code:

```cypher
MATCH (p:Person {name: 'Jane Doe'})
DETACH DELETE p
```

Note that `DELETE p` would also work in this case since we have not created any relationships.

### Retrieving Labels

You can find out what labels exist in the graph with this code:

```cypher
CALL db.labels()
```

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** borrar relaciones con `DELETE r` y nodos con `DELETE p`, teniendo en cuenta las dependencias del grafo.
- **Bloques Cypher ejecutables:** 13 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 13 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 2 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
