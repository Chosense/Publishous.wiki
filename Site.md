Site Class
==========

A **Site** vertex represents a collection of pages. A site also defines the partition pages and other data contained within the site are stored in. This means that by default, content within a site is stored in the same partition in the database. Sites are also the building blocks for your site structure by leveraging child sites.

Sites represent the root of traversals when querying for content.


Common Properties
-----------------
A Site uses the following common properties.

- **`Id:string`** - The id of the site. Defaults to a [Guid](https://docs.microsoft.com/dotnet/api/system.guid), but can be set to any value.
- **`Key:string`** - The key of the site. In case of a root site, the Key represents the host name that is associated with the site. If a site is a child site, the name usually represents the path of the site the site is found at. For instance, you have a root site with `"Key":"intra.company.com"` and a child site to this site with `"Key":"hr"`. Then the child site would be accessible at `http[s]://intra.company.com/hr`.
- **`Label:string`** - The name of the vertex type, usually `Site`.
- **`Partition:string`** - The partition key that will be used for the site vertex and all content associated with the site. The partition key is usually a generated Guid.
- **`Title:string`** - The display name of the site.


Additional Properties
---------------------
A Site also defines the following additional properties.

- **`DefaultLocale:string`** - The default locale used on the site. Can be any culture supported by the [`CultureInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo?view=netstandard-2.0) class, including neutral (language only) and specific (language and region).


Edges
-----
A Site defines the following outgoing edges.

- Contains -> [Site](Site) - Links a site to its child sites. A site can have any number of child sites.
- Contains -> [Page](Page) - Links the site to all pages that are contained on the site.
- DefaultPage -> [Page](Page) - A link to the page that is displayed as the default page for the site.


