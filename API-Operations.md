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
|`idOrKey`|`string`|The identifier of the site to return. If the given value can be [parsed to a Guid](https://docs.microsoft.com/dotnet/api/system.guid.tryparse), then the value is assumed to specify the `Id` of the site. Otherwise `Key` is assumed.|


`GET` /api/v1/Sites/{idOrKey}/Sites
---------------------------------
Returns an array of child sites to the site specified in `idOrKey`.

### Parameters
|Name|Type|Description|
|----|----|-----------|
|`idOrKey`|`string`|Same as [above](API-Operations#parameters).|


`POST` /api/v1/Sites
------------------
Creates a new [Site](Site) object with no parent site linkage.

### Body
The request body must be a JSON document specifying the properties for the [Site](Site) object, for instance:

``` JSON
{
    "DefaultLocale": "en-GB",
    "Title": "Company Website",
    "Key": "www.company.com"
}
```



`POST` /api/v1/Sites/{idOrKey}/Sites
----------------------------------
Creates a new [Site](Site) vertex as a child site to the site specified in `idOrKey`.

### Parameters
|Name|Type|Description|
|----|----|-----------|
|`idOrKey`|`string`|Same as [above](API-Operations#parameters).|

### Body
The request body must be a JSON document specifying the site to create as child site. For details see [above](API-Operations#body).

Page Operations
===============
Operations for managing [Page](Page) vertices.
