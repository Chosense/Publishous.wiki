Blob Class
==========

Represents the metadata of a binary file or attachment. The binary data is **not** stored as properties in the vertex, but in the configured blob store. This is in order to save request units (RU) in the Cosmos DB graph database.

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) -> [EntityBase](EntityBase) -> Blob


Common Properties
-----------------
The Blob vertex uses the following common properties.

- `Key:string` - The name of the blob which contains the binary data and is stored in an Azure storage account (see below). The value of this property is created as `<Guid>.<File extension (from file name)>`.
- `Title:string` - The name of the file, including the extension.
- `Partition:string` - The partition the Blob vertex is stored in.


Additional Properties
---------------------
The Blob vertex also defines the following additional properties.

- `ContentType:string` - The MIME content type of the file.
- `Disposition:string` - The disposition to use with the file. Either `attachment` (default if not specified) or `inline`.
- `Description:string` - A brief description of the contents of the file. Can be extracted from the file itself.


Blob Store
----------
The actual binary data of the Blob vertex is stored in a blob store container in an Azure storage account. The name of the blob is stored in `Blob.Key`.
