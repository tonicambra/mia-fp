# Simuladores y herramientas online del curso Cypher Fundamentals

Extracción realizada con la sesión autenticada de GraphAcademy. Todo el curso se practica en el navegador: el aula aprovisiona una instancia Neo4j con el grafo de películas (*Movies*) y ofrece un panel **Query** para ejecutar Cypher sin instalación local.

## Mapa rápido por lección

| Lección | Panel Query | Bloques «Run» | Preguntas |
| --- | --- | ---: | ---: |
| 1.1 · What is Cypher? | cerrado (activable) | 5 | 3 |
| 1.2 · Retrieving Nodes | abierto | 0 | 1 |
| 1.3 · Finding Relationships | cerrado (activable) | 3 | 2 |
| 1.4 · Traversing Relationships | abierto | 0 | 1 |
| 1.5 · Finding Emil | abierto | 0 | 1 |
| 1.6 · Filtering Queries | cerrado (activable) | 12 | 2 |
| 1.7 · Finding Specific Actors | abierto | 0 | 1 |
| 2.1 · Creating Nodes | cerrado (activable) | 3 | 2 |
| 2.2 · Creating a Node | abierto | 2 | 1 |
| 2.3 · Creating Relationships | cerrado (activable) | 6 | 3 |
| 2.4 · Creating a Relationship | abierto | 2 | 1 |
| 2.5 · Updating Properties | cerrado (activable) | 6 | 3 |
| 2.6 · Adding Properties to a Movie | abierto | 0 | 1 |
| 2.7 · Merge Processing | cerrado (activable) | 4 | 2 |
| 2.8 · Adding or Updating a Movie | abierto | 1 | 1 |
| 2.9 · Deleting Data | cerrado (activable) | 13 | 2 |
| 2.10 · Deleting Emil | abierto | 1 | 1 |

## Detalle por lección

### Módulo 1-reading · Reading Data from Neo4j

#### 1.1 · What is Cypher?

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** patrones ASCII de Cypher, nodos `(:Person)` / `(:Movie)`, relaciones `[:ACTED_IN]` y primeras consultas `MATCH ... RETURN` sobre el grafo de películas.
- **Bloques Cypher ejecutables:** 5 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 7 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 3 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
(m:Movie {title: 'Cloud Atlas'})<-[:ACTED_IN]-(p:Person)
```

```cypher
MATCH (:Person)
```

```cypher
MATCH (p:Person)
RETURN p
```

```cypher
MATCH (p:Person {name: 'Tom Hanks'})
RETURN p
```

```cypher
MATCH (p:Person {name: 'Tom Hanks'})
RETURN  p.born
```

```cypher
MATCH (p:Person)
WHERE p.name = 'Tom Hanks'
RETURN p.born
```

```cypher
MATCH (p:Person)
WHERE p.name = 'Tom Hanks' OR p.name = 'Rita Wilson'
RETURN p.name, p.born
```


#### 1.2 · Retrieving Nodes

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** recuperar nodos con `MATCH` y filtrar por propiedad `born` para responder «When was Kevin Bacon born?».
- **Bloques Cypher ejecutables en el contenido:** 0; la práctica se realiza escribiendo las consultas directamente en el panel **Query** (y, cuando existe, en la solución del cuestionario `questions.md`).
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

#### 1.3 · Finding Relationships

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** recorrer relaciones `ACTED_IN` desde `Tom Hanks` mediante patrones con flecha y variables de relación.
- **Bloques Cypher ejecutables:** 3 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 4 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 2 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MATCH (p:Person {name: 'Tom Hanks'})
RETURN p
```

```cypher
MATCH (p:Person {name: 'Tom Hanks'})-[:ACTED_IN]->()
```

```cypher
MATCH (p:Person {name: 'Tom Hanks'})-[:ACTED_IN]->(m)
RETURN m.title
```

```cypher
MATCH (p:Person {name: 'Tom Hanks'})-[:ACTED_IN]->(m:Movie)
RETURN m.title
```


