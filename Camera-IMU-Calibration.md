**The below instructions (and any in linked pages) need to be followed carefully!** An accurate camera-IMU calibration is very important for performance of monocular VIO. This page outlines our process for using XIVO with a brand-new sensor. All provided helper scripts assume that data is collected into a rosbag.

External tools we use are:
1. [imu_tk](https://bitbucket.org/alberto_pretto/imu_tk/src/master/) (distributed with XIVO in `thirdparty`)
2. [Kalibr](https://github.com/ethz-asl/kalibr)
3. [Allan Variance ROS](https://github.com/ori-drs/allan_variance_ros)

For convenience, we create a catkin workspace containing both Kalibr and Allan Variance ROS.


## Instructions for Calibration

### 1. IMU Noise and Drift Characterization

1. Collect ~4 hours of IMU data with no motion.
2. (An input to step 2.) Find the time duration `tau` at which the Allan variance stops changing. For example (using the Intel RealSense d435i)

```
python scripts/calibration/allan_plot.py --bag [/path/to/bag] --topic /camera/imu
```
produces the following Allan plots:


3. Use Allan Variance ROS to compute noise and drift parameters. (In the input `.yaml` file, put the approximate IMU sample rate (in Hz) for both the `measure_rate` and `imu_rate` fields.)



### 2. IMU Intrinsics Calibration

XIVO uses the scale-misalignment model given in [Tedaldi *et al.*][tedaldi_icra14] and implemented in . 

[tedaldi_icra14]: https://ieeexplore.ieee.org/abstract/document/6907297

### 3. Camera Intrinsics Calibration

### 4. Camera-IMU Extrinsics Calibration


## General Tips

### How do you know your calibration is good?

### What is "sufficiently exciting"?
