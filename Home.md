Publishous - Headless CMS for Azure
===================================

Publishous is an open source headless CMS, which is built entirely on Microsoft Azure services, and is designed to scale from the smallest private blog to the largest enterprise website, and anything that goes in between.

Using an [Azure Cosmos DB Graph](https://docs.microsoft.com/en-us/azure/cosmos-db/graph-introduction) as the main data store gives Publishous native and unique capabilities to link different kinds of content in an intuitive way and provide mechanisms for navigating across the content structure in ways not supported by many other content management systems.


Motivation
==========
We are regularly running into projects that would need some kind of content management features. With many Content Management Systems (CMS) you need to build your application using the CMS as a platform, creating a very strong, very often unbreakable dependency between your application and the CMS platform. Typically these platforms also dictate the way applications must be built to work with the platform.

The answer to this is to use a [Headless CMS](https://en.wikipedia.org/wiki/Headless_content_management_system), which typically just provides an API (usually [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer)) that you use in your application to read and write the content. Some may even ship with content editing features that allow you to log in to an application where you work with your content using just your browser.

As huge fans of [Microsoft Azure](https://azure.microsoft.com/) we set out with the [Publishous Team](/Chosense/Publishous/settings/collaboration) to look for a Headless CMS built on Azure services. We found a few that advertized as being built on Azure, but they were mostly commercial offerings. There's no problem with that - many times a commercial option would be completely fine. But then there are those cases when you for one reason or another cannot use a commercial option, so you either would need to build it from scratch or find an open source option to fit your needs.

Publishous is that open source alternative when you are looking for a Headless CMS that is natively built on modern Azure services like Azure Functions and Azure Cosmos DB.

Also one very big driver behind Publishous is the fact that we simply love to code. Publishous is our _Ode to Code_.


Design Principles
=================
The following high-level features are the main drivers for the architecture of Publishous.

- **Scalability** - Build _any_ size of application, from a small private blog to global enterprise websites.
- **Role based authorization** - Your users are assigned to roles that are used to define permissions for users.
- **Anonymous access** - Specify parts or all of your content to be available for anonymous users.
- **Configurable identity provider** - Use any service that supports [Open ID Connect](https://openid.net/connect/) to authenticate your users.
- **No backend requirement** - Build your application using only client-side script and access the data storage using access tokens.
- **Extensibility** - Extend Publishous with custom data structures and relations to better suit your particular needs.
