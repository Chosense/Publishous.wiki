Content Block
=============

A Content Block represents a piece of content on a [Page](/BuildingBlocks/Storage/DataModel/Page).


Common Properties
-----------------
A ContentBlock uses the following common properties.

- `Key:string` - The key that identifies the type of the content. Can be a MIME type or a type name.
- `Partition:string` - The partition the content block will be stored in. Defaults to the [Page](Page.md) the content block is associated with.


Additional Properties
---------------------
A content block also defines the following additional properties.

- `Content:object` - The content of the block.

