# Neo4j Tools

Neo4j provides a complete ecosystem of tools for working with the Neo4j graph database, including:

- The Neo4j Console
- [Programming drivers](https://neo4j.com/docs/create-applications/)
- APIs & [Libraries](https://neo4j.com/docs/create-applications/#_other_libraries)
- [Neo4j labs innovations](https://neo4j.com/labs/)

In this lesson, you will learn about some of the tools available in the Neo4j console.

You can learn about other methods of interacting with Neo4j in other [GraphAcademy](https://graphacademy.neo4j.com) courses.

### Console

The Neo4j Console brings together the tools you need to get started using Neo4j.

![A screenshot of the Neo4j Import user interface](images/neo4j-console.png)

[Open the Neo4j Console](https://console.neo4j.io?attribution=graphacademy)

You can:

- Manage your Neo4j [Aura](/glossary/aura) instances.
- Import data.
- Explore and visualize your data.
- Query your data using [Cypher](/glossary/cypher).
- Build agents to interact with your graph.

#### Import

The [Neo4j Import tool](https://neo4j.com/docs/data-importer/current/) is a "no-code" tool that facilitates data importing into Neo4j. Its graphical user interface allows for simple data conversion into [nodes](/glossary/node) and [relationships](/glossary/relationship).

![A screenshot of Neo4j bloom](images/console-import.png)

The Import tool allows you to:

- Visually define the [graph data model](/glossary/data-model), including nodes, relationships, and [properties](/glossary/property).
- Upload source data files.
- Map fields to properties.
- Define unique ID constraints and indexes.

The Import tool is an excellent tool for quickly importing data into Neo4j without writing any code.

[Open Import](https://console.neo4j.io/tools/import?attribution=graphacademy)

Learn more in the [Importing Data Fundamentals course](https://graphacademy.neo4j.com/courses/importing-fundamentals).

#### Explore

**Bloom**, shown as **Explore** in the console, is a tool for exploring graph data visually. You search for patterns, expand from the [nodes](/glossary/node) you find, and style the result, all without writing [Cypher](/glossary/cypher).

![Bloom showing a graph in the Scene](images/images_overview.png)

A **Perspective** saves your styling and search phrases so that you can share a consistent view of the graph with other people.

Bloom is accessible to everyone, and is a good tool for experimenting with your data and for presenting it.

[Open Explore](https://console.neo4j.io/tools/explore?attribution=graphacademy)

#### Query

The **Query** tool is where you write and run [Cypher](/glossary/cypher) against your database. Run a statement and view the result as a graph, a table or raw text.

![The Query tool, with the sidebar, the Cypher editor and a result frame](images/images_overview_2.png)

The sidebar lists the [node](/glossary/node) [labels](/glossary/label), [relationship](/glossary/relationship) types and [property](/glossary/property) keys in your database. You can save the queries you use often and export results to a range of file formats.

Use Query when you want the full power of the Cypher language.

[Open Query](https://console.neo4j.io/tools/query?attribution=graphacademy)

#### Dashboards

**Dashboards** turn your graph data into charts that anyone can read, without writing code. A dashboard is a set of **cards**, and each card is a chart, a number, a graph or another visualization tied to a [Cypher](/glossary/cypher) query.

![A dashboard made of several cards](images/images_overview_3.png)

Use Dashboards to:

- Visualize patterns and [relationships](/glossary/relationship) in your data
- Monitor trends and compare categories or entities
- Share insights with stakeholders

[Open Dashboards](https://console.neo4j.io/tools/dashboards?attribution=graphacademy)

#### Agents

Aura Agent is an online platform for building AI agents on Neo4j. Your agent will turn natural language questions into graph queries.

You connect an agent to an [AuraDB](/glossary/auradb) instance, it interprets each question, retrieves the relevant data from your graph, and returns an answer.

![Creating an agent in the Neo4j Console](images/agent-preview.png)

You can find Agents under **Data Services** in the Neo4j Console.

[Open the Neo4j Console](https://console.neo4j.io?attribution=graphacademy)

---

## Referencias al simulador online (entorno interactivo del curso)

- **Neo4j Console online** (`https://console.neo4j.io?attribution=graphacademy`): acceso directo mediante los botones «Open the Neo4j Console», «Open Import», «Open Explore», «Open Query» y «Open Dashboards».
- **Herramientas practicables en el navegador:** Import (modelado visual + carga de archivos), Explore/Bloom (búsqueda visual sin Cypher), Query (editor Cypher con resultados en grafo/tabla/texto), Dashboards (tarjetas visuales) y Agents (Aura Agent, en Data Services).
- **Enlaces de profundización:** documentación de Data Importer y curso *Importing Data Fundamentals*; **1 pregunta** autocomprobable.
