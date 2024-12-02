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
Make sure you have the input file stored somewhere. I choose `/home/hieu/Downloads/sift-128-euclidean.hdf5`

Then, go to your `muopdb` checkout and build
```
cargo build --release
```

Then run the `index_writer`
```
rm -rf /mnt/muopdb/data/hieu-reindex-1 && time env RUST_LOG=debug ./target/release/index_writer --input-path /home/hieu/Downloads/sift-128-euclidean.hdf5 --output-path /mnt/muopdb/data/hieu-reindex-1 --dataset-name "/train" --reindex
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