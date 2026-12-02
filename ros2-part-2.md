---
layout: default
title: "ROS 2 for Programmers Part 2"
permalink: /ros2/part-2/
---

# ROS 2 for Programmers Part 2

*Coordinate frames, robot models, navigation, control, and the tools used to understand a working robot*

In [Part 1]({{ '/ros2/part-1/' | relative_url }}), we treated ROS 2 as a system of communicating software components. Nodes exchange messages through topics, answer service requests, and execute action goals. Configuration, middleware, and scheduling determine how those components operate.

But a robot can have perfectly connected software and still drive in the wrong direction. Its components also need a consistent interpretation of the physical world.

We will keep using a mobile robot delivering supplies around a building. The same ideas apply, with different algorithms and hardware, to robot arms, drones, and legged robots.

## Measurements need a frame and a time

“An obstacle is two metres ahead” leaves two questions unanswered: ahead of what, and when?

A **coordinate frame** defines an origin and axes. A laser scanner measures relative to its own frame. A mobile base has another frame. A building map has another. The scanner’s position and orientation relative to the robot must be known before its measurements can be interpreted in the map.

Some common vocabulary makes these discussions easier:

| Term | Meaning |
| --- | --- |
| Position | A location expressed in a coordinate frame |
| Orientation | How something is rotated relative to a frame |
| Pose | Position and orientation together |
| Transform | A translation and rotation relating two frames |
| Twist | Linear and angular velocity, expressed with a frame convention |

ROS commonly represents orientation with a **unit quaternion**, a four-component representation of rotation. You do not need quaternion algebra to follow an architecture discussion, but you should recognize that its four values are not four independent rotation angles.

