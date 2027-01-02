# Adding or Updating a Movie

In this challenge, you will use `ON MATCH` and `ON CREATE` clauses to add the date and time when [nodes](/glossary/node) are created and updated.

Your task is to create a [Cypher](/glossary/cypher) script which will add `createdAt` and `updatedAt` to `Movie` nodes:

1. The `createdAt` [property](/glossary/property) should be set to the current date and time when the node is created.
2. If the node already exists, the `updatedAt` property should be set.

Update this Cypher statement, replacing the `????`, to use `ON CREATE` and `ON MATCH` clauses to set the `createdAt` and `updatedAt` properties.

```cypher
MERGE (m:Movie {title: 'Rocketman'})
ON ????? SET m.????? = datetime()
ON ????? SET m.????? = datetime()
SET m.tagline = "The Only Way to Tell His Story is to live His Fantasy.",
    m.released = 2019
RETURN m
```

The first time you run the code, the `createdAt` property should be set. The second time, the `updatedAt` property should be set.

You can check the values have been set correctly by running the following query:

```text
MATCH (m:Movie {title: 'Rocketman'})
RETURN m.title, m.createdAt, m.updatedAt
```

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** completar `ON CREATE SET` / `ON MATCH SET` para *Rocketman* y comprobar `createdAt` / `updatedAt`.
- **Bloques Cypher ejecutables:** 1 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 2 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
