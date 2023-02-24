# Algorithm Overview

XIVO is a filtering-based visual-inertial odometry (VIO) system. At its core, XIVO is an Extended Kalman Filter (EKF) with additional image processing and mapping capabilities. A diagram of its components is shown below.

![XIVO Overview Diagram](https://raw.githubusercontent.com/ucla-vision/xivo/devel/misc/XIVO_Overview.png)

IMU measurements are implemented as model inputs. `EKF State Prediction` occurs whenever a new IMU measurement is acquired, typically at a frequency of hundreds of Hz. Pixel coordinates of tracked features are sensor measurements. `EKF Measurement Prediction`, `Image Processing`, and `EKF Measurement Update` occur whenever a new RGB image is acquired, typically at a frequency of dozens of Hz. `Mapping` searches for loop closures and solves the bundle adjustment problem in the background.

## Coordinate Frames
- Spatial/world frame `s` - A static frame that is never moving. For issues related to observability, it is fixed to be the position and orientation of the IMU at startup.
- Body/IMU frame `b` - A frame attached to the IMU. The exact direction of the axes are determined by the manufacturer and how the IMU is mounted.
- Camera frame `c` - A frame attached to the camera's pinhole. The `Z` axis points outward perpendicular to the image plane. The `X` axis points horizontally to the right side of the image plane. The `Y` axis completes the triad, i.e. the `Y` axis points down.
- Pixel frame `p` - A 2D frame whose origin is the top-left corner of the image. The projection operator and the camera intrinsics map points in the `c` frame with units of meters to points in the `p` frame with units of pixels.
- Gravity frame `g` - A frame that is aligned with gravity and co-located with the `b` frame. In this frame, gravitational acceleration has value `[0, 0, -9.8]`.


## Sparse Map Description

XIVO's map is a collection of point features (e.g. SIFT, FAST, BRISK, ORB) detected and tracked over multiple images and *groups* organized into a graph, pictured below.

![Map 0](https://raw.githubusercontent.com/ucla-vision/xivo/devel/misc/XIVO_Map.png)

In the context of XIVO's map, a *group* is the position of the robot at an instance in time when an image was received, i.e. the rotation and translation that describes the pose of the `b` frame relative to the `s` frame at an instance in time when an image was received. A directed edge from a group to a feature means that the feature was visible in the image associated with the group. The position and covariance of both features and groups are estimated in the EKF. Two groups are *co-visible* if they both contain an edge to the same feature. For reasons related to observability, one group, designated the *Reference Group* or *Gauge Group*, is fixed -- the filter estimates positions and orientations relative to relative to the Reference Group until co-visibility with the Reference Group is lost -- there is therefore no uncertainty in the position of the Reference Group.

When co-visibility with the Reference Group is lost, the co-visible group with the smallest covariance is fixed as the new Reference Group:

![Map 1](https://raw.githubusercontent.com/ucla-vision/xivo/devel/misc/XIVO_Map_2nd_ref.png)

This second Reference Group's position relative to the original Reference becomes a fixed value in the state estimation algorithm.

## Life of a Feature
The state of a tracked feature, from birth to death, is shown below.

![Feature Life Diagram](https://raw.githubusercontent.com/ucla-vision/xivo/devel/misc/XIVO_Feature_Lifetime.png)

Tracked features are *2D* points located in multiple images. However, the EKF needs to maintain an estimate of the feature's *3D* location. Therefore, we wait until the feature has been successfully tracked by the subfilter for `subfilter.ready_steps` frames (a parameter in a [[Configuration File]]) in an initialization phase before incorporating it into the EKF. During this phase, a subfilter and triangulation is used to estimate the feature's depth. This depth estimate is then used as the initial value of the feature's position in the filter.

A feature will "die" if the feature tracker loses track (presumably because it goes out of view) and if it is marked an outlier. Features in `Limbo` will be used to search for loop closures and solve bundle adjustment. If using MSCKF measurement updates (optional), features in transition to `Limbo` provide one-time measurement updates.



## Description of Components

### Filtering
Please see [our equations document](https://github.com/ucla-vision/xivo/blob/devel/doc/doc.pdf) for a detailed description.

### Feature Detection and Tracking
Upon receiving the first image, XIVO's feature detector detects at least `tracker_cfg.num_features_min` and up to `tracker_cfg.num_features_max` features. In subsequent frames, the Tracker uses [Lucas-Kanade Optical Flow](https://nanonets.com/blog/optical-flow/) to search for features already existing in the last frame. Features that go out of view are marked as `TrackStatus::DROPPED`. New features are then detected to replace any dropped features.


### Depth Estimation for Feature Initialization
Please see [our equations document](https://github.com/ucla-vision/xivo/blob/devel/doc/doc.pdf) for a detailed description.

### Outlier Rejection
XIVO uses [Mahalanobis Gating](https://en.wikipedia.org/wiki/Mahalanobis_distance) and [One-Pt RANSAC](https://www.doc.ic.ac.uk/~ajd/Publications/civera_etal_jfr2010.pdf) to reject outlier tracks produced by image processing. Both components are optional. If using both, One-Pt RANSAC is performed after Mahalanobis Gating.

In Mahalanobis Gating, features with a Mahalanobis Distance greater than `MH_thresh` (a configuration parameter) are rejected. In the event that the number of tracked features is very small (less than the configuration parameter `min_inliers`), `MH_thresh` can be iteratively multiplied by a factor of `MH_adjust_factor` (a configuration parameter `>= 1.0`) until the number of tracked features is equal to `min_inliers`.


### Loop Closure
- While features are tracked, we extract [BRIEF descriptors](https://docs.opencv.org/3.4.17/dc/d7d/tutorial_py_brief.html).
- When features are dropped from the main filter, their references are moved to a persistent map object and descriptors added to a [DBoW2](https://github.com/dorian3d/DBoW2) bag of words database.
- At each timestep, we attempt to match the latest descriptor extracted for each instate feature with any descriptor in the persistent map. Two descriptors ``match" if their Hamming distance is below a specified threshold.
- PnP RANSAC is then used to reject incorrect feature matches.
- Finally, an additional out-of-state measurement update is applied in the EKF for the matched features. Please see [our equations document](https://github.com/ucla-vision/xivo/blob/devel/doc/doc.pdf) for more details.


# Implementation

Xivo is implemented in C++ in an object-oriented paradigm. A list of objects is shown below. Major components, shown in blue boxes, are [singletons](https://www.oreilly.com/library/view/c-cookbook/0596007612/ch08s10.html). The map is a collection of `Feature` and `Group` (past poses at times RGB images were taken) objects created by the `MemoryManager` and accessible through the `Graph` and `Mapper`. `Feature` and `Group` objects are not contained within any of the singletons, but are designed to be accessed through the `Graph` and `Mapper` objects. `Graph` contains references to features and groups whose state is currently part of the EKF and the `Mapper` contains references to features and groups in `Limbo`.

![C++ Objects](https://raw.githubusercontent.com/ucla-vision/xivo/devel/misc/XIVO_Objects.png)