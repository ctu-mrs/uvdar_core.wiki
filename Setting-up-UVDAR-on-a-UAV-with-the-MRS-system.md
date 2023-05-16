The UVDAR system consists of these essential parts:
* Software
* UV emitting LED markers
* UV sensitive camera/s


Setting up the system therefore consists of preparing each of these parts

#Software
The system currently requires that the UAV in question is running the MRS system.
Install it according to [this](https://github.com/ctu-mrs/mrs_uav_system).
Afterwards, clone `uvdar_core` into a ROS workspaces and compile it.
You also need to set up a set of environmental variables in the system - typically by adding `export VARNAME=varvalue` in the `.bashrc` file.
If your cameras are of the BlueFOX family, these variables are
* `BLUEFOX_UV=xxxx`
* `BLUEFOX_UV_EXPOSE_US=yyyy`
where `xxxx` is the device number of the BlueFOX camera - it can be typically found on a sticker on the device itself, or it can be retrieved with `rosrun bluefox2 bluefox2_list_cameras` command - and `yyyy` is the exposure rate for the camera, typically 500 (us).
If you are using multiple cameras, e.g. one oriented to the left, second to the right and third towards the back of the UAV, you will need to set these variables individually for each camera, e.g. 
* `BLUEFOX_UV_LEFT=xxxx`
* `BLUEFOX_UV_LEFT_EXPOSE_US=xxxx`
and these variable names must also be included in the launch file below.
Once the variables are set (if you added them to `.bashrc`, you need to source the file first, or open a new terminal), you can run e.g.
```
roslaunch uvdar_core rw_three_sided.launch
```
for setup with three cameras. However, you should make your own copy of the launcher file and modify it to correspond with your hardware setup.
For example, you should correct the `tf` frames of the cameras based on the given UAV frame. These `tf` frames express the transformation of the camera **optical** frame w.r.t. the UAV body frame.
In our system the optical frame has the Z axis forwards, X axis pointing right and Y axis pointing down.
A UAV body frame has X axis pointing forwards, Y axis leftwards and Z upwards.



These variables are 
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
The currently used UV cameras are based on the mvBlueFOX MLC200wG greyscale cameras. We equip them with a Sunnex DSL215 fisheye lenses with Midopt BP365-R6 filters attached with hot glue on the inner opening.
The lens with filter is then screwed into the mount on the camera board.
With the specific setup we use, they need to be screwed in relatively deep - approximately 3 mm of the threading should be still visible.
In order to focus the lens, you need to attach a computer to the camera, with monitor for displaying its output.
You will need a decent light in the room for this, or you can do it outdoors.
If the cameras are of the mvBlueFOX family, I recommend using the ROS driver.
Call `roslaunch bluefox2 single_nodelet.launch device:=#####` where `#####` is the device number of the BlueFOX camera - it can be typically found on a sticker on the device itself, or it can be retrieved with `rosrun bluefox2 bluefox2_list_cameras` command.
Once the driver is running, the camera output can be viewed with any software able to display ROS image messages, such as `rqt_image_view` or `rviz`.
To properly focus the camera, screw the lens in or out until the viewed image is as sharp as you can make it.
Then - to ensure that the focus is really pixel-perfect - stop the driver and re-run it as `roslaunch bluefox2 single_nodelet.launch device:=##### expose_us:=500` and point the camera at one of the active UV LEDs at approximately 5 m away. You need to focus the lens such that the marker appears as a dot that ideally covers a single pixel, with no blurring or halo around it.
Once this is done, ensure that the lens will not move when used - you need to preserve the focus. The way we do it is by applying hot glue on the exposed threading of the lens, such that once the glue cools down it will prevent the lens from turning without sufficient force to break the glue.
