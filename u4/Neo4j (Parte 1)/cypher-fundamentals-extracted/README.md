# Cypher Fundamentals — extracción local del curso (GraphAcademy)

Copia fiel del contenido de la solapa **«Read»** de todos los apartados del curso [Cypher Fundamentals](https://graphacademy.neo4j.com/courses/cypher-fundamentals), realizada con la sesión autenticada del usuario, incluyendo imágenes, bloques de código, glosario y cuestionarios «Check your understanding».

> Objetivo: disponer de una referencia local completa y ordenada para construir una página web propia que imite al curso.

## Resumen

- **2 módulos · 17 apartados** (17/17 completados: 8 *VIDEO LESSON* con pestañas **Watch / Read** y 9 *CHALLENGE* de layout directo; ~1 hora, 5 min por apartado).
- **1 archivo de imagen** guardado localmente junto a la lección, con las rutas reescritas a `images/...`. No hay diagramas SVG de contenido: todos los `<svg>` del curso son iconos de interfaz.
- **28 preguntas** de «Check your understanding» con opciones, respuesta seleccionada en desplegables y solución.
- **58 bloques Cypher ejecutables** (`Run`) y **65 fragmentos de código Cypher** catalogados.
- **CSS del sitio** copiado a `assets/course.css` para abrir los HTML con el estilo original.

## Estructura de carpetas

```
cypher-fundamentals-extracted/
├── README.md                 # este archivo
├── simulators.md             # inventario de simuladores y herramientas online
├── simulators.json           # datos estructurados de interactividad por lección
├── course.json               # índice de módulos y lecciones
├── course-overview.html/.md  # portada del curso (HTML con estilo original + texto)
├── assets/course.css         # CSS extraído del sitio
├── index.html                # navegador local offline de todo el contenido
└── modules/
    ├── 1-reading/            # Reading Data from Neo4j (7 apartados)
    │   ├── 1-intro-cypher/
    │   ├── 2-c-read-nodes/
    │   ├── 3-relationships/
    │   ├── 4-c-read-relationships/
    │   ├── 5-c-finding-emil/
    │   ├── 6-filtering-queries/
    │   ├── 7-c-filtering-queries/
    │   └── module.json
    └── 2-writing/            # Writing Data to Neo4j (10 apartados)
        ├── 1-create-nodes/ … 10-c-delete/
        └── module.json
```

En cada carpeta de lección:

| Archivo | Contenido |
| --- | --- |
| `read.html` | HTML original de la solapa «Read» (o del layout directo en los challenges) con estilos locales e imágenes en `images/` |
| `read.md` | Transcripción fiel a Markdown (encabezados, texto, listas, código, imágenes y texto visible de glosario) + anexo separado de referencias al simulador |
| `questions.html` / `questions.md` | Bloque «Check your understanding» con opciones, respuesta marcada y solución (presente en los 17 apartados) |
| `metadata.json` | Título, cabecera, URL de origen, lista de imágenes, inventario de simulador y número de caracteres |
| `images/` | Imágenes de la lección (vacía si no hay) |

## Índice de lecciones

### 1-reading · Reading Data from Neo4j

- **1.1 · [What is Cypher?](modules/1-reading/1-intro-cypher/read.html)** — [Markdown](modules/1-reading/1-intro-cypher/read.md) · [Preguntas](modules/1-reading/1-intro-cypher/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/1-reading/1-intro-cypher) · 5 Cypher Run, 3 pregunta(s)
- **1.2 · [Retrieving Nodes](modules/1-reading/2-c-read-nodes/read.html)** — [Markdown](modules/1-reading/2-c-read-nodes/read.md) · [Preguntas](modules/1-reading/2-c-read-nodes/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/1-reading/2-c-read-nodes) · 1 pregunta(s)
- **1.3 · [Finding Relationships](modules/1-reading/3-relationships/read.html)** — [Markdown](modules/1-reading/3-relationships/read.md) · [Preguntas](modules/1-reading/3-relationships/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/1-reading/3-relationships) · 3 Cypher Run, 2 pregunta(s)
- **1.4 · [Traversing Relationships](modules/1-reading/4-c-read-relationships/read.html)** — [Markdown](modules/1-reading/4-c-read-relationships/read.md) · [Preguntas](modules/1-reading/4-c-read-relationships/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/1-reading/4-c-read-relationships) · 1 pregunta(s)
- **1.5 · [Finding Emil](modules/1-reading/5-c-finding-emil/read.html)** — [Markdown](modules/1-reading/5-c-finding-emil/read.md) · [Preguntas](modules/1-reading/5-c-finding-emil/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/1-reading/5-c-finding-emil) · 1 pregunta(s)
- **1.6 · [Filtering Queries](modules/1-reading/6-filtering-queries/read.html)** — [Markdown](modules/1-reading/6-filtering-queries/read.md) · [Preguntas](modules/1-reading/6-filtering-queries/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/1-reading/6-filtering-queries) · 12 Cypher Run, 2 pregunta(s)
- **1.7 · [Finding Specific Actors](modules/1-reading/7-c-filtering-queries/read.html)** — [Markdown](modules/1-reading/7-c-filtering-queries/read.md) · [Preguntas](modules/1-reading/7-c-filtering-queries/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/1-reading/7-c-filtering-queries) · 1 pregunta(s)

### 2-writing · Writing Data to Neo4j

- **2.1 · [Creating Nodes](modules/2-writing/1-create-nodes/read.html)** — [Markdown](modules/2-writing/1-create-nodes/read.md) · [Preguntas](modules/2-writing/1-create-nodes/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/2-writing/1-create-nodes) · 3 Cypher Run, 2 pregunta(s)
- **2.2 · [Creating a Node](modules/2-writing/2-c-create-nodes/read.html)** — [Markdown](modules/2-writing/2-c-create-nodes/read.md) · [Preguntas](modules/2-writing/2-c-create-nodes/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/2-writing/2-c-create-nodes) · 2 Cypher Run, 1 pregunta(s)
- **2.3 · [Creating Relationships](modules/2-writing/3-create-relationships/read.html)** — [Markdown](modules/2-writing/3-create-relationships/read.md) · [Preguntas](modules/2-writing/3-create-relationships/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/2-writing/3-create-relationships) · 6 Cypher Run, 3 pregunta(s)
- **2.4 · [Creating a Relationship](modules/2-writing/4-c-create-relationship/read.html)** — [Markdown](modules/2-writing/4-c-create-relationship/read.md) · [Preguntas](modules/2-writing/4-c-create-relationship/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/2-writing/4-c-create-relationship) · 2 Cypher Run, 1 pregunta(s)
- **2.5 · [Updating Properties](modules/2-writing/5-updating-properties/read.html)** — [Markdown](modules/2-writing/5-updating-properties/read.md) · [Preguntas](modules/2-writing/5-updating-properties/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/2-writing/5-updating-properties) · 6 Cypher Run, 3 pregunta(s)
- **2.6 · [Adding Properties to a Movie](modules/2-writing/6-c-updating-properties/read.html)** — [Markdown](modules/2-writing/6-c-updating-properties/read.md) · [Preguntas](modules/2-writing/6-c-updating-properties/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/2-writing/6-c-updating-properties) · 1 pregunta(s)
- **2.7 · [Merge Processing](modules/2-writing/7-merge-processing/read.html)** — [Markdown](modules/2-writing/7-merge-processing/read.md) · [Preguntas](modules/2-writing/7-merge-processing/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/2-writing/7-merge-processing) · 4 Cypher Run, 2 pregunta(s)
- **2.8 · [Adding or Updating a Movie](modules/2-writing/8-c-merge-processing/read.html)** — [Markdown](modules/2-writing/8-c-merge-processing/read.md) · [Preguntas](modules/2-writing/8-c-merge-processing/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/2-writing/8-c-merge-processing) · 1 Cypher Run, 1 pregunta(s)
- **2.9 · [Deleting Data](modules/2-writing/9-delete/read.html)** — [Markdown](modules/2-writing/9-delete/read.md) · [Preguntas](modules/2-writing/9-delete/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/2-writing/9-delete) · 13 Cypher Run, 2 pregunta(s)
- **2.10 · [Deleting Emil](modules/2-writing/10-c-delete/read.html)** — [Markdown](modules/2-writing/10-c-delete/read.md) · [Preguntas](modules/2-writing/10-c-delete/questions.md) · [Origen](https://graphacademy.neo4j.com/courses/cypher-fundamentals/2-writing/10-c-delete) · 1 Cypher Run, 1 pregunta(s)

## Simuladores online

La práctica se hace dentro del aula interactiva de GraphAcademy: instancia Neo4j en el navegador con el grafo *Movies*, panel **Query** (abierto en los 9 challenges y cerrado pero activable en las 8 video lecciones), bloques Cypher con botón **Run**, resultados en grafo/tabla y cuestionarios autocomprobables. El inventario completo está en [`simulators.md`](simulators.md) y, de forma resumida, al final de cada `read.md` bajo *«Referencias al simulador online»* (separado por `---` para no mezclar añadidos con la transcripción literal de la solapa Read).

## Notas sobre la extracción

- Las 8 lecciones con pestañas **Watch / Read** se extrajeron activando «Read» (`.lesson-video-tabs__read` → `.ga-lesson-content`); las 9 lecciones *CHALLENGE* se extrajeron de `.ga-lesson-content` dentro de `.lesson-page__stack`.
- El contenido de `read.html` y `read.md` reproduce el texto original en inglés; únicamente se han añadido el encabezado `# Título real de la lección` y el anexo claramente separado de referencias al simulador.
- Se eliminaron únicamente elementos de interfaz (anclas de encabezado, botones Copy/Run, iconos SVG de la UI y definiciones `sr-only` del glosario, conservando solo `.glossary-term__word`).
- Los enlaces `/glossary/*` al glosario del curso y a Neo4j Aura se conservan tal cual aparecían.
- `course-overview.md` es el texto plano de la portada; para la estructura visual completa abre `course-overview.html` o `index.html`.

## Cómo verlo

Abre `index.html` en cualquier navegador (funciona sin servidor ni conexión, salvo los enlaces externos al glosario y a Neo4j Aura). También puedes abrir directamente `modules/<módulo>/<lección>/read.html`.
