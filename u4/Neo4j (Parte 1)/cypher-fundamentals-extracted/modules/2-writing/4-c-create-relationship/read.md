# Creating a Relationship

In this challenge, you will apply what you have learned to find a [node](/glossary/node), create a new node, and create a [relationship](/glossary/relationship) between them.

### Create an ACTED_IN Relationship between Daniel Kaluuya and the movie Get Out

Replace the ????? in the [Cypher](/glossary/cypher) statement to:

1. Find the *Person* node for `Daniel Kaluuya`.
2. Create a *Movie* node, with a `title` [property](/glossary/property) of `Get Out`.
3. Add an `ACTED_IN` relationship between *Daniel Kaluuya* and the movie, *Get Out*.

```cypher
MATCH (p:Person {name: 'Daniel Kaluuya'})
MERGE (m:Movie {title: '?????'})
MERGE (?)-[:?????]->(?)
```

You can confirm that the relationship was created using the following query:

```cypher
MATCH (p:Person {name: 'Daniel Kaluuya'})
MATCH (m:Movie {title: 'Get Out'})
MATCH (p)-[a:ACTED_IN]->(m)
RETURN p, a, m
```

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** crear la relación `ACTED_IN` entre *Daniel Kaluuya* y *Get Out*, completando los marcadores `?????`.
- **Bloques Cypher ejecutables:** 2 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 2 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
