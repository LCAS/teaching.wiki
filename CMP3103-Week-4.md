

Besides the following tasks, make sure you have caught up with all the previous tasks. 

**IMPORTANT:** You are expected to bring your source code from the previous workshop(s) to every workshop again. Also you are expected to take your own notes, e.g. about the commands you use, how things worked, etc, and have them available for every session. The workshops are successively building on top of each other. You need the knowledge from the previous workshops to engage in this one. It is strongly advised to store all your coding after every session.

# Task for this week:

In the lecture the robot _kinematics_ (internal kinematics, external kinematics, direct kinematics, and inverse kinematics) for a robot with a differential drive (like the our Limo robot is operating in) have been introduced.
You already know that your robot accepts a geometry_msgs/Twist message on the topic /cmd_vel to receive motion commands. This Twist message defines the linear velocity and the angular velocity of the entire robot, which the robot's driver converts into angular velocities $\omega_L(t)$ and $\omega_R(t)$ using the "inverse kinematics".

Now you will explore how we can write a simple controller using the kinematic model introduced in the lecture that instead takes as input those 2 angular wheel velocities $\omega_L(t)$ and $\omega_R(t)$ as given, and eventually moves the robot (using `/cmd_vel`) according to those input control variables.

- Internal robot kinematics 

$$\begin{bmatrix}
v_{X_m}(t)\\ 
v_{Y_m}(t)\\ 
\omega(t)
\end{bmatrix} = \begin{bmatrix}
v_{X_m}(t)\\ 
v_{Y_m}(t)\\ 
\omega(t)
\end{bmatrix} = \begin{bmatrix}
r/2 & r/2\\ 
0 & 0 \\
-r/L & r/L
\end{bmatrix}\begin{bmatrix}
\omega_L(t)\\ 
\omega_R(t)
\end{bmatrix}$$

where $\omega_L(t)$ and $\omega_R(t)$ are the control variables 

- External robot kinematics

$$\begin{bmatrix}
\dot{x}(t)\\ 
\dot{y}(t)\\ 
\dot{\Phi(t)}
\end{bmatrix} = \begin{bmatrix}
cos(\Phi(t)) & 0\\ 
sin(\Phi(t)) & 0 \\
0 & 1
\end{bmatrix}\begin{bmatrix}
\mathbf{v}(t)\\ 
\mathbf{\omega}(t)
\end{bmatrix}$$

where $\omega(t)$ and $\mathbf{v}(t)$ are the control variables 

-  Discrete-time dynamics using Euler integration 

$$\begin{aligned}
      x(k+1) = x(k) + v(k)T_scos(\Phi(k)) \\
y(k+1) = y(k) + v(k)T_ssin(\Phi(k)) \\
\Phi(k+1) = \Phi(k) + \omega(k)T_s
     \end{aligned},$$

where discrete time instance $t=kT_s$, k=0,1,2,.., for $T_s$ sampling time 


You already know that your uol_tidybot accepts a `geometry_msgs/Twist` message on the topic `/cmd_vel` to receive motion commands. This `Twist` message defines the linear velocity and the angular velocity, which the turtlebot driver converts into angular velocities ω using the "inverse kinematics".

However, assume you want to command your robot using wheel angular velocity yourself, so, you want to define the angular velocities ω for each wheel. Then, you need to use the forward kinematics to find the values for a suitable `Twist` message from given _ω_ values. 

## Task 1: Control a differential drive robot

1. Clone the skeleton package into your workspace

    cd path_to_your_workspace/src

    git clone <TODO> (https://github.com/GPrathap/teaching/tree/2324-devel/control_strategy)

2. Start the simulation with `ros2 launch uol_tidybot tidybot.launch.py`

3. Consider you are given the following vehicle parameters: sampling period $T_s$ = 0.033s and wheel radius r = 0.04 m. For each specified case, determine the shape of the path traced by the robot using both analytical calculations and simulation. Subscribing to the `/odom` topic is a common way to access a robot's **current state**.

- v(t) = 0.5 m/s, $\omega(t)$ = 0 rad/s
- v(t) = 1 m/s, $\omega(t)$ = 2 rad/s
- v(t) = 0 m/s, $\omega(t)$ = 2 rad/s
- wheels angular velocities are $\omega(t)_L= 20 rad/s$ and $\omega(t)_R= 18 rad/s$

The skeleton code for this task can be found in the file named robot_control_strategy_todo.py. Try to go through and understand the structure of the code. Ensure to address all the mini-tasks marked with #TODO and complete them.


---

## Task 2:  working towards assignment

Following on from last week's colour segmentation and chaser and the [example given in the lecture](https://github.com/LCAS/teaching/blob/2324-devel/cmp3103m_ros2_code_fragments/cmp3103m_ros2_code_fragments/colour_chaser.py), now implement a simple _proportional_ controller:
1. As usual launch the tidybot simulation.
1. Write a little bit of Python code to drive towards *one* of the coloured boxes. You may, in addition to your own solution from last week, take the [colour chaser](https://github.com/LCAS/teaching/blob/2324-devel/cmp3103m_ros2_code_fragments/cmp3103m_ros2_code_fragments/colour_chaser.py) robot implementation, which simply rotates the robot to line up with a coloured object, as a start.
1. All you need to do is to control the robot's linear and angular velocity according to the position of the detected pole. So, your robot's task is to chase after one specific colour. 
1. Think about how you can model the situation that you drove so close that you cannot see the object any longer but you may want to continue to push it? How would you know when to stop?

---

## Task 3: Real Robot

*Attempt this only if you have completed your work in simulation. By now you should have a working dev container that runs the simulation, and you should have a basic robot behaviour that rotates the robot towards a coloured object. You should be familiar with how to manage your code and how to subscribe to images and laser scan topics, and how to publish to make the robot move. If you are not sure about any of this, ask a member of the delivery team!*

* Work in the same pairs as last week if you are already part of a pair. Use the same robot. The delivery team will help you.
* Read [[Using the real Limo Robot]] to get started. Remember to check the robot out for use by you and your team mate.
* Specifically, follow the instructions to [connect your own dev container to the robot](https://github.com/LCAS/teaching/wiki/Using-the-real-Limo-Robot#connect-your-devcontainer-to-the-robot-using-zenoh) and check that you can see all the topics from the actual robot
* Take your implementations from the past weeks (turning towards coloured objects, using a laser scanner to avoid obstacles) and make them work on the real robot. You may have to change a few topic names and adjust parameters. Try to make your code so easily configurable that it can easily work either in simulation or reality. 

