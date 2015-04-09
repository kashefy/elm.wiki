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


## MATIO

Adds:
* MATLAB .mat file parser
* importing [NYU Depth v2](http://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html) dataset (RGB-D)