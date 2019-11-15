All data is stored as JSON data structures that we refer to as documents.
A document can either be of type `record` or of type `schema`.
Both have the following attributes in common:
- id
- revision

The `record` document type, additionally has the schemaDocId attribute that connects it with the schema that should be used to interpret and display its data.