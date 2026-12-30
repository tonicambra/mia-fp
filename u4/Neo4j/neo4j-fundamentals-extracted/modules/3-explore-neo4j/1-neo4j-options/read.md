# Get Neo4j

There are many options for running Neo4j, from a fully managed cloud service to installing it yourself.

In this lesson, you will create a free Neo4j [AuraDB](/glossary/auradb) instance and import the data you have built in this course.

### Neo4j AuraDB

[AuraDB](https://neo4j.com/cloud/platform/aura-graph-database/) is a fully managed cloud service that provides Neo4j as a service. Neo4j takes care of provisioning, upgrades, backups, and availability, so you can focus on your data and applications rather than operating the database.

![The Neo4j AuraDB console](images/auradb_clean.png)

#### Create a free instance

1. Sign in to the [Neo4j Aura console](https://console.neo4j.io/graphacademy). You can use the same account you use for GraphAcademy.
    [Open Neo4j Aura](https://console.neo4j.io?attribution=graphacademy)
2. Select **Instances**, then select **+ New** and choose **[Aura](/glossary/aura)**.

   ![Select Instances, then New and Aura](images/images_02_create_instance.png)
3. Choose **[AuraDB](/glossary/auradb) Free**.
4. When the credentials appear, select **Download and continue** and keep the file safe. It contains the username and password you need to connect to your instance.
5. Wait for the instance status to change from **Creating** to **Running**.

   ![The instance status changes to Running](images/images_02_create_free_running.jpg)

#### Export your data

Export the data you have built during this course as a Neo4j Import model, ready to load into your new instance.

**[Export data]**

#### Import your data

Select **Open in [Aura](/glossary/aura)** in the export dialog. The Import tool opens with your model and data loaded.

Check the mapping, then select **Run import**, choose your instance and select **Run import** again.

<details>
<summary>The Open in Aura button did not work?</summary>

Open the model by hand from the zip you downloaded:

1. Open the Import tool
    [Open Import](https://console.neo4j.io/tools/import?attribution=graphacademy)
2. Create a new graph model

   ![A blank graph model in the Import tool](images/images_new-graph-model.png)
3. Use the `...` menu to `Open model (with data)`

   ![The Open model (with data) option in the Import tool menu](images/images_open-model-with-data-annotated.png)
4. Select the model you just downloaded
5. Run Import

</details>

#### Query your data

Create a [cypher](/glossary/cypher) query to explore your data in your new Neo4j AuraDB instance.

[Open Query](https://console.neo4j.io/tools/query?attribution=graphacademy)

### Self-managed options

If you would rather run and manage Neo4j yourself, you can install it on most platforms, deploy it to the cloud, or run it in a container. The [Neo4j Installation documentation](https://neo4j.com/docs/operations-manual/current/installation/) provides detailed instructions for each platform.

#### Editions

Neo4j is available as a free, open-source **Community Edition** and a commercial **Enterprise Edition** that adds features for scale and availability.

<details>
<summary>Learn more about Community and Enterprise Editions</summary>

The **Community Edition** is a fully functional edition of Neo4j, suitable for single-instance deployments. It supports key Neo4j features, such as ACID-compliant transactions, Cypher, and programming APIs. It is ideal for learning Neo4j, do-it-yourself projects, and applications in small workgroups.

The **Enterprise Edition** extends the Community Edition with features for performance and scalability, such as clustering and online backups, and security features such as role-based access control and LDAP support. It is the choice for production systems that require scale and availability.

The [Neo4j Editions documentation](https://neo4j.com/docs/operations-manual/current/introduction/#_neo4j_editions) includes a full comparison of the features available in each edition.

</details>

#### Cloud deployments

Neo4j's cloud marketplace listings are a quick way to run a self-managed Neo4j database on the cloud platform of your choice. See the [Neo4j Cloud deployments documentation](https://neo4j.com/docs/operations-manual/current/cloud-deployments/) for more information.

#### Docker

Neo4j provides Docker images for both the Community and Enterprise editions. The [Neo4j Docker documentation](https://neo4j.com/docs/operations-manual/current/docker/) explains how to run, configure, and deploy Neo4j in a container.

#### Neo4j Desktop

Neo4j Desktop installs a local copy of Neo4j with a browser-based interface and a set of development tools. It is useful for local development and testing, but is not intended for production deployments. Installation instructions are on the [Neo4j Desktop download](https://neo4j.com/download/) page.

![Neo4j Desktop](images/desktop.png)

> Import your data into Neo4j Desktop
>
>
>
>
>
> You can import your data into Neo4j Desktop using the same Neo4j Import model you exported from the course.
>
> **[Export data]**

---

## Referencias al simulador online (entorno interactivo del curso)

- **Exportación desde el simulador del curso:** botón «Export data» que descarga el modelo y los datos como paquete de Neo4j Import (ZIP).
- **Neo4j Aura / Console (online):** «Open Neo4j Aura» (`https://console.neo4j.io?attribution=graphacademy`), alta de una instancia **AuraDB Free** en `https://console.neo4j.io/graphacademy`, «Open Import» (`https://console.neo4j.io/tools/import?attribution=graphacademy`) y «Open Query» (`https://console.neo4j.io/tools/query?attribution=graphacademy`).
- **2 bloques desplegables** («The Open in Aura button did not work?», «Learn more about Community and Enterprise Editions») y **1 pregunta** autocomprobable.
