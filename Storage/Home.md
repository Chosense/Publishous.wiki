Publishous Storage
==================

Publishous uses Cosmos DB Graphs as data storage. Using a graph database enables content to be linked to other content where the links can have various roles and other properties. This in turn functions as the base for navigating across the content stored in Publishous.

Diffrent kinds of content is stored as **vertices**, and they connect to other vertices through **edges**. To read more about implementing graph databases with Azure Cosmos DB, [see this overview](https://docs.microsoft.com/en-us/azure/cosmos-db/gremlin-support). The vertices and edges are described in more detail in [Data Model](DataModel/Home.md).

The graph database is fronted by the [`Publishous.Storage` assembly](Publishous.Storage.md), a class library targeting .NET Standard 2.0. The responsibility of this class library is define the data structures stored in the database as well as providing easy and type-safe access to the content stored in the database. The library also facilitates querying for data in various ways.

Note that the `Publishous.Storage` is not responsible for authorizing requests for content.