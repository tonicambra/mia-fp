# Simuladores y herramientas online del curso Neo4j Fundamentals

Extracción realizada con la sesión autenticada de GraphAcademy. Todas las lecciones se imparten en el navegador: el curso abre una instancia Neo4j real y/o un editor de ontología y ofrece un panel **Query** para practicar Cypher sin instalación local.

## Mapa rápido por lección

| Lección | Tipo de práctica online | Bloques Cypher «Run» | Preguntas | Enlaces externos / herramientas |
| --- | --- | ---: | ---: | --- |
| 1-what-is-neo4j · What is Neo4j? | 6 grafos anotados ampliables, panel Query (cerrado) | 0 | 1 | — |
| 2-thinking-in-graphs · Thinking in Graphs | 4 grafos anotados ampliables, panel Query (cerrado) | 0 | 1 | — |
| 3-graphs-are-everywhere · Graphs Are Everywhere | 5 grafos anotados ampliables, panel Query (cerrado) | 0 | 0 | — |
| 4-what-is-an-ontology · What is an ontology? | 1 grafos anotados ampliables, panel Query (cerrado) | 0 | 1 | — |
| 5-build-data-model · Select an ontology | asistente de ontología, entorno conversacional | 0 | 0 | https://neo4j.com/cloud/platform/aura-graph-database/ |
| 1-reading-data · Reading Graphs | panel Query (abierto), 6 bloques ejecutables, 1 desplegables | 6 | 2 | — |
| 2-pattern-matching · Pattern Matching | panel Query (abierto), 2 bloques ejecutables | 2 | 2 | — |
| 3-creating-graphs · Creating Graphs | panel Query (abierto), 4 bloques ejecutables, 1 desplegables | 4 | 0 | — |
| 4-query-data-model · Querying your data model | panel Query (cerrado), entorno conversacional | 0 | 0 | https://neo4j.com/cloud/platform/aura-graph-database/ |
| 1-neo4j-options · Get Neo4j | panel Query (cerrado), botones Aura/Console, 2 desplegables | 0 | 1 | https://neo4j.com/cloud/platform/aura-graph-database/ |
| 2-neo4j-tools · Neo4j Tools | panel Query (cerrado), botones Aura/Console | 0 | 1 | https://graphacademy.neo4j.com/courses/importing-fundamentals, https://neo4j.com/docs/data-importer/current/ |

## Detalle por lección

### Módulo 1-graph-thinking · Graph Thinking

#### 1-what-is-neo4j · What is Neo4j?

- **Grafos anotados interactivos (6 diagramas SVG):** cada apartado incluye una tarjeta ampliable («Expand graph») que muestra nodos, etiquetas, propiedades y relaciones del ejemplo *Michael / Sarah / Neo4j / Sweden*; se guardaron como `images/diagram-1.svg` … `diagram-6.svg`.
- **Panel «Query» lateral:** botón de apertura/cierre disponible en la interfaz del curso (cerrado por defecto en esta lección) para experimentar con Cypher sobre la instancia del curso.
- **«Check your understanding»:** 1 pregunta interactiva autocomprobable (guardada en `questions.html` / `questions.md`).

#### 2-thinking-in-graphs · Thinking in Graphs

- **Grafos anotados interactivos (4 diagramas SVG):** red social (`KNOWS`, `WORKS_WITH`, `FRIENDS_WITH`), organigrama (`REPORTS_TO`), composición de piezas (`CONTAINS`) y red de metro (`BAKERLOO`, `JUBILEE`); tarjetas ampliables, guardadas como `images/diagram-1.svg` … `diagram-4.svg`.
- **Panel «Query» lateral:** disponible para practicar consultas; cerrado por defecto.
- **«Check your understanding»:** 1 pregunta interactiva.

#### 3-graphs-are-everywhere · Graphs Are Everywhere

- **Grafos anotados interactivos (5 diagramas SVG):** recomendaciones a clientes, infraestructura y seguridad, transferencias bancarias, cadena de suministro y memoria de un agente GenAI; tarjetas ampliables, guardadas como `images/diagram-1.svg` … `diagram-5.svg`.
- **Panel «Query» lateral:** disponible en la interfaz; cerrado por defecto. Esta lección no incluye cuestionario.

#### 4-what-is-an-ontology · What is an ontology?

