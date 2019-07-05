Publishous Data Model
=====================
The content stored in the Publishous data store is stored as **vertices** that are connected to other vertices through **edges**. Vertices represent different kinds of content stored in Publishous. This document describes the main vertices and edges used by Publishous.

The name of the vertices and edges described below are also used as the label values for the respective vertex and edge.

Note that all content is stored as JSON documents in the graph database. The [JSON spec](https://jsonrpc.org/historical/json-rpc-1-1-alt.html#service-procedure-and-parameter-names) defines that all attribute names are case sensitive, so the properties defined in this document are also case sensitive.


Common Properties
-----------------
Each vertex stored in the Publishous database can contain the following common properties.
- **`Key:string`** - A string that is used to identify the vertex. Can be thought of as a technical name that usually does not contain spaces or special characters.
- **`Label:string`** - A string that specifies the type of vertex. The value is by default the name of the vertex class.
- **`Title:string`** - The display name of the vertex. Used for instance when creating links to vertices.
- **`Partition:string`** - The partition key that defines the partition the vertex will be stored in.


Vertices
--------
The Publishous data model defines the following vertex model classes. The outgoing edges from each vertex is documented with the vertex.
- [Site](Site)
- [Page](Page)
- [ContentBlock](ContentBlock)
- [Blob](Blob)
- [UserProfile](UserProfile)
