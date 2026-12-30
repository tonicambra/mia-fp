# What is Neo4j?

### Understanding graph databases

Neo4j is a graph database that stores data as [nodes](/glossary/node) and [relationships](/glossary/relationship).

Graph databases are particularly useful when *the connections between data are as important as the data itself*.

In this lesson, you will learn about graphs and the elements that make up a Neo4j graph database.

A graph shows how objects are related to each other.

![A large graph showing circles connected to each other by lines](images/large-social-graph.jpg)

The objects are referred to as **nodes** (vertices) connected by **relationships** (edges).

Neo4j uses the graph structure to store data and is known as a **labeled [property graph](/glossary/property-graph)**.

#### How Neo4j organizes data

Neo4j stores and organizes data using these four elements:

- **Nodes** - The fundamental entities in the graph
- **Relationships** - The connections between nodes
- **[Labels](/glossary/label)** - Categories or types for nodes
- **[Properties](/glossary/property)** - The attributes of nodes and relationships

##### Nodes

**Nodes** are the circles in a graph. They represent *objects* or *entities* in your [data model](/glossary/data-model).

Imagine a social network, the entities (e.g. people, locations, companies) would be represented by nodes.

![Graph diagram with nodes: Michael, Neo4j, Sweden](images/diagram-1.svg)

Each entity would be stored as a separate node in the graph.

##### Labels

Nodes are grouped by or categorized using **labels**. Labels describe what the nodes are, for example, `Person`, `Company`, `Location`.

![Graph diagram with nodes: Michael, Sarah, Neo4j, Sweden](images/diagram-2.svg)

Nodes of the same type would have the same label.

Labels allow you to distinguish between different types of nodes and filter the graph.

Nodes can have multiple labels, for example, Michael is a `Person` and could also be an `Employee`.

![Graph diagram with node: Michael](images/diagram-3.svg)

Using effective node labels

Nodes typically represent things, and should be given a singular noun label. For example, `Product`, `Event`, `Account`.

##### Relationships

**Relationships** are the lines in the graph. Relationships describe how nodes within the graph are connected to each other.

![Graph diagram with nodes: Michael, Neo4j, Sweden, connected by relationships: WORKS_AT, FOUNDED_IN](images/diagram-4.svg)

A relationship in Neo4j connects two nodes, referred to as the **start** and **end** nodes.

All relationships have:

- a **type** - `WORKS_AT`, `FOUNDED_IN`.
- a **direction** - Michael `WORKS_AT` Neo4j, Neo4j doesn't work at Michael.

Nodes can have multiple relationships to other nodes.

Some relationships are bi-directional in meaning. If Michael is `MARRIED_TO` Sarah, then Sarah is married to Michael, so the relationship only needs to be stored once.

Others are directed. Michael `LOVES` Sarah, but that doesn't mean Sarah loves Michael back.

Properties can be used to qualify a relationship, for example how much Michael loves Sarah, and vice versa.

![Graph diagram with nodes: Michael, Sarah, connected by relationships: LOVES, MARRIED_TO](images/diagram-5.svg)

Just because Michael loves Sarah, you cannot assume that Sarah loves Michael back!

Use verbs for relationship types

You can use a relationship to represent:

- A personal connection - `Person KNOWS Person`, `Person MARRIED_TO Person`.
- A fact - `Person LIVES_IN Location`, `Person OWNS Car`, `Person RATED Movie`.
- A hierarchy - `Parent PARENT_OF Child`, `Software DEPENDS_ON Library`.
- Any type of connection between 2 entities - `Entity CONNECTED_TO Entity`.

##### Properties

You can store data against nodes and relationships as properties.

Properties are named key, value pairs; for example *firstName*, *lastName*, and *position*.

![Graph diagram with nodes: Michael, Neo4j, Sarah, Sweden, connected by relationships: WORKS_AT, FOUNDED_IN](images/diagram-6.svg)

Nodes and relationships can have any number of properties, and those of the same type do not have to have the same properties (i.e. Neo4j is schemaless).

Properties have a type (integer, boolean, string, list, etc) and can be unique identifiers (keys) for specific node labels.

---

## Referencias al simulador online (entorno interactivo del curso)

- **Grafos anotados interactivos (6 diagramas SVG):** cada apartado incluye una tarjeta ampliable («Expand graph») que muestra nodos, etiquetas, propiedades y relaciones del ejemplo *Michael / Sarah / Neo4j / Sweden*; se guardaron como `images/diagram-1.svg` … `diagram-6.svg`.
- **Panel «Query» lateral:** botón de apertura/cierre disponible en la interfaz del curso (cerrado por defecto en esta lección) para experimentar con Cypher sobre la instancia del curso.
- **«Check your understanding»:** 1 pregunta interactiva autocomprobable (guardada en `questions.html` / `questions.md`).
