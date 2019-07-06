API Methods
===========

The [Publishous API](API) uses different HTTP Methods for various purposes, as outlined in [this documentation](https://restfulapi.net/http-methods/) for using HTTP Methods in RESTful APIs. The methods are summarized in the table below.

|Method|Description|
|--------|-----------|
|`GET`   |For reading data. Returns the resource/resources specified by the request URI.|
|`POST`  |Creates a new resource.|
|`PUT`   |Updates an existing resource. The request URI is identical to the `GET` request that returns the resource to update.|
|`PATCH` |Updates an existing resource with the properties in the request body. The request URI is the same as for ´GET` requests that return the resources to update.|
|`DELETE`|Deletes the resource specified in the request URI. The Publishous API only supports deleting single resources.|
