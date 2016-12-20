Official packages are available ([Debian](https://packages.debian.org/search?keywords=odil&searchon=sourcenames&suite=all&section=all), [Ubuntu](http://packages.ubuntu.com/search?keywords=odil&searchon=sourcenames&suite=all&section=all)), as well as [unofficial backports](https://github.com/lamyj/packages). If you want to compile from scratch, please proceed as follows.

* Install packages: 

        apt-get install cmake pkg-config libjsoncpp-dev libdcmtk-dev libicu-dev zlib1g-dev uuid-dev libboost-dev libboost-filesystem-dev libboost-python-dev liblog4cpp5-dev libboost-test-dev dcmtk python-all-dev python3-all-dev python-nose python3-nose
* Fetch the [latest stable version](https://github.com/lamyj/odil/releases), unzip it
* From the source directory:

        mkdir build
        cd build
        cmake ..
        make

* Make sure everything compiled correctly:

        ../tests/run