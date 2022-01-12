## Short Demo Sequences

We provide several sequences recorded by a [Tango](https://en.wikipedia.org/wiki/Tango_(platform)) platform. The images are recorded at 30 Hz in VGA (640x480) size, and the inertial measurements are recorded at 200 Hz. You can download the sequences [here][xivo_download] as compressed files (`.tar.gz`) or ROS bags (`.bag`). 

Configuration files for this sequence include:
- Batch-mode application input file: [`cfg/vio.json`][phab_overall]
- Batch-mode viewer configuration file: [`cfg/phab_viewer.json`][phab_viewer]
- Algorithm parameters: [`cfg/phab.json`][phab_camera]

The names of the three sequences are:
- `data9_workbench`
- `data19_cam`
- `data5_cam_imu`

[xivo_download]: https://www.dropbox.com/sh/0w5b7fglxf3li2l/AABAGYTU8QCq-vPuD-cqO4xta?dl=0
[phab_overall]: https://github.com/ucla-vision/xivo/blob/devel/cfg/vio.json
[phab_viewer]: https://github.com/ucla-vision/xivo/blob/devel/cfg/phab_viewer.json
[phab_camera]: https://github.com/ucla-vision/xivo/blob/devel/cfg/phab.json


## TUM Visual Inertial Dataset

We also provide configuration files for running XIVO on the six "room" sequences in the TUM Visual Inertial Dataset. Since the dataset is stereo and XIVO is built for monocular systems, we provide a configuration file for running XIVO with each camera individually.

Configuration files are:
- Batch-mode application input file: [`cfg/tumvi.json`][tumvi_overall] (Edit parameter `estimator_cfg` to decide which camera of the stereo pair to use.)
- Batch-mode viewer configuration file: [`cfg/viewer.json`][tumvi_viewer]
- Algorithm parameters: [`cfg/tumvi_cam0.json`][tumvi_cam0], [`cfg/tumvi_cam1.json`][tumvi_cam1]

[tum_website]: https://vision.in.tum.de/data/datasets/visual-inertial-dataset
[tumvi_overall]: https://github.com/ucla-vision/xivo/blob/devel/cfg/tumvi.json
[tumvi_viewer]: https://github.com/ucla-vision/xivo/blob/devel/cfg/viewer.json
[tumvi_cam0]: https://github.com/ucla-vision/xivo/blob/devel/cfg/tumvi_cam0.json
[tumvi_cam1]: https://github.com/ucla-vision/xivo/blob/devel/cfg/tumvi_cam1.json