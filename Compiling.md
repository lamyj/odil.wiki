These are generic compilation information. For more precise instructions, refer to the dedicated page of your system:
* [[OS X|Compiling-on-OS-X]]
* [Debian, Ubuntu](Compiling-on-Debian-or-Ubuntu)

Odil has the following mandatory dependencies:
* [Boost ASIO](http://www.boost.org/doc/libs/release/libs/asio/) and [Boost Filesystem](http://www.boost.org/doc/libs/release/libs/asio/)
* [ICU4C](https://ssl.icu-project.org/apiref/icu4c/)
* [JSONCpp](https://github.com/open-source-parsers/jsoncpp)
* [log4cpp](http://log4cpp.sourceforge.net/)

In addition, optional dependencies are:
* [Boost Python](http://www.boost.org/doc/libs/release/libs/asio/)
* [DCMTK](http://dicom.offis.de/dcmtk.php.en)

The compilation system is based on [CMake](https://cmake.org/), and the optional dependencies mentioned above are respectively required by the `BUILD_WRAPPERS` and `WITH_DCMTK` options, both of them defaulting to `ON`. 

The following points try to summarize the different difficulties encountered while compiling Odil:
* Odil uses C++11: some compilers default to C++98 and so must be explicitely switched to C++11 (or C++0x for the oldest ones)
* The path to JSONCpp must contain `json/json.h`, and not directly `json.h`. For example, on Ubuntu 14.04, this path must be `/usr/include/jsoncpp` and not `/usr/include/jsoncpp/json`
* Compiling the Python wrappers when multiple versions of Python and/or Boost Python are installed requires [[additional care|Compiling-wrappers-for-multiple-versions-of-Python]]