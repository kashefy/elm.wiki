
### Getting your framework build up and running ###

The build is IDE agnostic and platform independent. After setting up all required dependencies, you configure the build for your toolchain/IDE of choice and build it.
Required tools:

* C++ build tools (e.g. gcc, clang, MinGW,...)
* [CMake](http://www.cmake.org/)
  
Dependencies:
  
You'll need to set up the following dependencies.You can build them from source or install them via your platforms package management software (e.g. Ubuntu's apt-get, Fedora's yum)
  
* [OpenCV](http://opencv.org/), version 2.4.x or later
* [Google Test framework](https://code.google.com/p/googletest/) (gtest), version 1.7 or later
* [Boost Libraries](http://www.boost.org/), version 1.54.0 or later (components used: system, filesystem)
  
  
Configure and Build:
  
We use cmake for configuring the build. This allows building for a variety of toolchains and IDEs and keeping the code independent of such.
  
Example cmake configuration command if dependencies are installed in the usual system paths (e.g. /usr/lib):
  
    cmake $SRC_DIR/elm
    make
  
Example cmake configuration command for when dependencies are in custom paths, or if you want to link against dependencies other than those installed under the usual system paths:
  
    cmake -DGTEST_ROOT=<gtest build dir> -DOpenCV_DIR=<opencv build dir> -DBOOST_ROOT=<boost build dir> -DBoost_NO_SYSTEM_PATHS=ON $SRC_DIR/elm
  
    cmake -DGTEST_ROOT=~/src/gtest-1.7.0 -DOpenCV_DIR=~/build/opencv/share/ -DBOOST_ROOT=~/build/boost/boost_1_57_0/ -DBoost_NO_SYSTEM_PATHS=ON $SRC_DIR/elm

Windows (MinGW):

    cmake -G "MinGW Makefiles" -DGTEST_ROOT=C:\src\gtest-1.7.0_mingw -DBOOST_ROOT=C:\build\boost_1_57_0_mingw -DBoost_USE_STATIC_LIBS=ON -DBoost_USE_MULTITHREADED=ON -DOpenCV_DIR=C:\OpenCV249\opencv\build\x86\mingw -DWITH_PCL=OFF -DWITH_MATIO=OFF C:\src\elm

Windows (VC12 2013) incomplete:

    cmake -G "NMake Makefiles" -DGTEST_ROOT=C:\src\gtest-1.7.0_msvc -DBOOST_ROOT=C:\build\boost_1_57_0_vc12 -DBoost_USE_STATIC_LIBS=ON -DBoost_USE_MULTITHREADED=ON -DOpenCV_DIR=C:\OpenCV249\opencv\build\OpenCVConfig.cmake -DWITH_PCL=OFF -DWITH_MATIO=OFF C:\src\elm

* How to run tests

Build the 'run_unittests' target and running the resulting executable binary runs the tests. Running the binary in a terminal displays test results.

* Deployment instructions

The installation step produces all artifacts to link against this framework.