Publishous Data Model
=====================
Publishous uses a set of object to structure the data stored in the database. The objects have a built-in relationship that build the structure.

Both objects and relationships between the objects can be extended further through the [Publishous API](API) to better suit your needs.

Note that all content is stored as JSON documents in the [graph database](Storage). The [JSON spec](https://jsonrpc.org/historical/json-rpc-1-1-alt.html#service-procedure-and-parameter-names) defines that all attribute names are case sensitive, so the properties defined in this document are also case sensitive.


Objects
-------
- [**`EntityBase`**](EntityBase) - The base class for all objects.
- [**`Site`**](Site) - Sites are used as containers for pages. Sites are also the primary means for scaling by providing the partitioning information for data.
- [**`Page`**](Page) - A page represents a unit of content that is viewed in a user's browser.
- [**`ContentBlock`**](ContentBlock) - Represents a piece of content on a [Page](Page).
- [**`Blob`**](Blob) - A BLOB (Binary Large OBject) is a file that is stored as an attachment in a [ContentBlock](ContentBlock) on a [Page](Page).
- [**`Role`**](Role) - A role represents a group of users and enables role based security in Publishous.
- [**`UserProfile`**](UserProfile) - Identifies both anonymous and authenticated users.
- [**`Tag`**](Tag) - Enables tagging of content.

