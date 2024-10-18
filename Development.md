## Dependencies
Most of the dependencies are fetched through Cargo, so it's automatically handled.
The only manual dependencies you'll need is HDF5. The `hdf5` crate is only compatible with the old version of HDF5 on the system.

To install hdf5 library to a custom location and use it:
```
export SRC_DIR=/home/hieu/code
export HDF5_DIR=/home/hieu/code/deps/hdf5-1_10_11 # or any directory should be fine

# Clone the source for HDF5
cd $SRC_DIR
git clone https://github.com/HDFGroup/hdf5.git
cd hdf5

# Checkout this version
git checkout hdf5-1_10_11

# Install
cmake -DCMAKE_INSTALL_PREFIX:PATH=$HDF5_DIR .. && cmake --build . --target install --config Release -j 5
```

Then, go back to your muopdb checkout and try building it
```
HDF5_DIR=/home/hieu/code/deps/hdf5-1_10_11 cargo build --release
```