- **Grafo anotado interactivo (1 diagrama SVG):** `Customer -[:HAS_ACCOUNT]-> Account` con propiedades `name` e `iban` (`images/diagram-1.svg`).
- **Definición de ontología en YAML:** bloque de ejemplo con `Account` y `HAS_ACCOUNT` para usar en el editor/modelador del curso.
- **Panel «Query» lateral** disponible (cerrado por defecto) y **1 pregunta interactiva** sobre los tipos de relación entre etiquetas.

**Consultas Cypher ejecutables en el panel Query:**

```cypher
Account:
  description: >-
    A bank account held
    at the institution.
  properties:
    iban:
      description: >-
        Uniquely identifies
        the account.
HAS_ACCOUNT:
  description: >-
    The customer holds
    the account.
```

#### 5-build-data-model · Select an ontology

- **Simulador de modelado de ontología (lección interactiva, sin pestañas Watch/Read):** editor gráfico a la izquierda + asistente conversacional que guía con preguntas.
- **Punto de partida:** «Select an example ontology» o «Build my own from scratch» (`conversation-options`). La ontología de ejemplo precargada contiene `Product`, `Review`, `Customer`, `Category`, `Order`, `Supplier` y las relaciones `VIEWED`, `WROTE`, `SUPPLIED_BY`, `GUARDADO`, `IN_CATEGORY`, `PLACED`, `PURCHASED`, `CONTAINS`.
- **Herramientas del editor:** `Add node`, `Add relationship`, `Load ontology`, `Import ontology file`, `Clear ontology`, `Export ontology`, `Export with mock data`, además de zoom (`−`, `+`, `FIT`).
- **Continuidad:** el modelo exportado se reutiliza en 2.4 y 3.1 para cargarlo en AuraDB (`https://neo4j.com/cloud/platform/aura-graph-database/`).

### Módulo 2-querying-graphs · Querying Graphs

#### 1-reading-data · Reading Graphs

- **Instancia Neo4j real en el navegador:** el curso crea una base de datos de películas (`Person`, `Movie`, `Genre`, `User`; TMDB + 162 valoraciones) sin instalación local.
- **Panel «Query» a la derecha (abierto por defecto):** 6 bloques `CYPHER` ejecutables con botón **Run** y resultados visualizados como **grafo** o **tabla**; consultas sobre Tom Hanks, Toy Story y «Mr. Jason Love».
- **Interacción con el grafo:** seleccionar un nodo para ver sus propiedades y **doble clic** para expandir sus relaciones (`ACTED_IN`, `DIRECTED`, `IN_GENRE`, `RATED`).
- **Desplegable «Click here to reveal the result»:** predict-and-reveal antes de ejecutar una consulta.
- **«Check your understanding»:** 2 preguntas (selección múltiple y ordenación de fragmentos de Cypher).

**Consultas Cypher ejecutables en el panel Query:**

```cypher
MATCH (n:Person)
WHERE n.name = 'Tom Hanks'
RETURN n
```

```cypher
MATCH (m:Movie)<-[r:ACTED_IN]-(p:Person)
WHERE m.title = 'Toy Story'
RETURN m, r, p
```

```cypher
MATCH (m:Movie)-[r:IN_GENRE]->(g:Genre)
WHERE m.title = 'Toy Story'
RETURN m, r, g
```

```cypher
MATCH (m:Movie)-[r:IN_GENRE]->(g:Genre)
WHERE m.title = 'Toy Story'
RETURN m.title, g.name
```

```cypher
MATCH (u:User)-[r:RATED]->(m:Movie)
WHERE u.name = "Mr. Jason Love"
RETURN u, r, m
```

```cypher
MATCH (u:User)-[r:RATED]->(m:Movie)
WHERE u.name = "Mr. Jason Love"
RETURN u.name, r.rating, m.title ORDER BY m.title LIMIT 5
```

#### 2-pattern-matching · Pattern Matching

- **Panel «Query» activo** sobre la misma instancia de películas: 2 bloques `CYPHER` ejecutables con botón **Run** (patrones de `ACTED_IN`, actores que coinciden en una película y adaptación a «Emil Eifrem»).
- **Resultados** en grafo y tabla, con la opción de modificar y reejecutar las consultas.
- **«Check your understanding»:** 2 preguntas (opción múltiple y ordenar fragmentos para construir una consulta de pattern matching).

**Consultas Cypher ejecutables en el panel Query:**

