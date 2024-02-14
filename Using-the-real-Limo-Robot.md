The goal of this workshop is to make you familiar with the LIMO robot platform which will be used throughout all remaining workshop sessions. This includes the robot's components and functionality, tools for remote operation, software development and simulation. We are going to use Visual Studio Code (VSCode) which will serve as a development platform but also enable remote interaction with the robot.

# 1 Get to know your LIMO
 * Check the [manufacturer's webpage](https://global.agilex.ai/products/limo) and read Sections 1.1-1.6 of the [manual](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md) whilst inspecting the real robot and its components.
(Unfortunately the app suggested in [Section 1.8](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md#18-instructions-on-operation) of the manual does not exist in UK app stores.)

# 2 Setup
This might be a lengthy procedure during first-time use so brace yourselves for some waiting time between the steps. The good news is that the next time this all should be doable in a matter of minutes.

  ## Battery
  * Ensure you insert the battery correctly (so that the ribbon is underneath it)
  
  ## Power up
  * Press and hold the power button for about 5 seconds (until it beeps) to turn the robot on


  ## IP address
  The robot is connected wirelessly to the lab network (if it is not please ask a member of staff for details). To establish a connection with your LIMO, we need to find out its IP address. Open the terminal and type `ip a` using the robot's touchscreen keyboard (see next paragraph on how to switch it on). Note the `inet` address associated with the `wlan0` device. Note this _limo_IP_ address down. You will need to repeat that procedure at the start of each session.

  To enable the robot's touchscreen keyboard, first check if there is a small four-square icon on the desktop's top bar and if yes, select `Show Onboard`. If not, this can be enabled from `Settings`(a "power-cog" icon on the very right side of the top bar)`/System Seetings.../Universal Access/Typing/On Screen Keyboard`. 

## VNC connection (optional, not needed)
* Install a VNC viewer, e.g. from here: https://www.realvnc.com/en/connect/download/viewer/ and install it
* Connect to your robot, e.g. to IP `10.82.0.135` to have a more comfortable way to see the screen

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

## Robot bring up

When connected via ssh to the robot, do the following steps:

1. (only required once: install docker compose: `curl https://raw.githubusercontent.com/LCAS/limo_ros2/humble/.devcontainer/on_limo/install-docker-compose.sh | bash -`
1. download the docker-compose file from https://raw.githubusercontent.com/LCAS/limo_ros2/humble/.devcontainer/on_limo/docker-compose.yaml to the home directory on the robot using this command: `curl -o ~/docker-compose.yaml https://raw.githubusercontent.com/LCAS/limo_ros2/humble/.devcontainer/on_limo/docker-compose.yaml`
1. login to the docker registry: `docker login -u lcas -p lincoln lcas.lincoln.ac.uk`
1. run `docker compose up` (note this will take a very long time when done for the first time, as the new image is pulled from the server)

# Connect your computer to the robot using Zenoh


In your own computer's devcontainer, you connect the local ROS2 system to the robots as follows:

1. Make sure you are **not** running the simulation when connecting to the real robot! Stop it if you have to (`[Ctrl-C]`)
1. start the bridge: `zenoh-bridge-ros2dds -e tcp/10.82.0.XXX:8888` (you need to add your robot's IP here) and keep it running
1. run `ros2 topic list -v` in a different terminal and you should see all the robot topics. Check which topic names are different to the simulation and which are the same.

# Basic operations

1. Now, let us use the graphical visualiser [RVIZ](https://github.com/ros2/rviz) to look at the robot and its sensor topics. Start by typing `rviz2`. Explore different sensor stream

3. Teleoperation. Leave the RVIZ running. In a new terminal start the keyboard teleoperation node `ros2 run teleop_twist_keyboard teleop_twist_keyboard` and drive the robot around using the keyboard. Have fun, but pay attention to other robots and your human fellows, though!

---

# Setup notes

## update installation

* make some space: `docker system prune -a` and `sudo apt-get purge "libre-office*"`
* install `docker compose`: execute `.devcontainer/on_limo/install-docker-compose.sh` from limo_ros2 repo: https://raw.githubusercontent.com/LCAS/limo_ros2/humble/.devcontainer/on_limo/install-docker-compose.sh and run it as `bash install-docker-compose.sh`