ROS conventions generally use SI units, including metres, seconds, and radians. A typical body frame has x forward, y left, and z up; camera optical frames commonly use z forward, x right, and y down. These conventions are documented in [REP 103](https://github.com/ros-infrastructure/rep/blob/master/rep-0103.rst), a ROS Enhancement Proposal. An unexplained difference in units or axes can break an otherwise compatible interface.

**Timestamps** identify when measurements apply. Many ROS message types include a header with a timestamp and frame identifier. Drivers must give those fields the intended meaning; a delayed message’s arrival time is not automatically its measurement time.

## tf2 connects coordinate frames over time

**tf2** is the ROS library and associated tools for maintaining and querying relationships between frames. Transform broadcasters publish relationships; listeners keep buffers that allow other software to request transforms at relevant times.

A sensor rigidly mounted to the base has a static relationship to it. A rotating joint or a robot moving through a building produces relationships that change over time. tf2 combines relationships so that software can express a measurement in another frame. See the [tf2 introduction](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Tf2/Introduction-To-Tf2.html).

A common mobile-robot frame tree is:

[![A top-down robot sketch shows map and robot reference axes, a mounted laser scanner, and an observed obstacle. The adjacent frame tree relates map to odom through localization, odom to base_link through odometry, and base_link to laser_frame through a fixed mounting transform.]({{ '/assets/04-coordinate-frames.png' | relative_url }})]({{ '/assets/04-coordinate-frames.png' | relative_url }})

*Figure 4. The physical sketch and the transform tree describe the same system in different ways. The tree’s arrows represent parent-to-child frame relationships; transform values come from models, calibration, and estimation.*

The parent-child links describe relationships between frames. They do not describe topic subscriptions or a sequence of computations.

- **base_link** is attached to the robot’s base.
- **odom** provides a locally continuous reference. The robot’s estimated pose in it can drift over time.
- **map** provides a longer-term reference. Localization corrections can make the robot’s estimated pose in this frame jump.

The separation lets local control use smooth motion estimates while global localization corrects accumulated drift. A localization component commonly publishes the `map` to `odom` correction. [REP 105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst) defines these mobile-platform conventions.

tf2 does not discover where the robot is by itself. It distributes and combines transforms produced by drivers, robot models, and estimation algorithms.

This also explains a frequent debugging clue: “the transform is missing” can mean a disconnected frame tree, but it can also mean that no transform is available for the measurement’s timestamp.

## Robot models describe structure

**URDF**, the Unified Robot Description Format, describes a robot using XML. Its main structural elements are **links**, representing bodies, and **joints**, describing their connections and allowed relative motion. Models can include visual geometry, collision geometry, mass, and inertia. **Xacro** adds macros and reuse to make these descriptions easier to maintain. See the [URDF tutorials](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/URDF/URDF-Main.html).

A model describes structure; measured joint states describe the current configuration. The **robot_state_publisher** package combines the model with joint-state measurements to publish transforms for the robot’s links. It does not estimate the mobile base’s location in the building. See the [package documentation](https://github.com/ros/robot_state_publisher).

For an arm, the **end effector** is the tool or gripper at its working end. **Forward kinematics** computes an end-effector pose from joint positions. **Inverse kinematics**, or **IK**, seeks joint positions that achieve a desired pose; a solution may be non-unique or impossible. **Degrees of freedom**, or **DoF**, describe independent ways a mechanism can move. A six-DoF arm is a common example.

**Kinematics** concerns motion and geometry. **Dynamics** also considers forces, torques, mass, and inertia. You will encounter both when discussing motion planning, control, and simulation. MoveIt’s [kinematics documentation](https://moveit.picknik.ai/main/doc/concepts/kinematics.html) provides an entry into these ideas in the ROS ecosystem.

## Perception gives sensor data meaning

**Perception** turns sensor readings into information the robot can use: nearby obstacles, object poses, traversable ground, or tracked people. It can involve geometric processing, machine learning, or a combination of methods. A camera image is an observation; identifying a doorway in it is an interpretation. See the [ROS perception overview](https://docs.ros.org/en/rolling/Capabilities/About-Perception.html).

Two common data forms are a laser scan, which contains range measurements, and a **point cloud**, a collection of points representing sampled locations in 3D. Lidar uses laser light to measure distance; depth cameras can also produce data from which point clouds are constructed. Different sensors and processing methods expose different strengths and limitations.

**Calibration** establishes quantities needed to interpret those observations accurately, such as a camera’s imaging parameters or a sensor’s position and orientation relative to the robot. Publishing a transform makes that relationship available to software; measuring the correct relationship is a separate job.

## State estimation turns observations into a working belief

A robot has incomplete, noisy information about itself and its surroundings. A wheel encoder measures rotation, but a slipping wheel can rotate without moving the base as expected. An **IMU**, or inertial measurement unit, measures quantities such as angular velocity and acceleration, but its readings also contain error.

**State estimation** combines a model of motion with observations to estimate quantities such as pose and velocity. **Sensor fusion** combines information from multiple sources, potentially balancing their different strengths and uncertainties.

You may hear about an **extended Kalman filter**, or **EKF**, which predicts state and corrects that prediction using measurements. **Covariance** describes uncertainty and correlations in the estimated variables. In ROS discussions, these terms often arise around the [robot_localization package](https://github.com/cra-ros-pkg/robot_localization/blob/rolling-devel/doc/state_estimation_nodes.rst).

Several related tasks deserve separate names:

- **Odometry** estimates motion over time, using sources such as wheel encoders, cameras, or inertial measurements. Small errors can accumulate into drift.
- **Localization** estimates where the robot is relative to a reference, often an existing map.
- **SLAM**, simultaneous localization and mapping, estimates the robot’s trajectory and a map together.

Mapping an environment once and later localizing within that map is a different workflow from continuously running SLAM. A robot also needs to handle changes such as people and moved furniture; an existing map is not a complete statement of the current world. The [Nav2 mapping and localization guide](https://docs.nav2.org/rolling/configuration_and_development/first_time_robot_setup_guide/sensors/mapping_localization/) connects these estimation tasks to a navigation system. Common package names include **SLAM Toolbox** for 2D SLAM and **AMCL**, Adaptive Monte Carlo Localization, for localization in an existing map.

ROS 2 supplies the interfaces and execution environment around these algorithms. The estimation itself comes from particular packages and their configuration.

## Planning and control perform different jobs

Once the robot has an estimate of its situation, it needs to decide how to move.

A **planner** searches for a way to reach a goal while respecting constraints. A **controller** uses feedback to choose commands that follow the desired motion as the real robot evolves. A **path** describes a geometric route; a **trajectory** adds timing, such as the desired state at each moment.

For our delivery robot, the planner might choose a path around a wall. A navigation controller then repeatedly computes velocity commands using that path, the estimated robot pose, and nearby obstacles. Lower-level controllers turn those commands into wheel motion.

For an arm, planning might produce a trajectory through joint configurations that avoids both the surroundings and self-collision. The controller then tries to track that trajectory. MoveIt’s [motion-planning documentation](https://moveit.picknik.ai/main/doc/concepts/motion_planning.html) explains how paths and timed trajectories appear in manipulation.

The **Nav2** project provides a navigation framework for ROS 2. Its components include planning, control, environmental representations, and behavior orchestration. A **costmap** represents occupied or undesirable regions, often combining a static map with current sensor observations. An **inflation layer** assigns costs around obstacles so a planner or controller can account for clearance. See Nav2’s [environmental representation guide](https://docs.nav2.org/rolling/getting_started/navigation_concepts/environmental_representation/).

You will also hear about **behavior trees**, which organize decisions and task execution. A navigation behavior might attempt a plan, follow it, and trigger a recovery behavior if progress fails. This coordinates the underlying planning and control algorithms. See Nav2’s [behavior tree introduction](https://docs.nav2.org/rolling/getting_started/navigation_concepts/behavior_trees/).

For manipulation, **MoveIt 2** provides capabilities such as motion planning, kinematics integration, and collision checking. A planned motion is evaluated against the model and scene the software knows about. An unmodeled obstacle remains a problem even if the computed plan is collision-free in that scene.

## Hardware interfaces connect commands to movement

The word “controller” can refer to different levels. A navigation controller may output a desired base velocity. A wheel controller may regulate wheel speed. Motor electronics may run another feedback loop internally.

**ros2_control** provides a framework for connecting controller plugins to hardware interfaces. Its controller manager coordinates a loop that reads hardware state, updates controllers, and writes commands. Hardware components expose state and command interfaces so controllers can work through an abstraction. See the [ros2_control architecture](https://control.ros.org/rolling/doc/getting_started/getting_started.html#architecture).

A common velocity-command topic is `/cmd_vel`. Its exact message type and frame expectations depend on the stack and version, so those details belong in the interface contract. A command appearing on that topic does not prove that the driver accepted it or that the wheels moved.

Smaller embedded devices can participate through **micro-ROS**, which adapts ROS concepts to microcontrollers and commonly connects through an agent running on a larger computer. It is a related project rather than simply the full desktop runtime installed on a tiny chip. See the [micro-ROS project](https://github.com/micro-ROS/micro_ros_setup).

[![A destination feeds a planner, a path feeds navigation control, and commands reach the robot through base control and hardware interfaces. Sensors feed perception and state estimation, whose outputs return to planning and control to close the feedback loop.]({{ '/assets/05-navigation-feedback-loop.png' | relative_url }})]({{ '/assets/05-navigation-feedback-loop.png' | relative_url }})

*Figure 5. A conceptual navigation feedback loop. Boxes represent responsibilities that may run concurrently or contain several components. A deployed system also has feedback loops within its controllers and hardware.*

## Timing determines whether a result is useful

A correct command can arrive too late to be useful. **Latency** is delay; **jitter** is variation in timing. A system running at 100 Hz has a nominal ten-millisecond period, but that rate alone says little about its worst delays.

**Real-time computing** means meeting timing requirements predictably. A hard real-time requirement treats a missed deadline as unacceptable; a soft real-time system can tolerate some misses with reduced performance.

ROS 2 was designed with real-time use cases in mind, but achieving them depends on the complete execution path: operating system scheduling, middleware, memory behavior, callback execution, drivers, and hardware. An average latency measurement is not a worst-case guarantee. The [ROS 2 real-time introduction](https://docs.ros.org/en/jazzy/Tutorials/Demos/Real-Time-Programming.html) explains why operations such as unpredictable allocation or blocking matter.

For testing, ROS also distinguishes the clock used by an application from wall-clock progression. Nodes configured with `use_sim_time` can use time published on `/clock`, allowing simulation or replay to pause or run at another speed. That does not automatically synchronize the hardware clocks of multiple computers. Measurement timing still needs deliberate treatment. See the [ROS clock and time design](https://design.ros2.org/articles/clock_and_time.html).

## Development tools make the system observable

When a robot behaves unexpectedly, a stack trace often tells only a small part of the story. You also want to know what the software believed was happening.

**RViz 2** visualizes robot models, coordinate frames, sensor observations, maps, and planned motions. It displays data from the system; it does not calculate the robot’s physical interaction with a virtual world. **rqt** is a framework for graphical tools; **rqt_graph** helps inspect connections among nodes and topics. See the [ROS visualization overview](https://docs.ros.org/en/rolling/Developer-Tools/About-visualization.html).

**rosbag2**, commonly accessed through `ros2 bag`, records and replays ROS data. A bag lets a team inspect a difficult sensor sequence or feed recorded observations into another version of an algorithm. It is not a complete snapshot of process memory or an automatic guarantee of deterministic reproduction: configuration, transforms, clocks, recorded channels, and scheduling still matter. See the [recording and playback tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html).

The command-line tools can also inspect nodes, interface types, topic activity, parameters, and transforms. Knowing that these tools exist is more useful initially than memorizing their commands.

## Gazebo MuJoCo and Isaac Sim provide simulated worlds

A simulator models a robot and some aspects of its environment. ROS 2 connects application components; simulation provides a virtual system with which those components can interact.

| Tool | Role to recognize |
| --- | --- |
| Gazebo | Robot and environment simulation, with physics, sensors, and ROS 2 integration through projects such as ros_gz |
| MuJoCo | A physics engine for articulated systems and contact, used for control, robotics research, and machine learning |
| Isaac Sim | NVIDIA’s robotics simulation platform, with physics, rendered sensors, synthetic data tools, and a ROS 2 bridge |

The project documentation gives useful starting points for [Gazebo integration](https://gazebosim.org/docs/latest/ros2_integration/), [MuJoCo](https://mujoco.readthedocs.io/en/stable/overview.html), and [Isaac Sim’s ROS 2 integration](https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/index.html). These tools can also be used outside ROS; their integrations and model formats differ.

If simulated drivers expose suitable interfaces, much of an application can run against either simulated or physical hardware. This makes simulation valuable for development and testing, but compatibility at the interface does not establish physical accuracy. Differences in friction, contact, sensing, calibration, and delay contribute to the **sim-to-real gap**.

The right simulator depends on what you need to investigate. The detailed tradeoffs deserve their own discussion. For understanding ROS 2, the key relationship is that simulation supplies an environment while ROS connects the software interacting with it.

[![A ROS 2 application exchanges sensor data and commands with either a physical robot through hardware drivers or a simulated robot through suitable integration. The simulator supplies physics and simulated sensors.]({{ '/assets/06-ros-and-simulation.png' | relative_url }})]({{ '/assets/06-ros-and-simulation.png' | relative_url }})

*Figure 6. Suitable interfaces allow application software to be reused across physical and simulated systems. This does not imply identical dynamics, timing, or sensor behavior, and the simulator integrations differ.*

## Where ROS 2 fits in applications

The patterns above support several broad classes of robotic applications:

- **Mobile logistics and service robots:** sensor integration, localization, navigation, docking, and task execution.
- **Manipulation and manufacturing:** perception, arm motion planning, gripper commands, and integration with existing controllers.
- **Research platforms, including drones and legged robots:** connecting estimation, perception, experiments, and hardware-specific control.
- **Multiple fleets in shared buildings:** coordinating robot activity with infrastructure such as doors and lifts.

For fleet and building interoperability, [Open-RMF](https://www.open-rmf.org/) is a related project worth recognizing. It helps coordinate multiple fleets with shared infrastructure. The application layer still needs to decide what work the robots should do and how that work fits the facility’s operations.

Using ROS 2 in a product also leaves engineering work around reliability, deployment, and security. With suitable middleware, ROS 2 supports authenticated, encrypted, access-controlled communication, but those features require configuration and enforcement. They do not follow simply from choosing a domain ID. See the [ROS 2 security overview](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Security.html).

Similarly, selecting ROS 2 does not by itself establish that a robot is safe around people. Fault handling, command timeouts, protective hardware, and application-specific validation remain part of the system design.

## Following one navigation request end to end

We can now trace a plausible delivery task through the architecture:

1. A task manager sends a navigation action goal containing a destination in a specified frame.
2. Sensor drivers publish timestamped observations. Estimation components update the robot’s pose and motion estimates; tf2 makes the relevant frame relationships available.
3. Navigation components maintain environmental representations and compute a path toward the goal.
4. A navigation controller repeatedly computes commands using feedback from the moving robot.
5. A base controller and hardware interfaces turn those commands into wheel movement. Fresh measurements close the feedback loop.
6. The navigation action reports feedback and a final outcome. A blocked route may lead to replanning, a recovery behavior, or failure rather than success.

This sequence is a conceptual architecture. In an implementation, many steps run concurrently, and some computations repeat throughout the task.

If the robot turns the wrong way, the message might be valid while its axes are interpreted incorrectly. If it reacts slowly, transport may be fine while a callback or hardware interface introduces delay. If it appears in the wrong place, the problem may involve localization, transforms, or timestamps. Understanding the layers helps turn a vague symptom into a useful technical question.

## Questions that move a robotics discussion forward

You can participate productively without knowing every algorithm. Ask which assumption or interface the discussion depends on:

- Which coordinate frame and timestamp does this measurement use?
- Is the robot localizing against an existing map or building one with SLAM?
- Does this interface carry a stream, a short request, or a goal that needs feedback and cancellation?
- Which component owns planning, which owns feedback control, and which talks to the hardware?
- Are the QoS settings compatible, and does the application care more about freshness or recovering every sample?
- Where was latency measured, and is the concern average performance or a deadline?
- Which parts have been validated on physical hardware?

The value of ROS 2 extends beyond getting bytes between programs. Its interfaces, conventions, and tools let teams divide a complicated physical system into parts they can understand, inspect, and improve. The quality of the robot still depends on how those parts interpret and respond to the world.

## Further reading

- [REP 103](https://github.com/ros-infrastructure/rep/blob/master/rep-0103.rst) and [REP 105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst) explain conventions that appear throughout ROS discussions.
- [Nav2](https://docs.nav2.org/rolling/), [MoveIt 2](https://moveit.picknik.ai/), and [ros2_control](https://control.ros.org/) show how larger robotics capabilities are built around ROS interfaces. Select the documentation version matching your project.
- [ROS Discourse](https://discourse.openrobotics.org/) carries project and community discussions; [Robotics Stack Exchange](https://robotics.stackexchange.com/) is useful for focused technical questions.

[Back to all articles]({{ '/' | relative_url }})