```cypher
MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)
WHERE p.name = 'Tom Hanks'
RETURN p,r,m
```

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)<-[r:ACTED_IN]-(p2:Person)
WHERE p.name = 'Tom Hanks'
RETURN p2.name AS actor, m.title AS movie, r.role AS role
```

#### 3-creating-graphs · Creating Graphs

- **Panel «Query» activo** (lección opcional): 4 bloques `CYPHER` ejecutables con **Run** para escribir datos con `MERGE` y `SET` (película *Arthur the King*, usuario `Adam`, relación `RATED` y plantilla para crear nodos/relaciones propios).
- **Desplegable «Click here to reveal the result»** para comprobar el resultado esperado.
- Sin cuestionario autocomprobable.

**Consultas Cypher ejecutables en el panel Query:**

```cypher
MERGE (m:Movie {title: "Arthur the King"})
SET m.released = datetime('2024-01-01')
RETURN m
```

```cypher
MERGE (m:Movie {title: "Arthur the King"})
MERGE (u:User {name: "Adam"})
MERGE (u)-[r:RATED {rating: 5}]->(m)
RETURN u, r, m
```

```cypher
MERGE (m:Movie {title: "Movie title", released: date('2026-01-01')})
MERGE (u:User {name: "User name"})
MERGE (u)-[r:RATED]->(m)
RETURN u, r, m
```

#### 4-query-data-model · Querying your data model

- **Entorno práctico guiado por asistente (lección opcional, sin pestañas Watch/Read):** continúa el modelo de ontología creado en 1.5; permite generar datos de ejemplo, cargarlos en la instancia del curso y consultarlos con Cypher desde el panel «Query» (cerrado por defecto).
- **Exportación** del modelo + datos para llevarlo a AuraDB (`https://neo4j.com/cloud/platform/aura-graph-database/`).

### Módulo 3-explore-neo4j · Exploring Neo4j

#### 1-neo4j-options · Get Neo4j

- **Exportación desde el simulador del curso:** botón «Export data» que descarga el modelo y los datos como paquete de Neo4j Import (ZIP).
- **Neo4j Aura / Console (online):** «Open Neo4j Aura» (`https://console.neo4j.io?attribution=graphacademy`), alta de una instancia **AuraDB Free** en `https://console.neo4j.io/graphacademy`, «Open Import» (`https://console.neo4j.io/tools/import?attribution=graphacademy`) y «Open Query» (`https://console.neo4j.io/tools/query?attribution=graphacademy`).
- **2 bloques desplegables** («The Open in Aura button did not work?», «Learn more about Community and Enterprise Editions») y **1 pregunta** autocomprobable.

#### 2-neo4j-tools · Neo4j Tools

- **Neo4j Console online** (`https://console.neo4j.io?attribution=graphacademy`): acceso directo mediante los botones «Open the Neo4j Console», «Open Import», «Open Explore», «Open Query» y «Open Dashboards».
- **Herramientas practicables en el navegador:** Import (modelado visual + carga de archivos), Explore/Bloom (búsqueda visual sin Cypher), Query (editor Cypher con resultados en grafo/tabla/texto), Dashboards (tarjetas visuales) y Agents (Aura Agent, en Data Services).
- **Enlaces de profundización:** documentación de Data Importer y curso *Importing Data Fundamentals*; **1 pregunta** autocomprobable.

## Herramientas online enlazadas por el curso

- **Entorno interactivo embebido de GraphAcademy:** instancia Neo4j en el navegador, panel **Query** (resultados en grafo, tabla y texto), editor/visualizador de **ontología**, grafos anotados ampliables y bloques «Check your understanding».
- **Neo4j Aura console:** https://console.neo4j.io/graphacademy (creación de instancia AuraDB Free).
- **Neo4j Console:** https://console.neo4j.io?attribution=graphacademy
  - Import: https://console.neo4j.io/tools/import?attribution=graphacademy
  - Explore (Bloom): https://console.neo4j.io/tools/explore?attribution=graphacademy
  - Query: https://console.neo4j.io/tools/query?attribution=graphacademy
  - Dashboards: https://console.neo4j.io/tools/dashboards?attribution=graphacademy
  - Agents (Aura Agent, bajo *Data Services*): desde la consola.
- **AuraDB:** https://neo4j.com/cloud/platform/aura-graph-database/
- **Documentación / cursos relacionados:** https://neo4j.com/docs/data-importer/current/ y https://graphacademy.neo4j.com/courses/importing-fundamentals
- **Glosario del curso:** enlaces `/glossary/*` (p. ej. `/glossary/cypher`, `/glossary/ontology-applied`, `/glossary/auradb`) presentes en los textos extraídos.

Los datos estructurados de cada simulador están en `simulators.json` y en `metadata.json` de cada lección.