#### 1.4 · Traversing Relationships

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** atravesar relaciones para localizar a «Emil Eifrem» en el grafo de películas.
- **Bloques Cypher ejecutables en el contenido:** 0; la práctica se realiza escribiendo las consultas directamente en el panel **Query** (y, cuando existe, en la solución del cuestionario `questions.md`).
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

#### 1.5 · Finding Emil

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** combinar traversals y filtros `WHERE` para encontrar películas y personas asociadas a «Emil Eifrem».
- **Bloques Cypher ejecutables en el contenido:** 0; la práctica se realiza escribiendo las consultas directamente en el panel **Query** (y, cuando existe, en la solución del cuestionario `questions.md`).
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

#### 1.6 · Filtering Queries

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** filtrar resultados con `WHERE`, operadores lógicos (`OR`, `AND`), comparaciones de años y etiquetas (`p:Person AND m:Movie`).
- **Bloques Cypher ejecutables:** 12 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 12 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 2 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
WHERE m.released = 2008 OR m.released = 2009
RETURN p, m
```

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
WHERE m.title='The Matrix'
RETURN p.name
```

```cypher
MATCH (p)-[:ACTED_IN]->(m)
WHERE p:Person AND m:Movie AND m.title='The Matrix'
RETURN p.name
```

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
WHERE 2000 <= m.released <= 2003
RETURN p.name, m.title, m.released
```

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
WHERE p.name='Jack Nicholson' AND m.tagline IS NOT NULL
RETURN m.title, m.tagline
```

```cypher
MATCH (p:Person)-[:ACTED_IN]->()
WHERE p.name STARTS WITH 'Michael'
RETURN p.name
```

```cypher
MATCH (p:Person)-[:ACTED_IN]->()
WHERE toLower(p.name) STARTS WITH 'michael'
RETURN p.name
```

```cypher
MATCH (p:Person)-[:WROTE]->(m:Movie)
WHERE NOT exists( (p)-[:DIRECTED]->(m) )
RETURN p.name, m.title
```

```cypher
MATCH (p:Person)
WHERE p.born IN [1965, 1970, 1975]
RETURN p.name, p.born
```

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE  'Neo' IN r.roles AND m.title='The Matrix'
RETURN p.name, r.roles
```

```cypher
MATCH (p:Person)
RETURN p.name, keys(p)
```

```cypher
CALL db.propertyKeys()
```


#### 1.7 · Finding Specific Actors

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** filtrar actores concretos por título y año de película.
- **Bloques Cypher ejecutables en el contenido:** 0; la práctica se realiza escribiendo las consultas directamente en el panel **Query** (y, cuando existe, en la solución del cuestionario `questions.md`).
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

### Módulo 2-writing · Writing Data to Neo4j

#### 2.1 · Creating Nodes

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** crear nodos `Person` y `Movie` con `MERGE` y comprobarlos con `MATCH ... RETURN`.
- **Bloques Cypher ejecutables:** 3 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 4 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 2 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MERGE (p:Person {name: 'Michael Caine'})
```

```cypher
MATCH (p:Person {name: 'Michael Caine'})
RETURN p
```

```cypher
MERGE (p:Person {name: 'Katie Holmes'})
MERGE (m:Movie {title: 'The Dark Knight'})
RETURN p, m
```

```cypher
MERGE (m:Movie {title: "Arrival"})
RETURN m
```


#### 2.2 · Creating a Node

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** crear el nodo `Person` de *Daniel Kaluuya* sustituyendo los marcadores `?????` y validarlo con el botón **Verify**.
- **Bloques Cypher ejecutables:** 2 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 2 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MERGE (p:????? {name: '?????'})
```

```cypher
MATCH (p:Person {name: 'Daniel Kaluuya'})
RETURN p
```


#### 2.3 · Creating Relationships

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** enlazar actores y películas con `MERGE (p)-[:ACTED_IN]->(m)` y comprobar dirección y propiedades de las relaciones.
- **Bloques Cypher ejecutables:** 6 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 7 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 3 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MATCH (p:Person {name: 'Michael Caine'})
MATCH (m:Movie {title: 'The Dark Knight'})
MERGE (p)-[:ACTED_IN]->(m)
```

