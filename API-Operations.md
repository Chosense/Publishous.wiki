API Operations
==============
This documentation provides detailed information about all operations that the Publishous API supports.


Site Operations
===============
Operations for managing [Site](Site) vertices.

`GET` /api/v1/Sites
-----------------
Returns a list of [Site](Site) vertices.


`GET` /api/v1/Sites/{idOrKey}
---------------------------
Returns the [Site](Site) vertex with the given `id` or `key`.

### Parameters
|Name|Type|Description|
|----|----|-----------|
|`idOrKey`|`string`|The identifier of the site to return. If the given value can be parsed to a [Guid](https://docs.microsoft.com/en-us/dotnet/api/system.guid.tryparse), then the value is assumed to specify the `Id` of the site. Otherwise `Key` is assumed.|


`GET` /api/v1/Sites/{idOrKey}/Sites
---------------------------------

`POST` /api/v1/Sites
------------------

`POST` /api/v1/Sites/{idOrKey}/Sites
----------------------------------


Page Operations
===============
Operations for managing [Page](Page) vertices.
