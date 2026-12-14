This is the getting started guide to help you start using the real Limo robot.

# Get to know your Limo

Read Sections 1.1-1.6 of the [manual](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md) whilst inspecting the real robot and its components.

When you are using the Limo robot you should make sure that you have read, understand and are following the [risk assessment (intranet link)](https://lncn.ac/limora). The high level overview of this is that you should check out the Limo before you use it, and take care not to drive it recklessly. You should not leave batteries charging unattended, and if you notice that the battery has been damaged, report this to a member of staff.

You should also take a point of noticing the LEDs at the front. They indicate what state the wheels are in. You should have them in the *orange* mode. This is for differential drive mode. 

You may also want to stop the wheels, you do this by pressing the power button briefly. This will set the LEDs to *red*. 


# Setting up your robot

## Get your robot and check it out

<img src="https://github.com/user-attachments/assets/463a8de9-f576-4484-ae5c-369b900c0304" alt="QR Code on the box to scan" width="600">

* Take the box and scan the QR code on it, or visit [lncn.ac/LimoUse](https://lncn.ac/limouse). 
* Fill out the online form to check out the robot for your use. 
* When you have finished using the robot, you will need to use the same form again to let us know you've finished using it!

## Antennas
* Lift up the tracks from the carrying case and find the two antennas.
* Screw these into the top of the LIMO robot. Do not overtighten these.

<img src="https://github.com/user-attachments/assets/a7bf38dd-8890-42b1-9c58-368734de9b60" alt="Finding antennas" width="600">

<img src="https://github.com/user-attachments/assets/8b874e1a-40f8-41bf-b1e5-be453e036be2" alt="Attaching antennas" width="600">

## Battery
<img src="https://github.com/user-attachments/assets/75a1f1a2-7b33-4642-a007-e9c3ea8285d5" alt="Installing battery" width="600">

* Make sure the leads coming from the battery are facing towards yourself, and on the left.
* Make sure the ribbon is laying underneath the battery (you should use this to lightly slide out the battery rather than the lead)

<img src="https://github.com/user-attachments/assets/ee4d79ee-d8bc-424f-a083-5bad408c1bfc" alt="Connecting battery" width="600">

* You should then connect the two yellow connectors together.

<img src="https://github.com/user-attachments/assets/294673bb-a4f5-4d24-ac63-59943161a534" alt="Battery flap closed" width="600">

* Then close the flap.

**⚠️ When you have finished with the Limo, the battery should be placed back into the top of the case like you found it.**
  
## Power up

* Press and hold the power button for about 5 seconds (until it beeps) to turn the robot on. The light flashes before it beeps, wait until it beeps!

<img src="https://github.com/user-attachments/assets/79beb2f0-9afe-47f1-9e8d-69b2415cb392" alt="Power Button" width="600">

## Power down
* Press the shutdown button on the back of the display
* Wait until the screen is completely off, then...
* Press and hold the power button for about 5 seconds (until it beeps) to turn the robot off again.
* Disconnect the battery and remove it from the robot
* Put everything away

## Connecting the robot's ROS to your own DevContainer

The robot uses Docker under the hood to run a ROS2 environment. Don't worry — you don't need to know everything about it. You just need to know that all software on the robot runs on ROS2, just like your DevContainer. 

This container is called the 'Zenoh Container' as it makes use of a [Zenoh ROS2 Bridge](https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds) which we use to connect your computer to the robot. It *bridges* 2 ROS2 systems using the Zenoh protocol.

> [!IMPORTANT]  
> You can only connect to the robot from the Desktop Computers in the UoL Computer Labs. You cannot access it through `eduroam` or the University's VPN.

On the display on the back of the Limo, you should now see a screen which tells you the state of the robot.

![image](https://github.com/user-attachments/assets/380c8746-06e9-496a-9948-251f3be387b3)

The hostname is displayed in big text, and it is the serial number of the Limo. We use this to track and maintain the robots we have.

The IP is the numbers that start with `10.82.0.`, you will need to use this to connect to the Limo from your developer machine.

Then you will see some text which shows the state of the container.

- If the container is `running` you can continue with the next steps.
- If the container is `shutdown` you will need to start the container. You should see on the desktop a blue icon that says 'Zenoh Docker On' press this, and wait a few seconds. It will then update to say it is running. Once it is running — you can continue.
- If the container is in a `error` state, ask for some help from the staff in the room. But, you may be able to resolve it by turning 'Zenoh Docker' off and then back on again.


# Connect your DevContainer to the robot using Zenoh

In your developer machine, go to the devcontainer running in VSCode (the one you also run the simulation in), see [[Using the Docker Image]].

1. Make sure you are **not** running the simulation when connecting to the real robot! Stop it if you have to (`[Ctrl-c]`)
1. Open a terminal in VSCode, and start the start the bridge with the IP of your robot: 
    ```bash
    zenoh-bridge-ros2dds -e tcp/10.247.XXX.XXX:7447
    ```
     (you need to add your robot's IP again here, see above!) and keep it running. If you get an error, check the IP is correct and is for YOUR robot!
1. run `ros2 topic list -v` in a different terminal (inside of VSCode) and you should see the relevant topics from the robot. Check which topic names are different to the simulation and which are the same.

To disconnect from the robot's ROS system, simply stop the `zenoh-bridge-ros2dds` process by pressing `[Ctrl-c]` in the terminal where it is running. 

*Note:* As you have noticed,  will need to open multiple terminals in VS Code. You can do this by pressing either the `+` button for a new terminal window, or you can press the two boxes button to split the current window.

![vscode_newsplitterm](https://github.com/user-attachments/assets/dc2965f5-e317-42f0-85bd-a006f004e829)

# Moving the robot around and getting some data back

## Moving the robot

**⚠️ It is now extra important to make sure that the robot is on the floor**

You should have VS Code running with a Zenoh connection to your robot (see above). Open a new terminal using the instructions provided previously.

And then run the command
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Now with the keys <kbd>i</kbd> <kbd>j</kbd> <kbd>l</kbd> <kbd>,</kbd> you can move around your robot.
You can also use the <kbd>k</kbd> key to stop all movement.

![image](https://github.com/user-attachments/assets/1ed3c132-f424-4f3e-a2bc-1705f0fa3be3)


## RViz

We can use the graphical visualiser [RVIZ](https://github.com/ros2/rviz) to look at the robot and its sensor topics. You should know this already from your work with the simulator. But now, as we are connected to the robot via the Zenoh bridge, you will see the live data from the robot.


Open rviz with the command:
```
rviz2 -d /opt/ros/lcas/install/share/limo_description/share/rviz/model_sensors_real.rviz
or
rviz2 -d /opt/ros/lcas/install/limo_description/share/limo_description/rviz/model_sensors_real.rviz
```

Now it is open you can click the the add button in the bottom left to see which topics you can add to the window.

![image](https://github.com/user-attachments/assets/c73ccfb4-433c-462d-9e7f-3b828055c015)

You should play around with it and see what you can do!

# Robot driving licence

*Placeholder:* The procedure for borrowing a robot will be published here.
