# Adding Properties to a Movie

In the [Creating a Relationship](../4-c-create-relationship/) challenge, we created a new *Movie* [node](/glossary/node) for the movie **Get Out**. However, we forgot to add a tagline or release year.

Run this [Cypher](/glossary/cypher), you will see that the `tagline` and `released` [properties](/glossary/property) are `null`:

```text
MATCH (m:Movie {title: 'Get Out'})
RETURN m.title, m.tagline, m.released
```

Modify this Cypher to use the `SET` clause to add the following properties to the *Movie* node:

- `tagline`: `Gripping, scary, witty and timely!`
- `released`: `2017`

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** añadir propiedades (`tagline`, `released`) a la película *Get Out* y verificarlas con `MATCH`.
- **Bloques Cypher ejecutables en el contenido:** 0; la práctica se realiza escribiendo las consultas directamente en el panel **Query** (y, cuando existe, en la solución del cuestionario `questions.md`).
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
