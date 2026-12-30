# What is Cypher?

[Cypher](/glossary/cypher) is a query language designed for graphs.

The whiteboard model of our domain entities is stored in the database as a graph. When we draw a graph on the whiteboard, we represent entities as circles connected together using arrows. In this example, the entities are people and movies. We have *Person* and *Movie* [nodes](/glossary/node) in our graph.

![Whiteboard diagram of Person and Movie nodes](images/whiteboard.jpg)

### Cypher Pattern Syntax

Just as we would draw circles and arrows on a whiteboard, we write out the [pattern](/glossary/pattern) in Cypher:

- Nodes are represented by parentheses `()`.
- We use a colon to signify the [label](/glossary/label)(s), for example `(:Person)`.
- [Relationships](/glossary/relationship) between nodes are written with two dashes, for example `(:Person)--(:Movie)`.
- The direction of a relationship is indicated using a greater than or less than symbol `<` or `>` , for example `(:Person)-->(:Movie)`.
- The type of the relationship is written using the square brackets between the two dashes: `[` and `]`, for example `[:ACTED_IN]`
- [Properties](/glossary/property) drawn in a *speech bubble* are specified in a JSON like syntax.
- Properties in Neo4j are key/value pairs, for example `{name: 'Tom Hanks'}`.

### Example Cypher Pattern

For example, a Cypher pattern in the graph could be:

```partial
(m:Movie {title: 'Cloud Atlas'})<-[:ACTED_IN]-(p:Person)
```

The two node types in this pattern are *Movie* and *Person*. The *Person* nodes have a directed *ACTED_IN* relationship to *Movie* nodes. The specific *Movie* node in this pattern is filtered by the *title* property with a value of *Cloud Atlas*. So this pattern represents all people in the graph who acted in the movie, *Cloud Atlas*.

### How Cypher works

Cypher works by matching patterns in the data. We retrieve data from the graph using the `MATCH` keyword. You can think of the `MATCH` clause as similar to the FROM clause in an SQL statement.

For example, if we want to find a *Person* in the graph, we would `MATCH` a pattern of a single node with a label of `:Person` - prefixed with a colon `:`.

```partial
MATCH (:Person)
```

### Returning Results with Variables

Suppose we want to retrieve all *Person* nodes from the graph. We can assign a variable by placing a value before the colon. Let's use the variable `p`. Now that `p` represents all *Person* nodes retrieved from the graph, we can return them using the `RETURN` clause.

Run this Cypher code:

```cypher
MATCH (p:Person)
RETURN p
```

This query returns all nodes in the graph with the *Person* label. You can view the results returned using the graph view or the table view. When you select the table view, you can also see the properties for the nodes returned.

Running Queries

Click the **Run** button to the top right of the code sample to open the Neo4j instance to the right and run the query.

### Filtering by Property

Now, say we want to find the node which represents the *Person* who's name is *Tom Hanks*. Our *Person* nodes all have a *name* property. We can use the **braces** `{..}` to specify the key/value pair of *name* and *Tom Hanks* as the filter. As *Tom Hanks* is a string, we will need to place it inside single or double quotes.

```cypher
MATCH (p:Person {name: 'Tom Hanks'})
RETURN p
```

This query returns a single node that represents *Tom Hanks*. In the graph view of Neo4j Browser, the node is visualized as a bubble. You can also view the results returned in table view where you can view the properties of the node.

### Accessing Properties

In our Cypher statement, we can access properties using a *dot notation*. For example, to return the *name* property value using its property key `p.name`.

```cypher
MATCH (p:Person {name: 'Tom Hanks'})
RETURN  p.born
```

This query returns the value of the *born* property of the *Tom Hanks* node.

### Case Sensitivity

Understanding Case Sensitivity

In Cypher, labels, property keys, and variables are case-sensitive. Cypher keywords are not case-sensitive.

Neo4j best practices include:

- Name labels using **CamelCase**.
- Name property keys and variables using **camelCase**.
- Use **UPPERCASE** for Cypher keywords.

### Using the WHERE Clause

Another way that you can filter queries is by using the `WHERE` clause, rather than specifying the property value inline with braces.

This query returns the same data as the previous query.

```cypher
MATCH (p:Person)
WHERE p.name = 'Tom Hanks'
RETURN p.born
```

### Adding more logic to your queries

As you gain more experience with Cypher, you will find that using `WHERE` to filter your queries is very powerful because you can add more logic to your `WHERE` clause. Here is an example where we filter by two values for *name*.

```cypher
MATCH (p:Person)
WHERE p.name = 'Tom Hanks' OR p.name = 'Rita Wilson'
RETURN p.name, p.born
```

This query returns two names and their associated birth years.

---

## Referencias al simulador online (entorno interactivo del curso)

- **Panel «Query» del aula (cerrado por defecto (`aria-pressed="false"`), activable desde el botón «Toggle query panel»):** conectado a la instancia Neo4j del curso con el grafo de películas (*Movies*: `Person`, `Movie`, `ACTED_IN`, etc.). Permite escribir y ejecutar Cypher y ver el resultado en grafo o tabla; también muestra las credenciales de conexión de la instancia provisionada.
- **Práctica de esta lección:** patrones ASCII de Cypher, nodos `(:Person)` / `(:Movie)`, relaciones `[:ACTED_IN]` y primeras consultas `MATCH ... RETURN` sobre el grafo de películas.
- **Bloques Cypher ejecutables:** 5 bloques con botón **Run** (y **Copy**) dentro del contenido; hay 7 fragmentos de código Cypher catalogados en `simulators.json`.
- **«Check your understanding»:** 3 preguntas interactivas autocomprobables (preguntas de opción múltiple / desplegable de código), guardadas en `questions.html` / `questions.md`.
- **Otros controles del aula:** `View in slides` (vista de diapositivas), `Toggle ontology panel` (`aria-pressed="false"`) y `Toggle learning assistant` (`aria-pressed="false"`), presentes en la barra de controles del curso.
- **Herramienta online enlazada:** Neo4j Aura (https://neo4j.com/cloud/platform/aura-graph-database/), para continuar con una instancia propia fuera del aula.
