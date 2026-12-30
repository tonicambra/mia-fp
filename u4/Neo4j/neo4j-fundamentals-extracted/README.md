# Neo4j Fundamentals — extracción local del curso (GraphAcademy)

Copia fiel del contenido de la solapa **«Read»** de todos los apartados del curso [Neo4j Fundamentals](https://graphacademy.neo4j.com/courses/neo4j-fundamentals), realizada con la sesión autenticada del usuario, incluyendo imágenes, diagramas SVG, tablas, bloques de código, desplegables y cuestionarios «Check your understanding».

> Objetivo: disponer de una referencia local completa y ordenada para construir una página web propia que imite al curso.

## Resumen

- **3 módulos · 11 apartados** (8 obligatorios + 3 marcados como *Optional*; la portada del curso resume «8 lessons across 3 modules · 1 hour»).
- **48 archivos de imagen** (PNG/JPG/GIF + diagramas SVG vectoriales) guardados localmente junto a cada lección, con las rutas reescritas a `images/...`.
- **9 preguntas** de «Check your understanding» con opciones y solución.
- **12 consultas Cypher ejecutables** en el simulador online del curso.
- **CSS del sitio** copiado a `assets/course.css` para poder abrir los HTML con el estilo original.

## Estructura de carpetas

```
neo4j-fundamentals-extracted/
├── README.md                 # este archivo
├── simulators.md             # inventario de simuladores y herramientas online
├── simulators.json           # datos estructurados de interactividad por lección
├── course.json               # índice de módulos y lecciones
├── course-overview.html/.md  # portada del curso (HTML con estilo original + texto)
├── assets/course.css         # CSS extraído del sitio
├── index.html                # navegador local offline de todo el contenido
└── modules/
    ├── 1-graph-thinking/
    │   ├── 1-what-is-neo4j/          # 1.1 What is Neo4j?
    │   ├── 2-thinking-in-graphs/     # 1.2 Thinking in Graphs
    │   ├── 3-graphs-are-everywhere/  # 1.3 Graphs Are Everywhere
    │   ├── 4-what-is-an-ontology/    # 1.4 What is an ontology?
    │   ├── 5-build-data-model/       # 1.5 Select an ontology (OPTIONAL)
    │   └── module.json
    ├── 2-querying-graphs/
    │   ├── 1-reading-data/           # 2.1 Reading Graphs
    │   ├── 2-pattern-matching/       # 2.2 Pattern Matching
    │   ├── 3-creating-graphs/        # 2.3 Creating Graphs (OPTIONAL)
    │   ├── 4-query-data-model/       # 2.4 Querying your data model (OPTIONAL)
    │   └── module.json
    └── 3-explore-neo4j/
        ├── 1-neo4j-options/          # 3.1 Get Neo4j
        ├── 2-neo4j-tools/            # 3.2 Neo4j Tools
        └── module.json
```

En cada carpeta de lección:

| Archivo | Contenido |
| --- | --- |
| `read.html` | HTML original de la solapa «Read» con estilos locales e imágenes en `images/` |
| `read.md` | Transcripción fiel a Markdown (encabezados, texto, listas, tablas, código, imágenes y desplegables) + anexo separado de referencias al simulador |
| `questions.html` / `questions.md` | Bloque «Check your understanding» con opciones, orden de respuesta y solución (si existe) |
| `metadata.json` | Título, cabecera, URL de origen, lista de imágenes, inventario de simulador y número de caracteres |
| `images/` | Todas las imágenes y diagramas SVG de la lección |

## Índice de lecciones

### 1-graph-thinking · Graph Thinking

- **VIDEO LESSON ✓ Completed · [What is Neo4j?](modules/1-graph-thinking/1-what-is-neo4j/read.html)** — [Markdown](modules/1-graph-thinking/1-what-is-neo4j/read.md) · [Origen](https://graphacademy.neo4j.com/courses/neo4j-fundamentals/1-graph-thinking/1-what-is-neo4j) · 1 pregunta(s), 6 grafos
- **VIDEO LESSON ✓ Completed · [Thinking in Graphs](modules/1-graph-thinking/2-thinking-in-graphs/read.html)** — [Markdown](modules/1-graph-thinking/2-thinking-in-graphs/read.md) · [Origen](https://graphacademy.neo4j.com/courses/neo4j-fundamentals/1-graph-thinking/2-thinking-in-graphs) · 1 pregunta(s), 4 grafos
- **LESSON ✓ Completed · [Graphs Are Everywhere](modules/1-graph-thinking/3-graphs-are-everywhere/read.html)** — [Markdown](modules/1-graph-thinking/3-graphs-are-everywhere/read.md) · [Origen](https://graphacademy.neo4j.com/courses/neo4j-fundamentals/1-graph-thinking/3-graphs-are-everywhere) · 5 grafos
- **LESSON · [What is an ontology?](modules/1-graph-thinking/4-what-is-an-ontology/read.html)** — [Markdown](modules/1-graph-thinking/4-what-is-an-ontology/read.md) · [Origen](https://graphacademy.neo4j.com/courses/neo4j-fundamentals/1-graph-thinking/4-what-is-an-ontology) · 1 pregunta(s), 1 grafos
- **LESSON (OPTIONAL) · [Select an ontology](modules/1-graph-thinking/5-build-data-model/read.html)** — [Markdown](modules/1-graph-thinking/5-build-data-model/read.md) · [Origen](https://graphacademy.neo4j.com/courses/neo4j-fundamentals/1-graph-thinking/5-build-data-model)

### 2-querying-graphs · Querying Graphs

- **VIDEO LESSON ✓ Completed · [Reading Graphs](modules/2-querying-graphs/1-reading-data/read.html)** — [Markdown](modules/2-querying-graphs/1-reading-data/read.md) · [Origen](https://graphacademy.neo4j.com/courses/neo4j-fundamentals/2-querying-graphs/1-reading-data) · 6 Cypher, 2 pregunta(s)
- **VIDEO LESSON ✓ Completed · [Pattern Matching](modules/2-querying-graphs/2-pattern-matching/read.html)** — [Markdown](modules/2-querying-graphs/2-pattern-matching/read.md) · [Origen](https://graphacademy.neo4j.com/courses/neo4j-fundamentals/2-querying-graphs/2-pattern-matching) · 2 Cypher, 2 pregunta(s)
- **VIDEO LESSON (OPTIONAL) ✓ Completed · [Creating Graphs](modules/2-querying-graphs/3-creating-graphs/read.html)** — [Markdown](modules/2-querying-graphs/3-creating-graphs/read.md) · [Origen](https://graphacademy.neo4j.com/courses/neo4j-fundamentals/2-querying-graphs/3-creating-graphs) · 4 Cypher
- **LESSON (OPTIONAL) ✓ Completed · [Querying your data model](modules/2-querying-graphs/4-query-data-model/read.html)** — [Markdown](modules/2-querying-graphs/4-query-data-model/read.md) · [Origen](https://graphacademy.neo4j.com/courses/neo4j-fundamentals/2-querying-graphs/4-query-data-model)

### 3-explore-neo4j · Exploring Neo4j

- **LESSON ✓ Completed · [Get Neo4j](modules/3-explore-neo4j/1-neo4j-options/read.html)** — [Markdown](modules/3-explore-neo4j/1-neo4j-options/read.md) · [Origen](https://graphacademy.neo4j.com/courses/neo4j-fundamentals/3-explore-neo4j/1-neo4j-options) · 1 pregunta(s)
- **LESSON ✓ Completed · [Neo4j Tools](modules/3-explore-neo4j/2-neo4j-tools/read.html)** — [Markdown](modules/3-explore-neo4j/2-neo4j-tools/read.md) · [Origen](https://graphacademy.neo4j.com/courses/neo4j-fundamentals/3-explore-neo4j/2-neo4j-tools) · 1 pregunta(s)

## Simuladores online

El curso no se limita a texto: la práctica se hace en simuladores dentro del navegador. El inventario completo está en [`simulators.md`](simulators.md) y, de forma resumida, al final de cada `read.md` bajo el apartado *«Referencias al simulador online»* (separado del contenido original de la pestaña Read para no alterar la fidelidad de la transcripción).

Tipos de simulador identificados:

1. **Grafos anotados interactivos** (módulo 1): diagramas SVG en tarjetas ampliables que explican nodos, etiquetas, propiedades y relaciones.
2. **Panel «Query» + instancia Neo4j real** (módulo 2): consultas Cypher ejecutables con botón **Run**, resultados en grafo/tabla, expansión de nodos con doble clic y desplegables «Click here to reveal the result» sobre la base de datos de películas.
3. **Editor de ontología + asistente conversacional** (1.5, 2.4): selección de ontología de ejemplo o creación desde cero, con botones *Add node*, *Add relationship*, *Import/Export ontology* y *Export with mock data*.
4. **Neo4j Aura / Neo4j Console** (3.1, 3.2): creación de AuraDB Free, importación del modelo exportado y herramientas *Import*, *Explore (Bloom)*, *Query*, *Dashboards* y *Agents*.
5. **«Check your understanding»**: cuestionarios interactivos autocomprobables (opción múltiple y ordenación de fragmentos de Cypher).

## Notas sobre la extracción

- Las 8 lecciones con pestañas **Watch / Read** se extrajeron activando «Read»; las 3 lecciones con layout directo de «LESSON» (1.5, 2.4 y 3.1) se extrajeron de su contenedor `.ga-lesson-content`.
- El contenido de `read.html` y `read.md` reproduce el texto original en inglés; únicamente se han añadido los encabezados `# Título` y el anexo claramente separado de referencias al simulador.
- Los enlaces `/glossary/*` y a sitios de Neo4j se conservan tal cual apuntaban en el curso.
- `course-overview.md` es el texto plano de la portada; para ver la estructura visual completa abre `course-overview.html` o `index.html`.

## Cómo verlo

Abre `index.html` en cualquier navegador (funciona sin servidor ni conexión, salvo los enlaces externos al glosario y a las herramientas online de Neo4j). También puedes abrir directamente `modules/<módulo>/<lección>/read.html`.
