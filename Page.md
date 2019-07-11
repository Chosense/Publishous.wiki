Page Class
==========

A **Page** vertex represents a unit of content contained on a site. It is also responsible for managing versioning.

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) -> [EntityBase](EntityBase) -> Page

Common Properties
-----------------
A Page defines the following properties

- **`Id:string`** - The id of the page. Default to a [Guid](https://docs.microsoft.com/en-gb/dotnet/api/system.guid).
- **`Name:string`** - The name or key that identifies the page within the site it belongs to. The Name is also normally used in the URL to represent the page.
- **`Title:string`** - The title of the page.
- **`Locale:string`** - The locale for the content of the page. If not specified, the [site's](Site) default locale is used.
- **`Version:string`** - The current version of the page. Follows the [Semantic Versioning](https://semver.org/) syntax.
