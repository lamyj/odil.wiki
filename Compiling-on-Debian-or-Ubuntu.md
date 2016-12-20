Official packages are available ([Debian](https://packages.debian.org/search?keywords=odil&searchon=sourcenames&suite=all&section=all), [Ubuntu](http://packages.ubuntu.com/search?keywords=odil&searchon=sourcenames&suite=all&section=all)), as well as [unofficial backports](https://github.com/lamyj/packages). If you want to compile from scratch, please proceed as follows.

* Install packages: 

        apt-get install build-essential cmake libdcmtk2-dev libjsoncpp-dev libicu-dev zlib1g-dev \
          libboost-dev libboost-filesystem-dev libboost-regex-dev libboost-python-dev \
          libboost-test-dev liblog4cpp5-dev python-dev python3-dev dcmtk pkg-config \
          python-nose python3-nose
* Fetch the [latest stable version](https://github.com/lamyj/odil/releases), unzip it
* From the source directory:

        mkdir build
        cd build
        cmake ..
        make

* Make sure everything compiled correctly:

        ../tests/run