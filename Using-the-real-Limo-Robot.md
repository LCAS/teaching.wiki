The goal of this workshop is to make you familiar with the LIMO robot platform which will be used throughout all remaining workshop sessions. This includes the robot's components and functionality, tools for remote operation, software development and simulation. We are going to use Visual Studio Code (VSCode) which will serve as a development platform but also enable remote interaction with the robot.

# 1 Get to know your LIMO
 * Check the [manufacturer's webpage](https://global.agilex.ai/products/limo) and read Sections 1.1-1.6 of the [manual](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md) whilst inspecting the real robot and its components.
 * If you have a mobile phone, try out the remote controller phone app by following the instructions in [Section 1.8](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md#18-instructions-on-operation) of the manual. Try it out and joystick the robot around in different configurations (differential and Ackerman drives). Switch back to the differential drive at the end (orange lights).

# 2 Setup
This might be a lengthy procedure during first-time use so brace yourselves for some waiting time between the steps. The good news is that the next time this all should be doable in a matter of minutes.

  ## Battery
  * Ensure you insert the battery correctly (so that the ribbon is underneath it)
  
  ## Power up
  * Press and hold the power button for about 5 seconds (until it beeps) to turn the robot on


  ## IP address
  The robot is connected wirelessly to the lab network (if it is not please ask a member of staff for details). To establish a connection with your LIMO, we need to find out its IP address. Open the terminal and type `ip a` using the robot's touchscreen keyboard (see next paragraph on how to switch it on). Note the `inet` address associated with the `wlan0` device. Note this _limo_IP_ address down. You will need to repeat that procedure at the start of each session.

  To enable the robot's touchscreen keyboard, first check if there is a small four-square icon on the desktop's top bar and if yes, select `Show Onboard`. If not, this can be enabled from `Settings`(a "power-cog" icon on the very right side of the top bar)`/System Seetings.../Universal Access/Typing/On Screen Keyboard`. 

<!--
  ## VNC server setup (needed once)
  Find out from a member of staff if your robot is not yet configured for the remote connection. If it is not then perform the following steps:

  * Search for the Startup Applications tool and add the vino VNC (Virtual Network Computing) server to the start-up programmes: `Name: vino`, `Command: /usr/lib/vino/vino-server`, `Comment: start VNC server`. Save and close.

  * Set the following options in a terminal window:
    ```
    gsettings set org.gnome.Vino prompt-enabled false
    gsettings set org.gnome.Vino authentication-methods '[]'
    gsettings set org.gnome.Vino require-encryption false
    ``` 

  * Reboot the robot by issuing the `reboot` command in the terminal.
-->
## Remote connection
  * Connect to the robot using SSH. In VSC, first, connect to the robot by SSH (install `Remote - SSH` in the Extensions tab if required):
    * Show All Commands (`Ctrl` + `Shift` + `P`) and then start typing `Remote-SSH: Connect to Host…`.  
    * `Add New SSH Host..` `ssh agilex@limo_IP` and `Select SSH configuration file to update:` select `.ssh/config`.
    * Press `Connect` in the `Host added!` window.
    * Specify remote platform: `Linux` and enter password: `agx`.

  You should be now remotely connected to the robot.

## Build and run the ROS2 container
  The ROS2 functionality for the LIMO robots is wrapped up into a docker container which is provided through [limo_ros2](https://github.com/LCAS/limo_ros2) repository. To connect to the docker in VSCode, in Explorer (`Ctrl` + `Shift` + `E`) choose `Open Folder` and check if the `limo_ros2` folder exists on the robot. 
  * If yes, scroll down and select that folder from the list. Then pull any potential changes from the `limo_ros2` repository by issuing the `git pull` command from the terminal. 
  * If no, choose `Clone Repository` instead and provide `https://github.com/LCAS/limo_ros2` as the address. Wait for the files to download.

Now, VSC will detect the docker environment in `limo_ros2` and will ask you for the folder to be `Reopen in Container`. This step might take some time to complete if your docker image needs to be pulled first, but after that first time, it should generally not take too long. At the end, your ROS2 docker container is up and running and you can use it as a separate remote machine from VSC. 

## Robot bring up

  Now build the ROS2 workspace and launch the robot and its sensors:
  * In a new docker terminal (`Ctrl` + `Shift` + `'`): `./build.sh`
  * In another terminal:
    ```
    # source the workspace and bringup robot
    . install/setup.bash && ros2 launch limo_bringup limo_start.launch.py
    ```
  * In another terminal:
    ```
    # source the workspace and bringup the camera
    . install/setup.bash && ros2 launch astra_camera dabai.launch.py
    ```
Your robot hardware is up and running! More detailed instructions are included in the [limo_ros2](https://github.com/LCAS/limo_ros2#use-limo_ros2-packages) repository.

# 3 Basic operations

1. Inspect the robot's nodes and topics by using the `ros2 node` and `ros2 topic` commands (in a new terminal, no need to source this time). When you type the command without any additional arguments, you should see all available options. Display and compare the format of the following topics `/odom`, `/scan`, `/tf` and `/camera/color/image_raw`. You might want to also refer to the official [node](https://docs.ros.org/en/foxy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) and [topic](https://docs.ros.org/en/foxy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) tutorials.

2. Now, let us use the graphical visualiser [RVIZ](https://github.com/ros2/rviz) to look at the robot and its sensor topics. Start by typing `rviz2 -d src/limo_description/rviz/model_sensors_real.rviz` which uses a pre-defined configuration file, and you should see the interface with a robot model and its sensor data displayed in the robot's touch screen (and your VNC screen too!). To get familiar with the interface, adjust the laser scan visualisation options and see how these affect the output. Try to add new visualisation for sensors not included in the provided configuration (e.g. odometry).

3. Teleoperation. Leave the RVIZ running. In a new terminal start the keyboard teleoperation node `ros2 run teleop_twist_keyboard teleop_twist_keyboard` and drive the robot around using the keyboard. Have fun, but pay attention to other robots and your human fellows, though!

4. Let's now send some basic robot control commands using ROS topics. The robot's speed can be controlled by the `/cmd_vel` topic. Use the `ros2 topic pub` functionality to send a single `Twist` message (linear and angular velocity command) as in this example:
   ```
   ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.5}}"
   ``` 
   Now, adjust the linear components of the `Twist` message and see the resulting trajectory.

5. Using your knowledge of the topic publishing, issue a series of commands that will drive the robot:
   * in a circle with a radius of 0.5 m;
   * in a 1 m square.

   Try using as few commands as possible.

---

# Setup notes

## update installation

* make some space: `docker system prune -a` and `sudo apt-get purge "libre-office*"`
* install `docker compose`: execute `.devcontainer/on_limo/install-docker-compose.sh` from limo_ros2 repo



