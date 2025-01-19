![Screenshot_20250119_050917](https://github.com/user-attachments/assets/f65dca01-9ff1-4eca-83f3-ff5053b4b8a1)

Each segment contains a subset of data. Every time the collection is flushed, the current mutable segment will transformed into a new immutable segment, and a new mutable segment will be created.

# Mutable segment
Mutable segment contains multiple SPANN builder, each belonging to a user. When a document is added, it will be added to the corresponding user's SPANN builder.

> A SPANN builder is where we accumulate data that was just added, so we can build the SPANN index later.

Currently, we don't support querying mutable segment for performance reason. But we can revisit this later.

# Immutable segments
Each immutable segment contains a MultiSPANN index. Read more about MultiSPANN here.

On query, we will send the same query to all immutable segments, and merge the results and pick the top-k from the merge results.

# PendingModificationSegments
Under development