# Dependencies
Most of the dependencies are fetched through Cargo, so it's automatically handled.
There are a few manual dependencies you'll need such as HDF5 and protobuf. You can probably use the dependencies shipped with your system/distro.

* On Linux
```
sudo pacman -Syu hdf5 protobuf openblas
```

* On Mac
```
brew install hdf5 protobuf openblas
```

Then, go back to your muopdb checkout and try building it
```
cargo build --release
```

# Benchmark
We will use `criterion` crate for benchmarking. Guide [here](https://bheisler.github.io/criterion.rs/book/). Use `cargo bench` to run our benchmarks.

# Profile
We will use `cargo flamegraph` for our benchmark. You can do something like:
```
cargo flamegraph --package <package_name> --unit-test -- <test_name>
```

For example, 
```
cargo flamegraph --package index --unit-test -- pq::tests::test_product_quantizer_simd
```

# Build an index
Make sure you have the following files
* Input: `/home/hieu/Downloads/sift-128-euclidean.hdf5`
* Config: `/mnt/muopdb/index_writer_config.yaml`

The content of config:
```
base_config:
  output_path: NONE
  dimension: 128
  max_memory_size: 1073741824
  file_size: 1073741824
  index_type: Spann
hnsw_config:
  num_layers: 4
  max_num_neighbors: 32
  ef_construction: 200
  reindex: false
  quantizer_type: NoQuantizer
  subvector_dimension: 0
  num_bits: 0
  num_training_rows: 0
  max_iteration: 0
  batch_size: 0
ivf_config:
  num_clusters: 5
  num_data_points: 10000
  max_clusters_per_vector: 1
  max_iteration: 1000
  batch_size: 4
  tolerance: 0.0
  max_posting_list_size: 1000
```

Then, go to your `muopdb` checkout and build
```
cargo build --release
```

Then run the `index_writer`
```
rm -rf /mnt/muopdb/data/hieu-reindex-1 && time env RUST_LOG=debug ./target/release/index_writer --input-path /home/hieu/Downloads/sift-128-euclidean.hdf5 --output-path /tmp/test_hieu --dataset-name "/train" --config-path=/mnt/muopdb/index_writer_config.yaml --index-type=spa
nn
```

# Run MuopDB locally
Make sure you setup the directory (I use `/mnt/muopdb`) as followed:
```
➜  muopdb git:(master) tree /mnt/muopdb
/mnt/muopdb
├── data
│   ├── hieu-no-reindex-1
│   │   ├── hnsw
│   │   │   ├── index
│   │   │   └── vector_storage
│   │   └── quantizer
│   │       ├── codebook
│   │       └── product_quantizer_config.yaml
│   ├── hieu-reindex-1
│   │   ├── hnsw
│   │   │   ├── index
│   │   │   └── vector_storage
│   │   └── quantizer
│   │       ├── codebook
│   │       └── product_quantizer_config.yaml
│   └── hieu-reindex-2
│       ├── hnsw
│       │   ├── index
│       │   ├── temp
│       │   └── vector_storage
│       └── quantizer
│           ├── codebook
│           └── product_quantizer_config.yaml
└── indices
    └── version_1
```

In `/mnt/indices/version_1`, it should have the list of indices in `/mnt/muopdb/data`:
```
➜  muopdb cat /mnt/muopdb/indices/version_1
{
  "indices": [
    {
      "name": "hieu-reindex-1"
    },
    {
      "name": "hieu-reindex-2"
    },
    {
      "name": "hieu-no-reindex-1"
    }
  ]
}
```

Then, go to you muopdb checkout and build
```
cargo build --release
```

Then, run the index server:
```
env RUST_LOG=debug ./target/release/index_server --node-id 0 --index-config-path /mnt/muopdb/indices --index-data-path /mnt/muopdb/data --port 9002
```

Then, run the CLI to query:
```
env RUST_LOG=info ./target/release/client --port=9002 --node-type=1 --index-name=hieu-no-reindex-1
```