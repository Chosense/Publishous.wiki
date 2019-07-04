Publishous - Headless CMS for Azure
===================================

Publishous is an open source headless CMS, which is built entirely on Microsoft Azure services, and is designed to scale from the smallest private blog to the largest enterprise website, and anything that goes in between.

Using an [Azure Cosmos DB Graph](https://docs.microsoft.com/en-us/azure/cosmos-db/graph-introduction) as the main data store gives Publishous native and unique capabilities to link different kinds of content in an intuitive way and provide mechanisms for navigating across the content structure in ways not supported by many other content management systems.

Design Principles
=================

The following high-level features are the main drivers for the architecture of Publishous.

- **Scalability** - Build _any_ size of application, from a small private blog to global enterprise websites.
- **Role based authorization** - Your users are assigned to roles that are used to define permissions for users.
- **Anonymous access** - Specify parts or all of your content to be available for anonymous users.
- **Configurable identity provider** - Use any service that supports [Open ID Connect](https://openid.net/connect/) to authenticate your users.
- **No backend requirement** - Build your application using only client-side script and access the data storage using access tokens.
- **Extensibility** - Extend Publishous with custom data structures and relations to better suit your particular needs.


Building Blocks
===============

Publishous is built with the following main elements.

- [**Publishous.Client**](Client) - A class library written for .NET Standard that you use in your application to work with data through *Publishous.API*.
- [**PublishousJS**](JSLib) - A JavaScript variant to *Publishous.Client*.
- [**Publishous CLI**](CLI) - A PowerShell module that facilitates content management automation and scripting.
- [**Publishous API**](API) - A REST API that handles authorization and  provides access to the data stored in the data storage.
- [**Publishous Storage**](Storage) - The storage that contains the content stored in *Publishous*.
    - [Data Model](Data-Model) - The data model that represents the data stored in the Publishous data store.
    - [Publishous.Storage](Publishous.Storage) - A [.NET Standard v2](https://github.com/dotnet/standard/blob/master/docs/versions/netstandard2.0.md) assembly that provides access to the data store.


Development Practices
=====================

The development efforts of Publishous adopt the practices outlined in [this documentation](Development-Practices).