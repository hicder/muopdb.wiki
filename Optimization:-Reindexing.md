This doc describes an optimization MuopDB uses in various places: reindexing of ids inside an index.
# Background
Currently, each MuopDB index (be it HNSW or IVF) is immutable. We plan to add mutable index types in the future. Having immutable index makes it easier to apply certain optimizations while building the index in the index building phase.

Right now, the index usually comprises of 2 files
* vector_storage
  * This file contains the embeddings of all documents inside the index
* index
  * This file is the on-disk representation of the index itself, be it HNSW graph or IVF. 
# Intuition
The usecase for our vector index is to find k nearest neighbors. That means, as we traverse the index, we will need to access the vector_storage in order to compute the distance between the query vector and each embedding. That means, if we reorder the embeddings in the vector storage so that it's much more likely to request the next embedding in the same page, we will hit the page cache and avoid going to disk.