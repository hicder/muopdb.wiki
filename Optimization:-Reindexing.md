This doc describes an optimization MuopDB uses in various places: reindexing of ids inside an index.
# Background
Currently, each MuopDB index (be it HNSW or IVF) is immutable. We plan to add mutable index types in the future. Having i