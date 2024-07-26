### Ubuntu 24.04

#### Qore

```
# install dependencies
sudo apt install -y \
    cmake \
    pkg-config \
    flex \
    bison \
    libmpfr-dev \
    libpcre3-dev \
    libssl-dev \
    zlib1g-dev \
    libbz2-dev \
    doxygen

# checkout Qore sources, configure, and build
git clone https://github.com/qorelanguage/qore.git
cd qore
mkdir build
cd build
cmake .. -DSINGLE_COMPILATION_UNIT=1 -DCMAKE_BUILD_TYPE=release
make && sudo make install

# test install
../examples/test/qlib/DataProvider/DataProvider.qtest -vv 
```

#### v8 Module

```
# install dependencies
sudo apt install -y \
    libnode-dev

# checkout Qore v8 module sources, configure, and build
git clone https://github.com/qorelanguage/module-v8.git
cd qore
mkdir build
cd build
cmake .. -DSINGLE_COMPILATION_UNIT=1 -DCMAKE_BUILD_TYPE=release
make && sudo make install

# test install
../test/v8.qtest -vv
```
