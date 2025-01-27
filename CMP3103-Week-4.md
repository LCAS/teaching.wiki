

Besides the following tasks, make sure you have caught up with all the previous tasks. 

**IMPORTANT:** You are expected to bring your source code from the previous workshop(s) to every workshop again. Also you are expected to take your own notes, e.g. about the commands you use, how things worked, etc, and have them available for every session. The workshops are successively building on top of each other. You need the knowledge from the previous workshops to engage in this one. It is strongly advised to store all your coding after every session.

# Task 1: Kinematics

In the lecture the robot _kinematics_ (internal kinematics, external kinematics, direct kinematics, and inverse kinematics) for a robot with a differential drive (like the our Limo robot is operating in) have been introduced.

You already know that your robot accepts a geometry_msgs/Twist message on the topic /cmd_vel to receive motion commands. This Twist message defines the linear velocity and the angular velocity of the entire robot, which the robot's driver converts into angular velocities $\omega_L(t)$ and $\omega_R(t)$ using the "inverse kinematics".

<figure>
<p align="center" width="100%">
  <img src="https://github.com/LCAS/teaching/assets/7587302/5476cc3a-7737-4b76-9e2f-01d3fe5279f9" alt="" width="600">
</p>
</figure>

<p style="text-align: center;">
A differential drive controller[1]. The global and local coordinate systems are denoted as $X_g, Y_g$ and $X_m, Y_m$, respectively. The coordinates in the global frame represented as $x$ and $y$, are expressed in the local frame as $x_m$ and $y_m$. All distance measurements are in meters. 
</p>


Now you will explore how we can write a simple controller using the kinematic model introduced in the lecture that instead takes as input those 2 angular wheel velocities $\omega_L(t)$ and $\omega_R(t)$ as given, and eventually moves the robot (using `/cmd_vel`) according to those input control variables.

- Internal robot kinematics 

$$\begin{bmatrix}
\dot{x_m}(t)\\ 
\dot{y_m}(t)\\ 
\dot{\Phi(t)}
\end{bmatrix}=\begin{bmatrix}
v_{X_m}(t)\\ 
v_{Y_m}(t)\\ 
\omega(t)
\end{bmatrix}= \begin{bmatrix}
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


You already know that your Limo accepts a `geometry_msgs/Twist` message on the topic `/cmd_vel` to receive motion commands. This `Twist` message defines the linear velocity and the angular velocity, which the robot driver converts into angular velocities ω using the "inverse kinematics".


### Getting ready

1. download https://github.com/LCAS/teaching/blob/2425-devel/src/cmp3103m_ros2_code_fragments/cmp3103m_ros2_code_fragments/robot_control_strategy_todo.py into your own workspace in the devcontainer.

2. Start the simulation with `ros2 launch uol_tidybot tidybot.launch.py` (you may want to delete the outer wall in the simulation to have more space to drive your robot freely).

3. Consider you are given the following vehicle parameters: sampling period $T_s = 0.033 s$ and wheel radius $r = 0.04m$. For each specified case, determine the shape of the path traced by the robot using both analytical calculations and simulation. Subscribing to the `/odom` topic is a common way to access a robot's **current state**.

### Task 1.a: Analyse the trajectories 

Here are 4 different control targets. 3 are setting the target linear and angular velocity of a differential drive robot. This is pretty much precisely what you give directly to the robot as a `Twist` message. The last one, however, assumes you want to command your robot using wheel angular velocities yourself, so, you want to define the angular velocities $\omega$ for each wheel. Then, you need to use the forward kinematics to find the values for a suitable `Twist` message from given $\omega$ values. 

1. $v(t) = 0.5\  m/s$, $\omega(t) = 0~rad/s$
2. $v(t) = 1\ m/s$, $\omega(t) = 2\ rad/s$
3. $v(t) = 0\ m/s$, $\omega(t) = 2\ rad/s$
4. wheels angular velocities are $\omega(t)_L= 20\ rad/s$ and $\omega(t)_R= 18\ rad/s$

Using pen and paper (or other suitable means, but not programming the robot), analytically infer the resulting trajectories of the robot for each of the 4 control targets. Describe the motion the robot takes in each case. Discuss this in terms of the speed and the geometrical shape the robot's motion prescribes.

### Task 1.b: Control a differential drive robot

Now make the robot move following the above 4 control targets using the skeleton code for this task can be found in the file you downloaded above named `robot_control_strategy_todo.py`. Go through and understand the structure of the code. Then complete the  mini-tasks marked with `#TODO` and run the code for each of the 4 control targets.


---

## Task 2: continuation of last week's colour chaser (working towards assignment)

Following on from last week's colour segmentation and chaser and the [example given in the lecture](https://github.com/LCAS/teaching/blob/2425-devel/src/cmp3103m_ros2_code_fragments/cmp3103m_ros2_code_fragments/colour_chaser.py), now implement a simple _proportional_ controller:
1. As usual launch the tidybot simulation.
1. Write a little bit of Python code to drive towards *one* of the coloured boxes. You may, in addition to your own solution from last week, take the [colour chaser](https://github.com/LCAS/teaching/blob/2425-devel/src/cmp3103m_ros2_code_fragments/cmp3103m_ros2_code_fragments/colour_chaser.py) robot implementation, which simply rotates the robot to line up with a coloured object, as a start.
1. All you need to do is to control the robot's linear and angular velocity according to the position of the detected pole. So, your robot's task is to chase after one specific colour. 
1. Think about how you can model the situation that you drove so close that you cannot see the object any longer but you may want to continue to push it? How would you know when to stop?

---

## Task 3: Real Robot

*Attempt this only if you have completed your work in simulation. By now you should have a working dev container that runs the simulation, and you should have a basic robot behaviour that rotates the robot towards a coloured object. You should be familiar with how to manage your code and how to subscribe to images and laser scan topics, and how to publish to make the robot move. If you are not sure about any of this, ask a member of the delivery team!*

* Work in the same pairs as last week if you are already part of a pair. Use the same robot. The delivery team will help you.
* Read [[Using the real Limo Robot]] to get started. Remember to check the robot out for use by you and your team mate.
* Specifically, follow the instructions to [connect your own dev container to the robot](https://github.com/LCAS/teaching/wiki/Using-the-real-Limo-Robot#connect-your-devcontainer-to-the-robot-using-zenoh) and check that you can see all the topics from the actual robot
* Take your implementations from the past weeks (turning towards coloured objects, using a laser scanner to avoid obstacles) and make them work on the real robot. You may have to change a few topic names and adjust parameters. Try to make your code so easily configurable that it can easily work either in simulation or reality. 

## Reference
1.  Gregor Klancar, Andrej Zdesar, Saso Blazic, and Igor Skrjanc. Wheeled mobile robotics: from fundamentals towards autonomous systems.
    Butterworth-Heinemann, 2017.

