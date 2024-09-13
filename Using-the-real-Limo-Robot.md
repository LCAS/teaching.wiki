This is the getting started guide to help you start using the real Limo robot.

# 0. Get to know your Limo

Check the [manufacturer's webpage](https://global.agilex.ai/products/limo) and read Sections 1.1-1.6 of the [manual](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md) whilst inspecting the real robot and its components.
(Unfortunately the app suggested in [Section 1.8](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md#18-instructions-on-operation) of the manual does not exist in UK app stores.)

When you are using the Limo robot you should make sure that you have read, understand and are following the [risk assessment (intranet link)](https://lncn.ac/limora). The high level overview of this is that you should check out the Limo before you use it, and take care not to drive it recklessly. You should not leave batteries charging unattended, and if you notice that the battery has been damaged, report this to a member of staff.

# 1. Setting up your developer machine

In all teaching settings, you should ensure that you are using a Lab PC to connect to the Limo robots. This is because of network segmentation between the robots and eduroam. The robots are not connected to eduroam.



# 2. Setting up your robot

## Get your robot and check it out
* Take the box and scan the QR code on it. Fill out the online form to check out the robot for your use. Remember to use the same form to check it back in when you are done!
* Keep the robot always on the floor to avoid it accidentally driving off a table!

## Battery
* Ensure you insert the battery correctly (so that the ribbon is underneath it).
  
## Power up
* Press and hold the power button for about 5 seconds (until it beeps) to turn the robot on.

## Power down
* Press and hold the power button for about 5 seconds (until it beeps) to turn the robot off again.


# 3. Connect your devcontainer to the robot using Zenoh

In your own computer's devcontainer running in VSCode (the one you also run the simulation in!), you connect your local ROS2 system to the robots as follows:

1. Make sure you are **not** running the simulation when connecting to the real robot! Stop it if you have to (`[Ctrl-c]`)
1. start the bridge: `zenoh-bridge-ros2dds -e tcp/10.82.0.XXX:8888` (you need to add your robot's IP again here!) and keep it running
1. run `ros2 topic list -v` in a different terminal and you should see all the robot topics. Check which topic names are different to the simulation and which are the same.

To disconnect from the robot's ROS system, simply stop the `zenoh-bridge-ros2dds` process by pressing `[Ctrl-c]` in the terminal where it is running.

# 4. Moving the robot around and getting some data back

1. Now, let us use the graphical visualiser [RVIZ](https://github.com/ros2/rviz) to look at the robot and its sensor topics. Start by typing `rviz2`. Explore different sensor stream

3. Teleoperation. Leave the RVIZ running. In a new terminal start the keyboard teleoperation node `ros2 run teleop_twist_keyboard teleop_twist_keyboard` and drive the robot around using the keyboard. Have fun, but pay attention to other robots and your human fellows, though!

# 5. Next steps

If you are using the Limo robot as a part of teaching, you should now return to your module's specific instructions. 

But, if you are using this for a research application, you might want to check out the [advanced notes](Using-the-real-Limo-Robot-(For-Advanced-Research)) to fill you in on the details that have been omitted from here.