# The below instructions (and any in linked pages) need to be followed carefully!

An accurate camera-IMU calibration is very important for performance of monocular VIO. This page outlines our process for using XIVO with a brand-new sensor. All provided helper scripts assume that data is collected into a rosbag.

External tools we use are:
1. [imu_tk](https://bitbucket.org/alberto_pretto/imu_tk/src/master/) (distributed with XIVO in `thirdparty`)
2. [Kalibr](https://github.com/ethz-asl/kalibr)
3. [Allan Variance ROS](https://github.com/ori-drs/allan_variance_ros)


## Instructions for Calibration

### 1. Find a sample time duration `tau`.

The time duration `tau` will be used in IMU intrinsic calibration.

1. Collect several minutes of data where the IMU is not moving.
2. For both the gyroscope and accelerometer, compute the Allan variance using many interval lengths using our provided script and find the value above which all Allan variances stop changing. For example (using the Intel RealSense d435i)

```
python scripts/calibration/allan_plot.py --bag [/path/to/bag] --topic /camera/imu
```
produces the following Allan plots:


### 2. IMU Intrinsics Calibration

XIVO uses the scale-misalignment model given in [Tedaldi *et al.*][tedaldi_icra14] and implemented in imu_tk. Follow the instructions in the paper to collect a sequence.
- The initial static interval period should be roughly `tau` seconds long.
- Although only a minimum of 9 short (3-4 second) intervals, each at a different orientation, are required, we recommend collecting 40-50 intervals. This provides more data to imu_tk in case it is not able to perfectly extract 9 perfect intervals.
- Edit imu_tk's sample application `thirdparty/imu_tk/apps/test_imu_calib.cpp` with your values of `tau`, local gravity magnitude, and initial guesses for bias and scale. The sample file `test_imu_calib.cpp` illustrates a case where raw IMU measurements are not given in typical SI units (e.g. meters, radians). We also provide a sample file `thirdparty/imu_tk/apps/phab_calib.cpp` that is appropriate for a sensor that outputs measurements in typical SI units.
- The script `scripts/calibration/extract_rosbag_for_imutk.py` extracts accelerometer and gyroscope data from a rosbag into the format that imu_tk expects.

[tedaldi_icra14]: https://ieeexplore.ieee.org/abstract/document/6907297


### 3. IMU Noise and Drift Characterization

1. Collect ~4 hours of IMU data with no motion.
2. Use Allan Variance ROS to compute noise and drift parameters. (In the input `.yaml` file, put the approximate IMU sample rate (in Hz) for both the `measure_rate` and `imu_rate` fields.)



### 4. Camera Intrinsics Calibration

Use Kalibr's [camera calibration tool](https://github.com/ethz-asl/kalibr/wiki/multiple-camera-calibration).

### 5. Camera-IMU Extrinsics Calibration

1. Correct the IMU values.
2. Create a 




## General Tips

### How do you know your calibration is good?

### What is "sufficiently exciting"?