```cypher
MATCH (p:Person {name: 'Michael Caine'})-[a:ACTED_IN]-(m:Movie {title: 'The Dark Knight'})
RETURN p, a, m
```

```cypher
MATCH (p:Person {name: 'Michael Caine'})<-[a:ACTED_IN]-(m:Movie {title: 'The Dark Knight'})
RETURN p, a, m
```

```cypher
MERGE (p:Person {name: 'Chadwick Boseman'})
MERGE (m:Movie {title: 'Black Panther'})
MERGE (p)-[:ACTED_IN]-(m)
```

```cypher
MATCH (p:Person {name: 'Chadwick Boseman'})-[a:ACTED_IN]-(m:Movie {title: 'Black Panther'})
RETURN p, a, m
```

```cypher
MERGE (p:Person {name: 'Emily Blunt'})-[a:ACTED_IN]->(m:Movie {title: 'A Quiet Place'})
RETURN p, a, m
```

```cypher
MERGE (m:Movie {title: "Arrival"})
MERGE (p:Person {name: "Toni"})
MERGE (p)-[r:RATED]->(m)
SET r.rating = 5
RETURN p, r, m
```


#### 2.4 · Creating a Relationship

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** crear la relación `ACTED_IN` entre *Daniel Kaluuya* y *Get Out*, completando los marcadores `?????`.
- **Bloques Cypher ejecutables:** 2 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 2 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MATCH (p:Person {name: 'Daniel Kaluuya'})
MERGE (m:Movie {title: '?????'})
MERGE (?)-[:?????]->(?)
```

```cypher
MATCH (p:Person {name: 'Daniel Kaluuya'})
MATCH (m:Movie {title: 'Get Out'})
MATCH (p)-[a:ACTED_IN]->(m)
RETURN p, a, m
```


#### 2.5 · Updating Properties

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** añadir, actualizar y borrar propiedades en nodos y relaciones con `SET` y `REMOVE`.
- **Bloques Cypher ejecutables:** 6 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 6 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 3 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MATCH (p:Person {name: 'Michael Caine'})
MERGE (m:Movie {title: 'Batman Begins'})
MERGE (p)-[:ACTED_IN {roles: ['Alfred Penny']}]->(m)
RETURN p,m
```

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Michael Caine' AND m.title = 'The Dark Knight'
SET r.roles = ['Alfred Penny']
RETURN p, r, m
```

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Michael Caine' AND m.title = 'The Dark Knight'
SET r.roles = ['Alfred Penny'], m.released = 2008
RETURN p, r, m
```

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Michael Caine' AND m.title = 'The Dark Knight'
SET r.roles = ['Mr. Alfred Penny']
RETURN p, r, m
```

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Michael Caine' AND m.title = 'The Dark Knight'
REMOVE r.roles
RETURN p, r, m
```

```cypher
MATCH (p:Person)
WHERE p.name = 'Gene Hackman'
SET p.born = null
RETURN p
```


#### 2.6 · Adding Properties to a Movie

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** añadir propiedades (`tagline`, `released`) a la película *Get Out* y verificarlas con `MATCH`.
- **Bloques Cypher ejecutables en el contenido:** 0; la práctica se realiza escribiendo las consultas directamente en el panel **Query** (y, cuando existe, en la solución del cuestionario `questions.md`).
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MATCH (m:Movie {title: 'Get Out'})
RETURN m.title, m.tagline, m.released
```


#### 2.7 · Merge Processing

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** usar `MERGE ... ON CREATE SET` y `ON MATCH SET` para distinguir creación y actualización con `datetime()`.
- **Bloques Cypher ejecutables:** 4 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 4 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 2 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MERGE (p:Person {name: 'McKenna Grace'})
 
ON CREATE SET p.createdAt = datetime()
 
ON MATCH SET p.updatedAt = datetime()
 
SET p.born = 2006
 
RETURN p
```

```cypher
ON CREATE SET
  m.released = 2020, m.tagline = 'A great ride!'
```

```cypher
MERGE (p:Person {name: 'Michael Caine'})
 
MERGE (m:Movie {title: 'The Cider House Rules'})
 
MERGE (p)-[:ACTED_IN]->(m)
```

