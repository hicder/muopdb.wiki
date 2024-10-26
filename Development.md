# Dependencies
Most of the dependencies are fetched through Cargo, so it's automatically handled.
The only manual dependencies you'll need is HDF5. You can probably use the hdf5 shipped with your system/distro

To install hdf5 library to a custom location and use it:
* On Linux
```
sudo pacman -Syu hdf5
```

* On Mac
```
brew install hdf5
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
