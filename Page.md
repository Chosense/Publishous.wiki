Page Class
==========

A **Page** vertex represents a unit of content contained on a site. It is also responsible for managing versioning.


Common Properties
-----------------
A page uses the following common properties.

- **`Id:string`** - The id of the page. Default to a [Guid](https://docs.microsoft.com/en-gb/dotnet/api/system.guid).
- **`Key:string`** - The key that identifies the page within the site it belongs to. The key is also normally used in the URL to represent the page.
- **`Label:string`** - The name of the vertex, usually `Page`.
- **`Partition:string`** - The partition the page will be stored in. Defaults to the [Site](Site) the page belongs to.
- **`Title:string`** - The title of the page.


Additional Properties
---------------------
A Page object also defines the following additional properties.

- **`Locale:string`** - The locale for the content of the page. If not specified, the [site's](Site) default locale is used.
- **`Version:string`** - The current version of the page. Follows the [Semantic Versioning](https://semver.org/) syntax.


Edges
-----
A Page defines the following outgoing edges.

- Contains -> [ContentBlock](ContentBlock) - A link to a content block that contains content for the page.
