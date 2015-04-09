Most dependencies may already be installed on your system. Some can be installed via your platforms package management software (e.g. Ubuntu's apt-get, Fedora's yum). Below are instructions for building dependencies from source. It may help looking at the configuration files for continuous integration (e.g. [travis.yml](https://github.com/kashefy/elm/blob/master/.travis.yml)) to learn specifics about the build instructions.

# Required Dependencies

## [OpenCV](http://opencv.org/)

Tested with version version 2.4.9 and 3.0 (alpha)

    git clone https://github.com/Itseez/opencv.git
    cd opencv
    mkdir build
    cd build
    cmake -DBUILD_SHARED_LIBS=OFF -DBUILD_DOCS=OFF -DBUILD_TESTS=OFF -DBUILD_PERF_TESTS=OFF -DBUILD_EXAMPLES=OFF -DBUILD_opencv_ts=OFF -DBUILD_opencv_gpu=OFF -DBUILD_opencv_java=OFF ..
    make -j2

## [Google Test framework](https://code.google.com/p/googletest/) (gtest)

Tested primarily with version 1.7

We want to link to gtest and gtest_main (the latter for executing tests)

    wget https://googletest.googlecode.com/files/gtest-1.7.0.zip
    unzip gtest-1.7.0.zip
    cd gtest-1.7.0
    cmake .
    make

Note for Ubuntu users running into the following linking error:

The error message looks something like
...undefined reference to symbol 'pthread_key_delete@@GLIBC_2.2.5'...
...'pthread_key_delete@@GLIBC_2.2.5' is defined in DSO /lib/x86_64-linux-gnu/libpthread.so.0 so try adding it to the linker command line...

Resolve by adding -pthread or -lpthread to the linker. You can do so by reconifuring CMake and adding the option:
-DCMAKE_EXE_LINKER_FLAGS="-pthread"

## [Boost Libraries](http://www.boost.org/)

Tested primarily with versions 1.46.1 and 1.57.

Installation:

Ubuntu 12.04:
    
    apt-get install libboost-system-dev libboost-filesystem-dev libboost-serialization-dev libboost-graph-dev

Or just install all Boost components by (package name: libboost-all-dev)



  