```cypher
MERGE (p:Person {name: 'Michael Caine'})-[:ACTED_IN]->(m:Movie {title: 'The Cider House Rules'})
RETURN p, m
```


#### 2.8 · Adding or Updating a Movie

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** completar `ON CREATE SET` / `ON MATCH SET` para *Rocketman* y comprobar `createdAt` / `updatedAt`.
- **Bloques Cypher ejecutables:** 1 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 2 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MERGE (m:Movie {title: 'Rocketman'})
ON ????? SET m.????? = datetime()
ON ????? SET m.????? = datetime()
SET m.tagline = "The Only Way to Tell His Story is to live His Fantasy.",
    m.released = 2019
RETURN m
```

```cypher
MATCH (m:Movie {title: 'Rocketman'})
RETURN m.title, m.createdAt, m.updatedAt
```


#### 2.9 · Deleting Data

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** borrar relaciones con `DELETE r` y nodos con `DELETE p`, teniendo en cuenta las dependencias del grafo.
- **Bloques Cypher ejecutables:** 13 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 13 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 2 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MERGE (p:Person {name: 'Jane Doe'})
```

```cypher
MATCH (p:Person {name: 'Jane Doe'})
DELETE p
```

```cypher
MATCH (m:Movie {title: 'The Matrix'})
MERGE (p:Person {name: 'Jane Doe'})
MERGE (p)-[:ACTED_IN]->(m)
RETURN p, m
```

```cypher
MATCH (p:Person {name: 'Jane Doe'})-[r:ACTED_IN]->(m:Movie {title: 'The Matrix'})
DELETE r
RETURN p, m
```

```cypher
MATCH (p:Person {name: 'Jane Doe'})
MATCH (m:Movie {title: 'The Matrix'})
MERGE (p)-[:ACTED_IN]->(m)
RETURN p, m
```

```cypher
MATCH (p:Person {name: 'Jane Doe'})
DELETE p
```

```cypher
MATCH (p:Person {name: 'Jane Doe'})
DETACH DELETE p
```

```cypher
MATCH (n)
DETACH DELETE n
```

```cypher
MERGE (p:Person {name: 'Jane Doe'})
RETURN p
```

```cypher
MATCH (p:Person {name: 'Jane Doe'})
SET p:Developer
RETURN p
```

```cypher
MATCH (p:Person {name: 'Jane Doe'})
REMOVE p:Developer
RETURN p
```

```cypher
MATCH (p:Person {name: 'Jane Doe'})
DETACH DELETE p
```

```cypher
CALL db.labels()
```


#### 2.10 · Deleting Emil

- **Panel «Query» del aula (abierto por defecto (`aria-pressed="true"`)):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** localizar todos los enlaces de *Emil Eifrem* antes de eliminar el nodo.
- **Bloques Cypher ejecutables:** 1 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 1 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 1 pregunta interactivas autocomprobables (verificación de la práctica («Check your understanding»)), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.

**Consultas y fragmentos Cypher del simulador:**

```cypher
MATCH (e:Person {name: "Emil Eifrem"})-[]->(n)
RETURN e, n
```


## Herramientas online referenciadas

- **Aula interactiva de GraphAcademy (embebida):** instancia Neo4j en el navegador con el grafo *Movies*, panel **Query** (resultados en grafo o tabla, credenciales de la instancia), botones **Run** / **Copy** en los bloques Cypher, «Check your understanding» y controles `View in slides`, `Toggle ontology panel` y `Toggle learning assistant`.
- **Neo4j Aura:** https://neo4j.com/cloud/platform/aura-graph-database/ (continuación fuera del aula).
- **Glosario integrado del curso:** enlaces `/glossary/*` (p. ej. `/glossary/cypher`, `/glossary/node`, `/glossary/pattern`, `/glossary/relationship`, `/glossary/property`, `/glossary/label`) conservados en los textos extraídos.

El detalle estructurado (incluidos todos los fragmentos Cypher, estado `aria-pressed` del panel Query, controles y enlaces) está en `simulators.json` y en `metadata.json` de cada lección.
