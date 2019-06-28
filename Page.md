Page Class
==========

A **Page** vertex represents a unit of content contained on a site. It is also responsible for managing versioning.


Common Properties
-----------------
A page uses the following common properties.

- `Key:string` - The key that identifies the page within the site it belongs to.
- `Title:string` - The title of the page.
- `Partition:string` - The partition the page will be stored in. Defaults to the [Site](Site) the page belongs to.


Additional Properties
---------------------
A Page object also defines the following additional properties.

- `Locale:string` - The locale for the content of the page. If not specified, the [site's](Site) default locale is used.
- `Version:string` - The current version of the page. Follows the [Semantic Versioning](https://semver.org/) syntax.


Edges
-----
A Page defines the following outgoing edges.

- Contains -> [ContentBlock](ContentBlock) - A link to a content block that contains content for the page.
