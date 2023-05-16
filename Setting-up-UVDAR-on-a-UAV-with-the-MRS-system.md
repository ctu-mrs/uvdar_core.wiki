The UVDAR system consists of these essential parts:
* UV emitting LED markers
* UV sensitive camera/s
* Software

Setting up the system therefore consists of preparing each of these parts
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
If the cameras are of the mvBlueFOX family, I recommend using the ROS driver.
Call `rolaunch bluefox2 single_nodelet.launch device:=#####` where `#####` is the device number of the BlueFOX camera - it can be typically found on a sticker on the device itself, or it can be retrieved with `rosrun bluefox2 bluefox2_list_cameras` command.
Once the driver is running, the camera output can be viewed with any software able to display ROS image messages, such as `rqt_image_view` or `rviz`.
