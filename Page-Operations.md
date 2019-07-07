Page Operations
===============

Operations for managing [Page](Vertices).


`GET` /api/v1/Sites/{siteId}/Pages
-----------------------------------
Returns an array of the pages in the site specified in `id`.

### Parameters
|Name    |Type    |Description|
|--------|--------|-----------|
|`siteId`|`string`|The `Id` of the site to create the page in.|


`POST` /api/v1/Sites/{siteId}/Pages
------------------------------------
Creates a new page in the site specified by `id`.

### Parameters
|Name    |Type    |Description|
|--------|--------|-----------|
|`siteId`|`string`|The `Id` of the site to create the page in.|

### Body
