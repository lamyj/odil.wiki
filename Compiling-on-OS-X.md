* Install [Homebrew](http://brew.sh/)
* Install a few Homebrew packages: 
    
        brew install boost dcmtk icu4c jsoncpp ninja pkg-config

* Fetch the [latest stable version](https://github.com/lamyj/odil/releases), unzip it
* From the source directory:

        mkdir build
        cd build
        export PKG_CONFIG_PATH=/usr/local/lib 
        cmake -G Ninja \
          -D CMAKE_CXX_FLAGS="-std=c++11 -I /usr/local/include" \
          -D CMAKE_SHARED_LINKER_FLAGS="-L /usr/local/lib" \
          -D CMAKE_EXE_LINKER_FLAGS="-L /usr/local/lib" \
          -D ICU_INCLUDE_DIR=/usr/local/Cellar/icu4c/55.1/include \
          -D ICU_LIBRARY=/usr/local/Cellar/icu4c/55.1/lib/libicuuc.dylib \
          ..
* Make sure everything compiled correctly:

        ../tests/run.sh
        ninja