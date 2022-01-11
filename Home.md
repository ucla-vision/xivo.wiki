Xivo is a filtering-based visual-inertial odometry (VIO) system. At its core, Xivo is an Extended Kalman Filter (EKF) with additional image processing and mapping capabilities. A diagram of its components is shown below.

![Xivo Overview Diagram](https://raw.githubusercontent.com/ucla-vision/xivo/devel/misc/XIVO_Overview.png)

IMU measurements are implemented as model inputs. `EKF State Prediction` occurs whenever a new IMU measurement is acquired, typically at a frequency of hundreds of Hz. Pixel coordinates of tracked features are se