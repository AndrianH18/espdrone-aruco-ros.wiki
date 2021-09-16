Here are the steps to perform to prepare for flying the ESP-drone using this stack:

1. Preparing the room (environment) the drones will fly in
2. Creating an ArUco map file
3. Calibrating the drones' cameras
4. Creating drone and environment configuration files

> ***Note for DIP students:** steps 1 and 2 might have already been done for you. Please consult to us to verify this.*

## 1. Preparing the Room (Environment)

Enough number of ArUco markers need to be pasted evenly across the room/environment the drones will fly in (remember that pose estimation only works if at least 2 ArUco markers are visible by the drone's camera). This step creates an ArUco map, where multiple markers form a unique reference system.

**Example (obtained from [here](http://www.uco.es/investiga/grupos/ava/node/57)):**  
![aruco_map_example](https://github.com/AndrianH18/espdrone-aruco-ros/blob/main/documentation/img/room_setup_example.png)

There are several dictionaries (variants) of ArUco markers available. We recommend using the `ARUCO_MIP_36h12` library available for download [here](https://sourceforge.net/projects/aruco/files/aruco_mip_36h12_pdf.zip/download).  
  
If you would like to combine 2 sheets of paper into a bigger ArUco marker, we have provided 20 split `ARUCO_MIP_36h12` markers [here](https://github.com/AndrianH18/espdrone-aruco-ros/blob/main/documentation/aruco_mip_36h12_a3_size.rar). You can print these in A4 and combine them into (almost) A3 size.

**Important notes!**
* Each ArUco marker has its own numerical ID, 0 to 249 in the case of `ARUCO_MIP_36h12`. Make sure to keep track of which marker has which ID when you print them. Each marker has its ID faintly written on the bottom left corner.
* Do not use multiple markers with the same ID for the same room/environment.
* All markers must be of the same size.
* Try to paste all the markers upright.

## 2. Creating an ArUco Map File
An ArUco map file is required to be able to estimate the drones' pose. This file describes the ID and position of every ArUco marker in the environment we have prepared in the previous step.

To create the map file, we use a marker mapper program, which takes in pictures or video capturing the ArUco markers in the room and outputs a file describing the map. We do not have to use the drone's camera for creating the map file.

We recommend using the [ArUco MarkerMapper app](https://play.google.com/store/apps/details?id=com.uco.avaappbeta&hl=en_SG&gl=US) (only available for Android) as the phone has built-in camera and the app is quite easy to use. Alternatively, the program is also available for Linux and Windows [here](https://sourceforge.net/projects/markermapper/files/?source=navbar). Refer to the [official webpage](http://www.uco.es/investiga/grupos/ava/node/57/) for guide on how to use the Linux/Windows program.

The app/program will output a YML file as the map. **Copy this file to `espdrone-aruco-ros/espdrone_aruco_bringup/config/environment/aruco_maps`**. 

## 3. Calibrating the Drone's Camera
Since we rely on vision markers for localization, it is important to calibrate the camera of the drone (especially for wide-angle lenses). Perform the following steps **for each drone (camera)**. You only need to do this once for each drone, **unless the camera was replaced**.
1. Prepare a camera calibration checkerboard, such as [this one](https://github.com/AndrianH18/espdrone-aruco-ros/blob/main/documentation/checkerboard_7x9_20mm.pdf) (make sure to **print it on an A4 paper with 100% scale, no zooming** for this PDF). Then, turn on the ESP-drone and make sure that the drone and your computer are connected to the same Wifi network.
2. Launch the following launch file for camera calibration, **specifying the IP address of the drone** and the checkerboard size and square size (in meters). For example:
   ```bash
   roslaunch espdrone_aruco_bringup espdrone_cam_calib.launch drone_ip_addr:=192.168.0.112 checkerboard:=7x9 square_size:=0.02
   ```
   A calibration window showing the camera feed from the drone should then appear. A warning on the terminal saying "Camera calibration file not specified" is normal.
3. Try to get all bars on the calibration window to show green and be long enough, then click "Calibrate". The calculation can take some time. *It is okay to switch the drone off.*
4. After the calibration is complete, **click "Save" on the calibration window**. The full path to the saved calibration data is `/tmp/calibrationdata.tar.gz`. After the terminal reports that the calibration data has been saved, you may shut down the ROS (`Ctrl` + `C` on the terminal).
5. Unzip the saved file, then copy and rename the calibration file to the `espdrone_aruco_bringup` folder. **Replace `<new_file_name>` below with a sensible name, so you can identify which drone the camera is attached to.**
   ```bash
   # Unzip the calibration data...
   cd /tmp
   tar -xvf calibrationdata.tar.gz

   # Copy the file to 'espdrone_aruco_bringup' and rename it...
   cd /catkin_ws/src/espdrone-aruco-ros/espdrone_aruco_bringup/config/espdrone/camera_calib/
   cp /tmp/ost.yaml ./<new_file_name>.yaml
   ```

## 4. Drone and Environment Configuration File
Before launching the drones, you have to create several configuration files in YAML format:
### 1. Drone Configuration File
 * Describes the drone's IP address, whether you want to visualize the camera stream, and which calibration file is used (**make sure to use the correct file for the camera attached to the drone!**).
 * **Each drone has their own configuration file**.
 * The title of the configuration file determines the drone's name.
 * File location: `espdrone_aruco_bringup/config/espdrone`.
 * Example:  
   A file titled `espdrone1.yaml` with the following content:
   ```yaml
   drone_ip_addr   : "192.168.0.112"           # drone's IP address
   camera_info_file: "espdrone1_640x480.yaml"  # which calibration file to use
   visualize_output: "true"                    # see camera stream with detected markers drawn?
   ```
### 2. Environment/Map Configuration File
 * Describes the ArUco marker size, the map file to use, parameters related to ROS TF library (you shouldn't have to modify this).
 * Only one file is needed for each environment.
 * File title has no effect; it is only for identifying which environment the configuration file describes. 
 * File location: `espdrone_aruco_bringup/config/environment`.
 * Example:  
   A file titled `iot_lab.yaml` with the following content:
   ```yaml
   aruco_marker_size     : 0.16                        # size in meters
   aruco_map_config_file : "iot_lab_map.yml"           # which map file to use
   world_to_marker_map_tf: "0 0 0 0.5 -0.5 -0.5 0.5"   # world to marker map static TF
   marker_map_frame      : "aruco_map"                 # marker map frame ID, optional
   world_fixed_frame     : "map"                       # world fixed frame ID, optional
   ```
