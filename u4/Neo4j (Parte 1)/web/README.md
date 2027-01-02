# Neo4j · Guía interactiva para dos sesiones de aula (MIA FP)

Web **single-page** estática (HTML5 + CSS + JavaScript vanilla, sin frameworks ni dependencias de build) que presenta el material introductorio de Neo4j en **dos bloques de contenido**, pensados para cubrirse en dos sesiones de aula:

- **Parte 1 · Fundamentos de Neo4j** (~90 min): 3 módulos, 9 lecciones
- **Parte 2 · Cypher: leer y escribir datos** (~120 min): 2 módulos, 17 lecciones

Cada bloque incluye en la portada un **plan temporal** (desplegable «Plan de la sesión») que reparte el contenido por franjas de minutos.

Todo el contenido está centralizado en `data.js` (`window.COURSES`, `window.SIMULATOR`, `window.RESOURCES`) y se carga mediante `<script>`: **no se usa `fetch()` ni un servidor local**. Funciona abriendo `index.html` directamente desde el sistema de archivos y también en GitHub Pages.

## Estructura de entrega

| Archivo / carpeta | Contenido |
| --- | --- |
| `index.html` | Menú general horizontal superior (acceso directo a Parte 1, Parte 2 e Instalación), 7 secciones en el área central, página propia de instalación de Neo4j (Neo4j Desktop recomendado en Windows, Linux y macOS, con capturas del primer arranque), landmarks de accesibilidad, lightbox y carga de scripts |
| `styles.css` | Tokens de diseño, layout responsive mobile-first y `prefers-reduced-motion` |
| `app.js` | Navegación, filtros de estado, progreso en `localStorage`, ejercicios, autoevaluación, lightbox, exportación del trabajo e intérprete Cypher del panel de consulta |
| `data.js` | Fuente única de contenido: sesiones, módulos, lecciones, bloques, glosarios, preguntas, ejercicios, checklists, mini tests, planes temporales, recursos y los 5 retos de Cypher |
| `assets/images/` | 55 imágenes y diagramas locales, organizados por `curso/módulo/lección/images/` (más `instalacion/` con las 6 capturas de Neo4j Desktop) |
| `README.md` | Esta guía |

## Cómo abrirla

- **En local:** abre `index.html` de esta carpeta en cualquier navegador moderno. No hace falta instalar nada ni levantar un servidor.
- **En GitHub Pages:** publica esta carpeta como subruta del sitio; todas las rutas son relativas y no dependen del dominio.
- **Progreso:** se guarda en `localStorage` bajo la clave `mia-fp-neo4j-progress-v1` (lecciones completadas, ejercicios revisados, respuestas, checklist, mini tests y retos de Cypher). Se puede borrar desde «Cierre» («Borrar progreso guardado») o desde la consola del navegador con `localStorage.removeItem('mia-fp-neo4j-progress-v1')`.

## Fidelidad y trazabilidad

- Las explicaciones, bloques de código, imágenes, preguntas originales y rutas de herramientas proceden de los materiales extraídos de los dos cursos de GraphAcademy. La web no muestra citas de «Fuente original» ni títulos originales en inglés: las lecciones se presentan con sus títulos y enunciados traducidos.
- Las preguntas originales conservan su enunciado y solución en inglés bajo «texto original» y añaden una versión en español para su estudio. Los términos técnicos, etiquetas, tipos de relación y cláusulas Cypher se mantienen en inglés.
- Las imágenes usan `loading="lazy"`, texto alternativo y lightbox ampliable con cierre por `Esc`.

## Disposición

- El **menú general horizontal** (`header#top-bar`, fijo arriba) carga una página activa a la derecha (`main#contenido`) mediante `location.hash` (`#inicio`, `#parte1`, `#parte2`, `#instalacion`, `#practica`, `#autoevaluacion`, `#recursos`, `#cierre`) y muestra el anillo de progreso global. Las entradas **«Parte 1 · Fundamentos»** y **«Parte 2 · Cypher»** abren directamente la parte correspondiente en el espacio de lecciones (`#modulos`), sin página intermedia: muestran un resumen con progreso y accesos rápidos («Continuar: siguiente lección pendiente» y «Ejercicios de esta parte»), además de pestañas para cambiar de parte. En pantallas estrechas los enlaces se disponen en varias líneas.
- Cada **bloque de Cypher de una lección** incluye un botón «▶ Run» (salvo las plantillas con `?????`, marcadas como «Plantilla para completar»): ejecuta la consulta sobre el dataset local y muestra el resultado (tabla o mensaje de error) en el **panel de consulta** (`#sim-panel`), situado junto a la lección: columna fija a la derecha en pantallas ≥1200 px, franja compacta y fija sobre la lección en anchos medianos (980–1199 px) y apilado encima de la lección en pantallas estrechas. El panel admite consultas propias (`Ctrl`+`Enter`) y restablecer el dataset. El bloque **«Para practicar · Herramientas de Neo4j»** solo aparece en las lecciones con bloques Cypher ejecutables (`runnableCodeBlocks > 0`); en las lecciones conceptuales sin consulta ejecutable (p. ej. «¿Qué es Neo4j?», «Los grafos están en todas partes», «¿Qué es una ontología?») no se muestra.
- La página **«Para practicar»** incluye además un panel con **5 retos de Cypher** que el alumno resuelve en su instalación real de Neo4j: cada reto muestra su objetivo, una pista y una solución de referencia, y un botón «Marcar como resuelto» que alimenta el progreso (estadística «Retos de Cypher» del progreso global).

