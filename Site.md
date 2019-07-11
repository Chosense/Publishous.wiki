Site Class
==========

A **Site** represents a collection of pages. A site also defines the partition pages and other data contained within the site are stored in. This means that by default, content within a site is stored in the same partition in the database. Sites are also the building blocks for your site structure by leveraging child sites.

Sites represent the root of traversals when querying for content.

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) -> [EntityBase](EntityBase) -> Site


Common Properties
-----------------
A Site defines the following properties.

- **`Id:string`** - The id of the site. Defaults to a [Guid](https://docs.microsoft.com/dotnet/api/system.guid), but can be set to any value.
- **`Name:string`** - The name or key of the site. In case of a root site, the Name represents the host name that is associated with the site. If a site is a child site, the Name usually represents the path of the site the site is found at. For instance, you have a root site with `"Key":"intra.company.com"` and a child site to this site with `"Key":"hr"`. Then the child site would be accessible at `http[s]://intra.company.com/hr`.
- **`Title:string`** - The display name of the site.
- **`DefaultLocale:string`** - The default locale used on the site. Can be any culture supported by the [`CultureInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo?view=netstandard-2.0) class, including neutral (language only) and specific (language and region).
