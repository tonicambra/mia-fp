# What is an ontology?

### A data model says what is stored

A [data model](/glossary/data-model) is the [nodes](/glossary/node), [relationships](/glossary/relationship) and [properties](/glossary/property) you choose for a domain. Here is a tiny one for a bank.

![Graph diagram with nodes: Customer, Account, connected by relationship: HAS_ACCOUNT](images/diagram-1.svg)

The model tells you a `Customer` is linked to an `Account`, and that an `Account` has an `iban`. The model does not tell you what any of those words mean. The model does not even say what kind of bank this is: a financial institution or the side of a river. Is an `Account` a savings account, a website login or a billing record? Does the customer own it, or just have access?

### An ontology writes the meaning down

An [ontology](/glossary/ontology-applied) is the same data model with a description on each part. The example below describes three parts.

```yaml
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

The structure has not changed. The meaning is now part of the model.

Suppose someone asks: "Which accounts can I use to send money to this customer?" With the bare model, a person or an AI agent has to guess. An AI agent is a program that uses a language model to answer questions and take actions. With the descriptions, the agent knows an `Account` is a bank account, that `HAS_ACCOUNT` means the customer holds it, and that `iban` is the number that identifies it. The agent can answer.

A data model says what exists. An ontology says what the data means. That is why AI agents need an ontology.

### When an agent uses an ontology

An agent reads the ontology before it writes a query. The ontology shows the agent what exists and how the parts connect, so the agent only asks for [labels](/glossary/label), relationships and properties that are really there. The descriptions show which of them answers the question. Without the descriptions, the agent guesses from the names alone.

For the bank question above, the agent reads the descriptions first, picks `Account` through `HAS_ACCOUNT`, and returns the `iban` values.

### Sharing an ontology

The Neo4j Ontology Graph Specification is an open, versioned format that writes an ontology as a JSON or YAML file. Because an ontology in this format is a plain file with an agreed shape, you can share the file between teams, tools and agents.

In the model builder, you can select an example ontology and extend it.

### Sources

- [Neo4j Ontology Graph Specification](https://neo4j.com/docs/ontology-graph-spec/)
- [The Neo4j Ontology Graph Specification: A pragmatic, open, AI-first approach](https://neo4j.com/blog/developer/the-neo4j-ontology-graph-specification-a-pragmatic-open-ai-first-approach/)
- [Build a Knowledge Layer: Give Your AI Agents the Shared Context to Succeed](https://neo4j.com/blog/agentic-ai/build-a-knowledge-layer-give-your-ai-agents-the-shared-context-to-succeed/)
- [Build a Knowledge Layer: Map Your Data with an Ontology](https://neo4j.com/blog/graph-database/build-a-knowledge-layer-map-your-data-with-an-ontology/)
- [Ontologies in Neo4j: Semantics and knowledge graphs](https://neo4j.com/blog/knowledge-graph/ontologies-in-neo4j-semantics-and-knowledge-graphs/)

---

## Referencias al simulador online (entorno interactivo del curso)

- **Grafo anotado interactivo (1 diagrama SVG):** `Customer -[:HAS_ACCOUNT]-> Account` con propiedades `name` e `iban` (`images/diagram-1.svg`).
- **Definición de ontología en YAML:** bloque de ejemplo con `Account` y `HAS_ACCOUNT` para usar en el editor/modelador del curso.
- **Panel «Query» lateral** disponible (cerrado por defecto) y **1 pregunta interactiva** sobre los tipos de relación entre etiquetas.
