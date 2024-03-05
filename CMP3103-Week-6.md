

Besides the following tasks, make sure you have caught up with all the previous tasks. 

**IMPORTANT:** You are expected to bring your source code from the previous workshop(s) to every workshop again. Also you are expected to take your own notes, e.g. about the commands you use, how things worked, etc, and have them available for every session. The workshops are successively building on top of each other. You need the knowledge from the previous workshops to engage in this one. It is strongly advised to store all your coding after every session. Best recommendation for this to use a source code repository, free to use from various providers, such as http://github.com or https://bitbucket.org/, for instance.

### Getting ready

1. Download https://github.com/LCAS/teaching/blob/2324-devel/cmp3103m_ros2_code_fragments/cmp3103m_ros2_code_fragments/robot_feedback_control_todo.py into your workspace in the devcontainer.

2. Start the simulation with `ros2 launch uol_tidybot tidybot.launch.py` (you may want to delete the outer wall in the simulation to have more space to drive your robot freely).

3. Consider you are given the following vehicle parameters: sampling period $T_s = 0.033 s$ and wheel radius $r = 0.04m$. For each specified case, observe the shape of the path traced by the robot in the simulated environment. Subscribing to the `/odom` topic is a common way to access a robot's **current state**.

### Task 1.a: Control to reference pose

![Screenshot from 2024-02-25 12-19-21](https://github.com/LCAS/teaching/assets/7587302/70072fa2-e7a6-49ae-831d-eb7f20e751f7)


To reach the desired pose without explicitly defining the ultimate orientation, we can calculate the reference orientation direction using the formula $\Phi_r(t) = \arctan\frac{y_{\text{ref}}(t)-y(t)}{x_{\text{ref}}(t)-x(t)}$. Subsequently, the control commands needed to achieve the target pose can be computed in the following manner:

$$\omega(t) = K_1(\Phi_r(t)-\Phi(t))$$

$$\mathbf{v(t)} = K_2\sqrt{((x_{ref}(t)-x(t))^2 + (y_{ref}(t)-y(t))^2)}$$

where the current and reference poses of the robot are denoted by $x(t), y(t), \Phi(t)$ and $x_{ref}(t), y_{ref}(t), \Phi_{r}(t)$, respectively, the constants $K_1$ and $K_2$ represent proportional control gains for linear and angular velocities, respectively.To initialize the control strategy, use [`inter_point_diff_drive`](https://github.com/LCAS/teaching/blob/2324-devel/cmp3103m_ros2_code_fragments/cmp3103m_ros2_code_fragments/robot_feedback_control_todo.py#L77) function and implement your logic inside [`inter_point_diff_drive`](https://github.com/LCAS/teaching/blob/2324-devel/cmp3103m_ros2_code_fragments/cmp3103m_ros2_code_fragments/robot_feedback_control_todo.py#L131) function. 

## Task 1.b Control to reference pose via an intermediate point

![Screenshot from 2024-02-25 12-19-32](https://github.com/LCAS/teaching/assets/7587302/03a9fd6d-9bc5-490a-b855-44287a1d2847)


The intermediate point is calculated using the formulas $x_t = x_{\text{ref}} - r \cos(\Phi_{\text{ref}})$ and $y_t = y_{\text{ref}} - r \sin(\Phi_{\text{ref}})$, where $r$ represents the distance from the reference point to the intermediate point. If the distance between the current position and the intermediate position, given by $\sqrt{(x-x_t)^2+(y-y_t)^2}$, is less than the threshold $d_{\text{tol}}$, the robot initiates control towards the reference point (Task 1). To initialize the control strategy, use [`inter_direction_diff_drive_init`](https://github.com/LCAS/teaching/blob/2324-devel/cmp3103m_ros2_code_fragments/cmp3103m_ros2_code_fragments/robot_feedback_control_todo.py#L91) function and implement your logic inside [`inter_direction_diff_drive`](https://github.com/LCAS/teaching/blob/2324-devel/cmp3103m_ros2_code_fragments/cmp3103m_ros2_code_fragments/robot_feedback_control_todo.py#L101) function. 


## Task 2: Real Robot

*Attempt this only if you have completed your work in simulation. By now you should have a working dev container that runs the simulation, and you should have a basic robot behaviour that rotates the robot towards a coloured object. You should be familiar with how to manage your code and how to subscribe to images and laser scan topics, and how to publish to make the robot move. If you are not sure about any of this, ask a member of the delivery team!*

* Work in the same pairs as last week if you are already part of a pair. Use the same robot. The delivery team will help you.
* Read [[Using the real Limo Robot]] to get started. Remember to check the robot out for use by you and your team mate.
* Specifically, follow the instructions to [connect your own dev container to the robot](https://github.com/LCAS/teaching/wiki/Using-the-real-Limo-Robot#connect-your-devcontainer-to-the-robot-using-zenoh) and check that you can see all the topics from the actual robot
* Take your implementations from the past weeks (turning towards coloured objects, using a laser scanner to avoid obstacles) and make them work on the real robot. You may have to change a few topic names and adjust parameters. Try to make your code so easily configurable that it can easily work either in simulation or reality. 

## Remarks

* This is the last of the mini tasks, so make sure you complete this and you fully understand what the code you produced does. From now on, you will be working towards your individual assignment. Make sure you read the assessment brief again and ask anything unclear as soon as possible.
