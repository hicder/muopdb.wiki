UNDER CONSTRUCTION

# What is collection?
It's just a table in other SQL databases.

# Organization
Each collection will have multiple segments. There will be one mutable segment, and multiple immutable segments. Each version will consist of a set of segments. During query, we will grab a snapshot of the collection (which basically atomically copy the list of segments of the current version), and run the query in it.

A new version is created when the list of segments changes. For example, if we merge 2 segments into one, or vacumm a segment (to cleanup the tombstone).

# API

We will only support 3 APIs for collection: search, insert, delete. 

For `search`, we will fan-out the query to all the segments in the snapshot, then union the results (and taking top k results). We will need to be mindful of deleted documents.

For `insert`, we will insert the new document into the mutable segment. Note that this does not create a new version.