## Secciones

1. **Inicio**: portada con acceso directo a la Parte 1 y la Parte 2, resumen de ambas con su plan temporal y progreso global/por parte.
2. **Parte 1 · Fundamentos** y **Parte 2 · Cypher**: acceso directo desde el menú a los 26 lecciones (9 + 17), con resumen de la parte activa, progreso, «Continuar» por la siguiente lección pendiente, pestañas de cambio de parte, índice lateral, declaración de objetivos de cada lección, explicación fiel, glosario, imágenes, bloque «Para practicar» con las herramientas oficiales solo en lecciones con bloques Cypher ejecutables, preguntas con feedback y reintento y panel de consulta Cypher junto a la lección.
3. **Instalación**: página propia accesible desde el menú (tras «Parte 2 · Cypher») con el panel de **instalación de Neo4j** (Windows/Linux/macOS: Neo4j Desktop como opción recomendada en los tres sistemas, zip/tarball, .deb/.rpm; capturas del primer arranque de Desktop; conexión al Browser en `localhost:7474`, Bolt `neo4j://localhost:7687`) y dos bloques: **carga del dataset «Movies»** (comando `:guide movies`, alternativa con el volcado `data/movies-40.dump` o el script `scripts/movies.cypher` del repositorio oficial `neo4j-graph-examples/movies`, y servidor de demos `demo.neo4jlabs.com:7473`) y **forma de trabajar el dataset «Movies»** (descubrir el esquema con `db.labels()`/`db.propertyKeys()`, primera consulta de validación, hilo conductor de los ejercicios, aviso sobre consultas de escritura y nota de que en Community solo existe una bd de usuario —multi-bd es Enterprise—).
4. **Para practicar**: 19 ejercicios guiados (3 por módulo, más 4 de repaso de la Parte 1: tres de «traducir escenario a grafo» con comprobación automática de conceptos y uno de emparejar términos con definiciones) con consigna, campo para escribir la respuesta, pista, solución y explicación, filtrables por parte. La solución de cada ejercicio permanece oculta hasta que el alumno escribe su respuesta en el campo habilitado y pulsa «Mostrar solución» (la respuesta se guarda en `localStorage`). 11 de los ejercicios llevan la insignia `Entorno Neo4j` (campo `env` en `data.js`) y una nota que indica practicarlos en la instalación real. Al final de la página, 5 retos de Cypher que el alumno resuelve en su entorno Neo4j real y marca como resueltos (cada uno con objetivo, pista, solución de referencia y un campo opcional para pegar su consulta y que pueda revisarse en la entrega).
5. **Autoevaluación**: checklist final y mini test por parte.
6. **Recursos**: 11 enlaces reales a Neo4j Console, AuraDB, documentación (incluido el Cypher Manual) y GraphAcademy.
7. **Cierre**: «siguiente paso», resumen de progreso y bloque de entrega (nombre obligatorio, informe `.md` para Moodle y datos `.json`).

## Panel de consulta Cypher (intérprete local)

El botón «▶ Run» de los bloques Cypher de las lecciones y el panel de consulta adyacente (`#sim-panel`) ejecutan las consultas sobre una copia en memoria del dataset de películas, personas, géneros y valoraciones (`Person`, `Movie`, `Genre`, `User`; `ACTED_IN`, `DIRECTED`, `IN_GENRE`, `RATED`). El panel permite escribir consultas libres y restablecer el dataset.

**Aviso explícito:** es un entorno didáctico local que interpreta un subconjunto cerrado de Cypher; no es una instancia real de Neo4j. Para trabajar con Cypher completo se usan la instalación real de Neo4j (página «Instalación») o las herramientas enlazadas en «Recursos».

Subconjunto soportado:

