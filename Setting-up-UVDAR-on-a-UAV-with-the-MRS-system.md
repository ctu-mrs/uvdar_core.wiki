The UVDAR system consists of these essential parts:
* Software
* UV emitting LED markers
* UV sensitive camera/s


Setting up the system therefore consists of preparing each of these parts.

Before setting everything up, you should make some choices that will inform the next steps:
* What is the layout the LED markers? They should be placed such that they can be seen from all reasonable directions.
We typically attach markers on the end of each arm, and we expand their horizontal viewing angle by making them out of two LEDs each, connected in parallel.
* Do you need to estimate the relative orientation of the UAVs?  This can be achieved by giving each marker a different signal ID.
Note that this means that you will be using up more of the limited (about 20) number of IDs available per UAV.
* How many cameras do you want to use with your system? Consider that each camera has the maximum field of view (FoV) of 185 degrees with the lenses we use, but not across the whole image.
For most purposes it is sufficient to use two cameras, but you will typically still have a blind spot like that.
Three cameras address this, but it is that much more work to set up and depending on your computer you may hit a throughput limit.
* What cameras will you be using? We have two variants of the UVDAR sensor currently in use - one with mvBlueFOX cameras and one with Basler cameras.
The former are the older, more mature implementation and they offer localization range of up to 15 meters, with stable framerate of 60 Hz (the cameras can provide more, but then the systme becomes sensitive to CPU load).
The latter is a newer implementation of the system - with the Basler cameras you can localize targets at up to 30 meters. The cameras also offer higher framerate - I suggest 120 Hz - which allows theoretically for more IDs and faster communication.
* Do you mainly intend to use UVDAR for relative localization of targets, or do you also want to use it for communication?




