Most dependencies may already be installed on your system. Some can be installed via your platforms package management software (e.g. Ubuntu's apt-get, Fedora's yum). Below are instructions for building dependencies from source. It may help looking at the configuration files for continuous integration (e.g. [travis.yml](https://github.com/kashefy/elm/blob/master/.travis.yml)) to learn specifics about the build instructions.

# Required Dependencies

## [OpenCV](http://opencv.org/)

Tested with version version 2.4.9 and 3.0 (alpha)

### Linux
    git clone https://github.com/Itseez/opencv.git
    cd opencv
    mkdir build
    cd build
    cmake -DBUILD_SHARED_LIBS=OFF -DBUILD_DOCS=OFF -DBUILD_TESTS=OFF -DBUILD_PERF_TESTS=OFF -DBUILD_EXAMPLES=OFF -DBUILD_opencv_ts=OFF -DBUILD_opencv_gpu=OFF -DBUILD_opencv_java=OFF ..
    make -j2`

* [Google Test framework](https://code.google.com/p/googletest/) (gtest)

Tested primarily with version 1.7


* [Boost Libraries](http://www.boost.org/)

Tested primarily with 1.46 and 1.57
  