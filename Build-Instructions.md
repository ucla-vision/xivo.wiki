Our lab's development environment is Ubuntu 20.04 and gcc9. We also support whatever environments the developers feel like supporting (currently Arch Linux and Mac OS). Instructions for Ubuntu 20.04 should also work for Ubuntu 18.04 as well.

## Step 1: Install OpenCV + OpenCV_Contrib

1. Download and checkout the 3.4 branch, then `cd` to the main OpenCV repository:
```
$ git clone https://github.com/opencv/opencv.git
$ cd opencv
$ git checkout 3.4
$ cd ..
$ git clone https://github.com/opencv/opencv_contrib.git
$ cd opencv_contrib
$ git checkout 3.4
$ cd ../opencv
```

2. Configure OpenCV using Cmake. (This differs by platform.)

The default value of `OPENCV_INSTALL_LOCATION` is `/usr/local`. This is not desirable 

**Ubuntu 20.04:**
```
$ cmake .. \
    -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=OPENCV_INSTALL_LOCATION \
    -D ENABLE_FAST_MATH=1 \
    -D CUDA_FAST_MATH=1 \
    -D OPENCV_ENABLE_NONFREE=ON \
    -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules \
```

**Arch Linux:**
```
$ cmake .. \
    -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=OPENCV_INSTALL_LOCATION \
    -D ENABLE_FAST_MATH=1 \
    -D CUDA_FAST_MATH=1 \
    -D OPENCV_ENABLE_NONFREE=ON \
    -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules \
    -D CMAKE_EXE_LINKER_FLAGS=-lcblas \
    -D CMAKE_SHARED_LINKER_FLAGS=-lcblas
```

**Mac OS:**
```
[fill this in later]
```


## Step 2: Build Xivo

**Ubuntu:**
```
$ git clone https://github.com/ucla-vision/xivo.git
$ cd xivo
$ ./build.sh
```

**Arch Linux:**
```
$ git clone https://github.com/ucla-vision/xivo.git
$ cd xivo
$ ./build_arch.sh
```