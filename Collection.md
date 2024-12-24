UNDER CONSTRUCTION - NOT READY

# What is collection?
It's just a table in other SQL databases.

# Organization
Each collection will have multiple segments. There will be one mutable segment, and multiple immutable segments. Each version will consist of a set of segments. During query, we will grab a snapshot of the collection (which basically atomically copy the list of segments of the current version), and run the query in it.

A new version is created when the list of segments changes. For example, if we merge 2 segments into one, or vacumm a segment (to cleanup the tombstone), a new version will be created.

One note through out this page: we will refer to 2 types of ids: doc-id and point-id.
* doc-id is the id that customers pass to us. It must be unique across the collection.
* point-id is the id that is generated **within the segment**. It's only unique inside the segment, and could be re-used in different segments. The reason is that we want to map the doc-id into a continuous range from 0 to (number of doc in the segment).

# API

We will only support 3 APIs for collection: search, insert, delete. 

* For `search`, we will fan-out the query to all the segments in the snapshot, then union the results (and taking top k results). We will need to be mindful of deleted documents.
* For `insert`, we will insert the new document into the mutable segment. Note that this does not create a new version.
* For `delete`, this is a little tricky. Refer to the next subsection.

## Deletion

There is an invariant we maintain: a document could be in multiple segments, but it could only be in live (non-deleted) state in at most one segment. That means, when we delete, we will need to find the segment which that document is live, and then delete it.

Each segment will now contains 3 more pieces of information, in a addition to the vector index and vector storage:
* A Bloom filter (BF) to quickly identify whether a doc-id exists in this segment. This is constructed during segment construction, and modified in the mutable segment. Once segment becomes immutable, BF is also no longer mutable.
* A WAL to indicate any deletions that happen to this segment. This could be mutable even after 
* A bitmap (BM) to indicate whether any document is deleted.

The behavior 