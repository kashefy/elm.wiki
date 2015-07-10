# Optional Dependencies

You can build the ELM project with additional features if support for additional dependencies is available.

## [PCL (Point Cloud Library)](http://pointclouds.org/)

Adds the following features to your ELM build:
* Enables adding Point Clouds to Signal objects
* Conversion between Point Clouds and OpenCV Mat of floats
* [ICP](http://pointclouds.org/documentation/tutorials/iterative_closest_point.php) algorithm as a Layer
* [Point Cloud triangulation using Greey Projection](http://pointclouds.org/documentation/tutorials/greedy_projection.php) imeplemented as a layer.

Ubuntu 12.04:
    add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl
    apt-get install libpcl-all

Add PCL support to ELM by adding "-DWITH_PCL=ON" to your cmake command.

## [MAT File I/O Library (MATIO)](http://sourceforge.net/projects/matio/files/)

Adds:
* MATLAB .mat file parser
* importing [NYU Depth v2](http://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html) dataset (RGB-D)

First we need to build HDF5 from source:

    sudo apt-get install gfortran fort77
    cd ~/src
    wget https://www.hdfgroup.org/ftp/HDF5/releases/hdf5-1.8.14/src/hdf5-1.8.14.tar.gz
    tar -xzf hdf5-1.8.14.tar.gz
    cd hdf5-1.8.14
    mkdir ~/build/hdf5
    ./configure --prefix=`readlink -f ../hdf5` --enable-fortran --enable-fortran2003 --with-default-api-version=v18 > /dev/null
    make
    make install

Building MATIO:

    cd ~/src
    wget http://downloads.sourceforge.net/project/matio/matio/1.5.2/matio-1.5.2.tar.gz
    tar -xzf matio-1.5.2.tar.gz
    cd matio-1.5.2
    mkdir ~/build/matio
    ./configure --prefix=`readlink -f ~/build/matio` --enable-mat73=yes --with-default-file-ver=7.3 --with-hdf5=`readlink -f ~/build/hdf5`
    make
    make install

Add PCL support to ELM by adding "-DWITH_MATIO=ON -DMATIO_DIR=~/build/matio -DHDF5_DIR=~/build/hdf5" to your cmake command.