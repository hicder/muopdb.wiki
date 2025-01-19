# What is collection?
It's just a table in other SQL databases.

# Organization
![Screenshot_20250119_050917](https://github.com/user-attachments/assets/e830e0c5-06db-48e2-9ac4-ab4a52cfaf13)

Each collection will have multiple segments. There will be one mutable segment, and multiple immutable segments. Each version will consist of a set of segments. During query, we will grab a snapshot of the collection (which basically atomically copy the list of segments of the current version), and run the query in it.

A new version is created when the list of segments changes. For example, if we merge 2 segments into one, or vacumm a segment (to cleanup the tombstone), a new version will be created.

One note through out this page: we will refer to 2 types of ids: doc-id and point-id.
* doc-id is the id that customers pass to us. It must be unique across the collection.
* point-id is the id that is generated **within the segment**. It's only unique inside the segment, and could be re-used in different segments. The reason is that we want to map the doc-id into a continuous range from 0 to (number of doc in the segment).

# API

For collection, we will support 4 APIs: search, insert, delete, modify.
* For `search`, we will fan-out the query to all the segments in the snapshot, then union the results (and taking top k results). We will need to be mindful of deleted documents.
* For `insert`, we will insert the new document into the mutable segment. Note that this does not create a new version.
* For `delete`, we will delete the document from the segment that has it.
* For `modify`, we will modify the document.

Translating to each segment, however, we only support 3 APIs for segment: search, insert, delete. 
* For `search`, `insert`, `delete`, that translate directly. However, `delete` is a bit trick, so refer to the next section.
* For `modify`, this will be a `delete` followed by an `insert`

## Deletion

There is an invariant we maintain: a document could be in multiple segments, but it could only be in live (non-deleted) state in at most one segment. That means, when we delete, we will need to find the segment which that document is live, and then delete it.

Each segment will now contains 2 more pieces of information, in a addition to the vector index and vector storage:
* A Bloom filter (BF) to quickly identify whether a doc-id exists in this segment. This is constructed during segment construction, and modified in the mutable segment. Once segment becomes immutable, BF is also no longer mutable.
* A bitmap (BM) to indicate whether any document is deleted. This is persisted on disk, and mutable.

On document deletion, **absent any on-going modification to the segment**, the bitmap will be modified and fsync-ed to disk. We will talk about segment modification in the next section.

## Segment modification

Situations when segments need to be modified:
* Merging 2 segments - this is to reduce number of files for a collection, less duplication and better search performance.
* Vacuuming the segment - this is to remove the deleted documents from the segment.

During segment modification, modifying the bitmap will lead to race condition. Therefore, it's important that we buffer up the changes to the bitmap, but still make those changes available to query (to provide a consistent query experience).

To do that, during segment modification, we will wrap the segment in a special type of segment, called `PendingModificationSegment`. A doc deletion request will be queued up in the deletion request queue (DRQ). Note that each pending segment will have its own DRQ. If there is a query, it will need to read this queue to filter out deleted documents. Once the modification is finished, we will need to apply these deletion requests from the DRQ to this newly created segment. Note that during this time, write requests will need to be stalled, because we need to synchronize the DRQ. That means applying these deletion requests must be fast.

# Synchronization
We will protect the collection with a `RWLock`. On operations that do not modify the version (a.k.a no new segments are added nor segments are deleted) (`search`, `insert`, `delete` points), we only grab read lock. On segment modification, we will grab write lock. We of course need to really minimize the critical section that grabs write lock, since it stalls query.

Inside the collection, each segment will be protected with a `RWLock` as well. `search` will grab read lock. `insert` TBD (we might use a concurrent data structure inside the mutable segment). On `delete`, we will grab write lock and modify the deleted bitmap.

On segment modification, we will first grab collection's read lock to compute which segments that need modified. Then we will create a `PendingModificationSegment` to grab the segments that need modified, then grab write lock, replace those segments with the new pending segment (this should be quick). Then we will release write lock and continue with our operations. Once done, grab write lock, do the swap quickly, and release.

Safety note:
* Always grab the collection lock first before grabbing the segment lock.
* Only grab 1 segment lock at a time

This should minimize the critical sections of our operations.