#Software
The system currently requires that the UAV in question is running the MRS system.
If it is not set up yet, install it from here [this](https://github.com/ctu-mrs/mrs_uav_system).
Afterwards, clone `uvdar_core` into a ROS workspaces and compile it.
You also need to set up a set of environmental variables in the system - typically by adding `export VARNAME=varvalue` in the `.bashrc` file.
If your cameras are of the BlueFOX family, the first of these variables are
* `BLUEFOX_UV=xxxx`
* `BLUEFOX_UV_EXPOSE_US=yyyy`
where `xxxx` is the device number of the BlueFOX camera - it can be typically found on a sticker on the device itself, or it can be retrieved with `rosrun bluefox2 bluefox2_list_cameras` command - and `yyyy` is the exposure rate for the camera, typically 500 (us).
If you are using multiple cameras, e.g. one oriented to the left, second to the right and third towards the back of the UAV, you will need to set these variables individually for each camera, e.g. 
* `BLUEFOX_UV_LEFT=xxxx`
* `BLUEFOX_UV_LEFT_EXPOSE_US=xxxx`
and these variable names must also be included in the launch file below.
With the Basler cameras, set the variables identically, only changing `BLUEFOX_UV_...` to `BASLER_UV_...`.

Additionally, your `.bashrc` should contain the `UAV_NAME` variable (e.g. `UAV14`) that denotes the name of the UAV associated with the **onboard computer** and `MRS_ID` variable (e.g. X14) that denotes the name of the UAV associated with the **physical frame**.

Once the variables are set (if you added them to `.bashrc`, you need to source the file first, or open a new terminal), you can run e.g.
```
roslaunch uvdar_core rw_three_sided.launch
```
for setup with three cameras, or
```
roslaunch uvdar_core rw_three_sided_basler.launch
```
However, you should make your own copy of the launcher file and modify it to correspond with your hardware setup.
For example, you should correct the `tf` frames of the cameras based on the given UAV frame.
These `tf` frames express the transformation of the camera **optical** frame w.r.t. the UAV body frame.
In our system the optical frame has the Z axis forwards, X axis pointing right and Y axis pointing down.
A UAV body frame has X axis pointing forwards, Y axis leftwards and Z upwards.
A great tool to correctly set up these transforms is `tf_reconfigure` found [here](https://github.com/ctu-mrs/mrs_utils). 

Once you set everything up, you will be able to use one of the included launcher files to activate the UVDAR system.

# Markers
The markers are blinking LEDs emitting at 395nm. The specific model we use in our lab we use ProLight PM2B-1LLE.
These are driven by specialized hardware drivers - we have multiple versions of these, and some of our UAVs have them attached to the main board itself.
We typically drive them with 200mA, which should produce approximately 276mW of radiometric power.
In order to expand their directional range we typically combine two of these at an angle of 90°.

The driver can be set up with the Baca protocol, with the specific syntax being used in the `led_manager` node.
Simply run `roslaunch uvdar_core led_manager.launch portname:=/dev/MRS_MODULE1`. If it does not work for you, try `MRS_MODULE2` or `MRS_MODULE3`.
If neither of these works, check the `udev` rules or consult a hardware engineer from MRS.
Once the `led_manger` is running, you can command it using ROS service calls it extends for you.
The quickest way to set them up is to call a service called `quick_start` with a number denoting the index of the blinking signal.
This will set the blinking bit-rate to 60 Hz and all the markers controlled with your driver will blink with the same selected signal.
If you need to observe the relative orientation of the UAV, you need to set each marker to an individual signal - more on this later.
The `led_manager` will output errors into the terminal saying that it timed out - this is normal.

# Camera
The UV cameras currently most used by us are based on the mvBlueFOX MLC200wG greyscale cameras. We equip them with a Sunnex DSL215 fisheye lenses with Midopt BP365-R6 filters attached with hot glue on the inner opening.
The lens with filter is then screwed into the mount on the camera board.
With the specific setup we use, they need to be screwed in relatively deep - approximately 3 mm of the threading should be still visible.
When we use the newer Basler daA1920-160um cameras, we use the same lens and filter.
Note that if you intend to use the Basler cameras, you must check if they are all able to run with the desired framerate (typically 120 Hz) on your system at the same time.
Due to its larger sensor chip, the field of view is on average slightly higher - more of the projection
In order to focus the lens, you need to attach a computer to the camera, with monitor for displaying its output.
You will need a decent light in the room for this, or you can do it outdoors.
If the cameras are of the mvBlueFOX family, I recommend using [our fork of the ROS driver](https://github.com/ctu-mrs/bluefox2) and [this one](https://github.com/ctu-mrs/pylon-ros-camera-mrs) for the Basler cameras.
Call `roslaunch bluefox2 single_nodelet.launch device:=#####` (`rolaunch pylon_camera pylon_camera_nodelete_new.launch BASLER_ID:=#####`) where `#####` is the device number of the BlueFOX (Basler) camera - it can be typically found on a sticker on the device itself, or it can be retrieved with `rosrun bluefox2 bluefox2_list_cameras` command (with the Pylon Viewer program for Basler).
Once the driver is running, the camera output can be viewed with any software able to display ROS image messages, such as `rqt_image_view` or `rviz`.
To properly focus the camera, screw the lens in or out until the viewed image is as sharp as you can make it.
Then - to ensure that the focus is really pixel-perfect - stop the driver and re-run it as `roslaunch bluefox2 single_nodelet.launch device:=##### expose_us:=500` (`rolaunch pylon_camera pylon_camera_nodelete_new.launch BASLER_ID:=##### EXPOSE_US:=500`) and point the camera at one of the active UV LEDs at approximately 5 m away. You need to focus the lens such that the marker appears as a dot that ideally covers a single pixel, with no blurring or halo around it.
Once this is done, ensure that the lens will not move when used - you need to preserve the focus. The way we do it is by applying hot glue on the exposed threading of the lens, such that once the glue cools down it will prevent the lens from turning without sufficient force to break the glue.

## Mask generation
Outside of simulation the image from the UV cameras will contain both the LED markers of the observing UAV itself - if it is equipped with them - and reflections from metallic parts of the oberver's own frame.
To address this, prepare an image mask that dictates which parts of the image must be excluded from processing.
The masks are images in the `.png` format with the same resolution as the camera image, such that white (`255`) pixels denote parts of the image that **will** be processed and black (`0`) denote parts that **will not be processed**. Other shades of grey are undefined.
Our approach to this is to first capture camera images at high exposure.
`uvdar_core` contains scripts for this task in the `scripts/utilities` folder, named `snap_sample_camera_pic_###.sh` where the `###` contains details of the given UAV setup.
Ideally, these images should be captured in sunlit room or outdoors for better visual clarity.
After you run the script, wait until all panes in the `image_saver` pane report having captured the images.
Copy these images over create the appropriate mask by manually painting black visible parts of the observer's frame onto white background.
Expand the masks by approximately half the width of the visible parts of the frame to account for flexing of the frame.
You should end up with binary black and white image. You can save it as an indexed `.png` with very small size.
In the real-world `launch` file for UVDAR you should set the `use_masks` parameter of the detector node to `true` and you should fill in the `mask_file_names` parameter with an array of the appropriate filenames as in 
```
 <rosparam param="mask_file_names" subst_value="True"> ["$(arg calibrations_folder)/masks/$(arg mrs_id)_$(arg left).png", "$(arg calibrations_folder)/masks/$(arg mrs_id)_$(arg right).png", "$(arg calibrations_folder)/masks/$(arg mrs_id)_$(arg back).png"] </rosparam
```
By default, we store our mask files in the [`mrs_uav_deployment`](https://github.com/ctu-mrs/mrs_uav_deployment) ROS package, under `config/uvdar_calibrations/masks` in the format of `XXX_YYYY.png` where `XXX` is the `MRS_ID` of the UAV frame and `YYYY` is the camera device ID.

## Calibration
Last step is to calibrate the cameras.
By calibration, we mean geometrical calibraiton.
To do this, you need [this fork](https://github.com/ctu-mrs/OCamCalib_UVDAR) of the OCamCalib toolbox and a calibration pattern such as the one described therein.
You can use the `record_calibration.sh` for the BlueFOX cameras (or `record_calibration_basler.sh` for the Basler cameras) in the `scripts/utilities` folder.
This script depends on [termviz](https://github.com/carzum/termviz), but you can alternatively use `rqt_image_view` to display the camera output.
It selects the last of the connected cameras - it is best to disconnect all but the one currently being calibrated or in the Basler camera case you select one by editing the associated `.yml` file.
Once run, it activates the chosen camera with similar exposure rate as what is used in deployment and starts recording its output into a `rosbag`.
A `termviz` tab will be opened - press `i` to switch it to video mode to see a rough camera view.
Activate the calibration pattern and move it across the camera image.
The views that are usable are those where all the markers in the calibration pattern are simultaneously visible.
You should have views that densely cover the center of the image, as well as views that densely cover each individual image corner and centers of the sides. Lastly, you should also have views that sparsely cover as large a part of the image as possible with the pattern.
Once done, stop the `rosbag` recording and transfer the `.bag` file into a computer with graphical output.
Play it back and store images with the desired views (`rqt_image_view` has this capability) in the format `i_##.jpg` where ## is the number of the image.
The images must be consecutive, starting with `1`.

Copy these images into the `OCamCalib` folder and run the `[ocam_calib.m](https://github.com/ctu-mrs/OCamCalib_UVDAR/blob/master/ocam_calib.m)` m-file with Matlab.
Load in all the images by setting the `i_` prefix and `jpg` format.
Click on `Extract UV markers` to get the marker positions.
Next, click on `Calibration` to get a rough calibration done.
With the calibration pattern used in the images in the fork's README, the pattern size is 6x4, since the intervals **between** the markers are counted and the squares the markers form are 50x50mm.
Otherwise, use the default values.
If the calibration succeeded, the next step is to find the camera center by clicking on `Find Center`. This step takes a relatively long time.
Once done, click on `Refine calibration` to improve the calibration with the new knowledge of the position of the camera center.
You can view the calibration results with `Reproject on images` and `Show calib results`. If the calibration went ell, the average error should be under 2 pixels.
Export the calibration by clicking `Export Data`.
The resulting text file must be linked in the real-world `launch` file in the `calib_files` parameter of the `uvdar_pose_calculator_node` as
```
<rosparam param="calib_files" subst_value="true"> ["$(arg calibrations_folder)/camera_calibrations/calib_results_bf_uv_$(arg left).txt", "$(arg calibrations_folder)/camera_calibrations/calib_results_bf_uv_$(arg right).txt", "$(arg calibrations_folder)/camera_calibrations/calib_results_bf_uv_$(arg back).txt"] </rosparam>
```
By default, we store our mask files in the [`mrs_uav_deployment`](https://github.com/ctu-mrs/mrs_uav_deployment) ROS package, under `config/uvdar_calibrations/camera_calibrations` in the format of `calib_results_CC_uv_YYYY.txt` where `CC` is the two-letter code for the camera type and `YYYY` is the camera device ID. 