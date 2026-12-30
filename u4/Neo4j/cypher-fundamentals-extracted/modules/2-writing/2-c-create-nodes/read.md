# Creating a Node

In this challenge, you will create a new [node](/glossary/node) for an actor not in the database, `Daniel Kaluuya`.

### Create a new Person node for Daniel Kaluuya

Replace the `?????` with the correct [Cypher](/glossary/cypher) to create a new `Person` node with the `name` [property](/glossary/property) of `Daniel Kaluuya`.

```cypher
MERGE (p:????? {name: '?????'})
```

You can validate the node has been created using MATCH and filtering for the `name` property of `Daniel Kaluuya`.

```cypher
MATCH (p:Person {name: 'Daniel Kaluuya'})
RETURN p
```

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** crear el nodo `Person` de *Daniel Kaluuya* sustituyendo los marcadores `?????` y validarlo con el botón **Verify**.
- **Bloques Cypher ejecutables:** 2 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 2 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
