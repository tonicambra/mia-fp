# Graphs Are Everywhere

### 1736 to the Present Day

Graph databases originate from **graph theory**, a concept created in 1730's Prussia.

The [Seven Bridges of Königsberg problem](https://en.wikipedia.org/wiki/Seven_Bridges_of_K%C3%B6nigsberg) asked whether it was possible to walk through the city, crossing each of its seven bridges exactly once without retracing steps.

![Illustration of the Seven Bridges of Königsberg problem as an abstraction process](images/abstraction-process.jpg)

Euler solved this by representing the landmasses as vertices ([nodes](/glossary/node)) and the bridges as edges ([relationships](/glossary/relationship)), forming a graph.

He proved that such a path was impossible because the graph required all nodes to have an even number of edges, which was not the case, thus laying the foundation for graph theory.

Graphs allow you to find new information and prove hypothesis.

### Customer Recommendations

Customer data forms a natural graph: customers purchase products, rate them, and belong to segments. Traversing these relationships reveals patterns that drive personalized recommendations.

![Graph diagram with nodes: Alice, Bob, Running Shoes, Sports Watch, Yoga Mat, Fitness, connected by relationships: PURCHASED, IN_CATEGORY](images/diagram-1.svg)

Alice and Bob both purchased the Sports Watch. Bob also purchased a Yoga Mat. A graph query can [traverse](/glossary/traversal) this pattern and recommend the Yoga Mat to Alice —a customer who bought a similar product also bought this.

### Network and Security

IT infrastructure maps directly to a graph: devices connect to servers, users access devices, and software runs on hosts. Analyzing these relationships reveals suspicious access patterns and potential vulnerabilities.

![Graph diagram with nodes: admin_user, Laptop-042, Laptop-087, DB Server, Web Server, connected by relationships: LOGGED_INTO, CONNECTED_TO](images/diagram-2.svg)

A single user logged into multiple devices, each connecting to critical servers. Graph queries can flag anomalous access patterns —like a user connecting from two locations simultaneously or accessing servers outside their usual scope.

### Fraud Detection

Financial transaction data reveals circular patterns that signal fraud. When money flows from Account A to B to C and back to A, that cycle is nearly impossible to detect in rows and columns —but obvious in a graph.

![Graph diagram with nodes: Account A, Account B, Account C, Account D, connected by relationship: TRANSFERRED](images/diagram-3.svg)

Each transfer loses a small amount —the cost of laundering. A graph database can detect these cycles in real time, across millions of transactions, by following the chain of `TRANSFERRED` relationships.

### Supply Chain

Supply chain data tracks which suppliers provide parts, which parts go into products, and which warehouses stock them. A graph captures these multi-layered dependencies.

![Graph diagram with nodes: Acme Steel, Bolt Co, Frame, Fasteners, Bicycle, connected by relationships: SUPPLIES, USED_IN](images/diagram-4.svg)

If Acme Steel faces a disruption, a graph query instantly identifies every product affected and every alternative supplier —something that would require multiple complex joins across separate tables in a relational database.

### Knowledge Graphs and Generative AI

Graphs have become an important part of developing [Generative AI](/glossary/generative-ai) (GenAI) applications. GenAI applications need access to the *meaning* in data, and *knowledge graphs* provide this context.

An AI agent that remembers context across conversations needs three types of memory, and all three are naturally represented as graphs stored in the same database:

![Graph diagram with nodes: Session, Question, Answer, Neo4j, Graph DB, Cypher, Property, Pattern, Index, Trace, Step 1, Step 2, Search, Lookup, connected by relationships: FIRST, NEXT, IS_A, USES, HAS, FINDS, HAS_STEP, CALLED, MENTIONS, RETRIEVED](images/diagram-5.svg)

1. **Short-term memory** —a chain of messages within a conversation, accessed sequentially or by vector search.
2. **Long-term memory** —a knowledge graph of entities and relationships, persisted across sessions. This is the layer that remembers facts, people, and context.
3. **Reasoning memory** —an audit trail of how the agent reached its conclusions, linking reasoning steps back to tool calls and retrieved entities.

Because all three layers live in the same graph database, a single query can traverse from a tool call to the reasoning step that invoked it, to the message that triggered it, to the entity it referenced.

You can explore this architecture in depth in the [Building Context Graphs for GenAI](/courses/genai-context-graphs) course.

[Neo4j and generative AI](https://neo4j.com/generativeai/) combine [vector search](/glossary/vector-search), knowledge graphs, and data science to build more accurate AI applications.

You can read more about [Neo4j industry and customer use cases](https://neo4j.com/use-cases/).

---

## Referencias al simulador online (entorno interactivo del curso)

- **Grafos anotados interactivos (5 diagramas SVG):** recomendaciones a clientes, infraestructura y seguridad, transferencias bancarias, cadena de suministro y memoria de un agente GenAI; tarjetas ampliables, guardadas como `images/diagram-1.svg` … `diagram-5.svg`.
- **Panel «Query» lateral:** disponible en la interfaz; cerrado por defecto. Esta lección no incluye cuestionario.
