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

# Run index_server locally
Check [Quick Start Guide](https://github.com/hicder/muopdb/?tab=readme-ov-file#quick-start) to create a collection and insert some documents to it.