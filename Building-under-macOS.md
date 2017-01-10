The library compiles and runs all tests under macOS Sierra (OS X). 

Tested with boost 1.60.

You may need to set the BOOT_ROOT cmake option to the root-path
of your local boost build.

```sh
# Check out the source code and prepare git sub-modules
git clone https://github.com/jgaa/restc-cpp.git
cd restc-cpp/
git submodule init
git submodule update

# Build the unittest library
cd externals/unittest-cpp/
mkdir build
cd build
cmake ..
make
cd ../../../

# Build the restc-cpp library with default options
mkdir build
cd build
cmake ..
make
cd ..

# Create Docker containers for testing.
# Uses localhost port 3000 - 3003 for mock services
./create-and-run-containers.sh

# Run unit tests and functional tests
./tests/run-tests.sh
```