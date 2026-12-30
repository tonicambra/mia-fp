# Thinking in Graphs

You have learned that Graph databases store data in a structure of [nodes](/glossary/node) and [relationships](/glossary/relationship).

In this lesson, you will learn why a graph database can be the right solution.

### Why Graph Databases?

Relationships in a graph are treated with the same importance as nodes that connect them.

This is not the same as other database technologies, as a result you may have experienced issues such as:

- Poorly performing queries when traversing complex schema of foreign keys and many-to-many relationships.
- Dealing with hierarchical data or trees, where the answer may lie at an unknown or varying depth.
- Finding a path through an ever-changing dataset with complex requirements.
- Simply finding it difficult to express what you are looking for.

These issues are often as a result of storing data in tables when the requirement is to understand **relationships** not **rows**.

#### The O(n) problem

Storing data in rows and columns is one of the oldest storage mechanisms and existed long before the computer.

Tabular data is a tried-and-tested methodology that works well for many use cases and an ecosystem of tooling exists to help you work efficiently.

However, as the amount of data grows or the application or use case becomes more complex, you may encounter challenges dealing with relationships.

When querying across tables, the joins are computed at read-time, using an index to find the corresponding rows in the target table. The more data added to the database, the larger the index grows, the slower the response time.

![An animation showing a growing index.](images/growing-index.gif)

This problem is known as the “Big O” or O(n) notation.

#### NoSQL Databases

Over the years, many No-SQL databases have sprung up to handle different scenarios, for example:

- Document stores offer flexibility.
- Wide-column stores offer scalability for large datasets.
- Key-value stores provide simplicity and high performance.
- Graph databases enable efficient modeling and querying of complex relationships.

![An image showing different types of NoSQL databases.](images/no-sql-dbs.png)

#### Graphs

When you create a relationship between two nodes, the database stores a pointer to the relationship with each node. When reading data, the database will follow pointers in memory rather than relying on an underlying index.

This means that the query time remains constant to the size of the relationships expanded regardless of the overall size of the data.

A graph database yields much faster results for queries across entities.

### Understanding Relationships

Graphs excel at answering questions about how entities are connected.

Take a social network: each person is a node, and the relationships between them describe how they know each other.

![Graph diagram with nodes: Alice, Bob, Carol, Dave, Eve, connected by relationships: KNOWS, WORKS_WITH, FRIENDS_WITH](images/diagram-1.svg)

How are Alice and Dave connected? A graph database can [traverse](/glossary/traversal) these relationships instantly and find that Alice is connected to Dave through two paths: via Bob and Carol, or via Eve.

### Self-Referenced Data

Graphs handle hierarchical data naturally. An organizational chart is a graph where employees report to other employees, forming a tree of unknown depth.

![Graph diagram with nodes: Sofia, James, Priya, Chen, Aisha, Marcus, connected by relationship: REPORTS_TO](images/diagram-2.svg)

Questions like "Who does Aisha ultimately report to?" or "How many levels of management are there?" require traversing an unknown number of relationships. A graph database handles this in a single query, regardless of how deep the hierarchy goes.

### Relationships of Unknown Depth

Manufacturing and engineering data often involves parts that contain other parts, which contain other parts, to an unpredictable depth.

![Graph diagram with nodes: Car, Engine, Engine Block, Piston, Piston Ring, Chassis, connected by relationship: CONTAINS](images/diagram-3.svg)

A recall on a specific part requires tracing every assembly that contains it, at any depth. Tabular databases struggle with these variable-depth queries, while a graph database follows the `CONTAINS` relationships as far as they go.

### Finding Routes Through Networks

Transport networks are naturally graphs. Each station is a node, and each connection between stations is a relationship.

![Graph diagram with nodes: Paddington, Baker Street, Oxford Circus, Green Park, Westminster, Waterloo, Southwark, connected by relationships: BAKERLOO, JUBILEE](images/diagram-4.svg)

The Neo4j London office is near Southwark station. Starting from Paddington, there are two routes: take the Bakerloo line through Oxford Circus, or switch to the Jubilee line at Baker Street via Green Park. A graph database can calculate both paths and determine which is fastest.

[Transport for London (TfL) use Neo4j](https://neo4j.com/case-studies/transport-for-london/) to store a digital representation of their entire transport network, allowing them to identify bottlenecks and cut congestion.

---

## Referencias al simulador online (entorno interactivo del curso)

- **Grafos anotados interactivos (4 diagramas SVG):** red social (`KNOWS`, `WORKS_WITH`, `FRIENDS_WITH`), organigrama (`REPORTS_TO`), composición de piezas (`CONTAINS`) y red de metro (`BAKERLOO`, `JUBILEE`); tarjetas ampliables, guardadas como `images/diagram-1.svg` … `diagram-4.svg`.
- **Panel «Query» lateral:** disponible para practicar consultas; cerrado por defecto.
- **«Check your understanding»:** 1 pregunta interactiva.
