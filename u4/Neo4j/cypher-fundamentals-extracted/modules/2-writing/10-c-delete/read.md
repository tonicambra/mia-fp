# Deleting Emil

`Emil Eifrem` is not really an actor! We no longer want him in the database.

You task is to write the code to delete his [node](/glossary/node) in the graph.

You can see the node by running the following code:

```cypher
MATCH (e:Person {name: "Emil Eifrem"})-[]->(n)
RETURN e, n
```

Note that the node has [relationships](/glossary/relationship) to other nodes in the graph. The relationships will also need to be deleted.

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** localizar todos los enlaces de *Emil Eifrem* antes de eliminar el nodo.
- **Bloques Cypher ejecutables:** 1 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 1 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