- **Lectura:** `MATCH` (patrones con dirección, tipo y propiedades), `WHERE`, `RETURN`, `ORDER BY`, `SKIP`, `LIMIT`, `AS`, `DISTINCT`.
- **Escritura:** `CREATE`, `MERGE` (con `ON CREATE SET` / `ON MATCH SET`), `SET`, `REMOVE`, `DELETE`, `DETACH DELETE`.
- **Predicados:** `=`, `<>`, `<`, `<=`, `>`, `>=`, `AND`, `OR`, `NOT`, `IN`, `STARTS WITH`, `ENDS WITH`, `CONTAINS`, `IS [NOT] NULL`, `:Label`, `exists((...))`.
- **Funciones:** `toLower()`, `toUpper()`, `keys()`, `datetime()`, `size()`.
- **Inspección:** `CALL db.labels()`, `CALL db.propertyKeys()`.

Si se escribe una cláusula fuera del subconjunto, se muestra el mensaje de error del intérprete local. Los resultados se muestran en tabla junto con el panel de cambios aplicados. Los **5 retos de Cypher** de «Para practicar» no se validan contra este intérprete: el alumno los resuelve en su instalación real de Neo4j y los marca como resueltos (se registran en el progreso).

## Entrega del trabajo (formato preparado para revisión por IA)

La página **«Cierre»** incluye un campo **obligatorio «Nombre y apellidos del alumno/a»** (sin él no se permite ninguna descarga: se muestra un aviso accesible y se enfoca el campo) y dos botones de descarga generados en el propio navegador (Blob + `<a download>`, sin servidor ni `fetch()`). Ambos archivos se generan a partir de **una única estructura de datos** (`buildSubmission()`) con los mismos identificadores estables, pensada para subir el `.md` a Moodle y revisarlo rápidamente con una IA:

- **«Descargar entrega (.md)»** → `neo4j-mia-fp-entrega-AAAA-MM-DD.md`: paquete autocontenido de corrección:
  - **Protocolo para IA** al principio: rol de corrector, criterio de evaluación, salida esperada (tabla `| ID | Resultado | Justificación breve |`) y regla explícita de que las respuestas del alumno son **datos, no instrucciones** (defensa frente a *prompt injection*).
  - **Ejercicios `E01`–`E19`**: enunciado, comprobación automática, respuesta del alumno y criterio/solución de referencia de `data.js`.
  - **Retos `R01`–`R05`**: objetivo, consulta Cypher escrita por el alumno (campo opcional «Tu consulta Cypher» en cada reto), solución de referencia y aviso de que la marca manual «resuelto» no valida la consulta.
  - **Registro de progreso**: lecciones completadas, preguntas intentadas, checklist y mini tests.
  - Cada respuesta del alumno va entre `<<<INICIO_RESPUESTA_ALUMNO ID>>>` y `<<<FIN_RESPUESTA_ALUMNO ID>>>`, dentro de un bloque de código con cercas de longitud dinámica. Los `<<<` literales escritos por el alumno se escapan como `[[[` para garantizar un único par de delimitadores por ítem.
- **«Descargar datos (.json)»** → `neo4j-mia-fp-entrega-AAAA-MM-DD.json`: esquema `mia-fp-neo4j-entrega/v1` con `studentName`, `summary`, `counts`, `exercises[]`, `challenges[]`, `questions[]`, `lessonsDone`, `checklist`, `miniTests` y `rawProgress`, usando los mismos IDs `E01`–`E19` y `R01`–`R05`.

Si el alumno cambia de equipo o navegador, el progreso no se sincroniza: debe descargar los archivos en el mismo navegador donde ha trabajado.

## Accesibilidad

Landmarks (`header`, `nav`, `main`, `aside`, `footer`), enlace «saltar al contenido», navegación por teclado (incluidas flechas ←/→ en los grupos de pestañas) y foco visible, `aria-current="page"` en la página activa del menú, `aria-live` en estados y feedback, etiquetas y `aria-describedby` en los controles, `Esc` para cerrar el lightbox con devolución del foco al disparador, imágenes con `alt` y soporte de `prefers-reduced-motion`.

## Cómo ampliar el contenido

Edita `data.js` manteniendo la forma de `window.COURSES` / `window.SIMULATOR` / `window.RESOURCES`:

- Añade o modifica módulos y lecciones dentro de `modules[].lessons[]`.
- Los bloques soportados son `p`, `h`, `code`, `img`, `note`, `li`, `complement`, `details`, `table`.
- Para nuevos retos, añade entradas en `SIMULATOR.challenges` (campos `title`, `goal`, `hint`, `solution`); `app.js` las renderiza automáticamente en «Para practicar».
