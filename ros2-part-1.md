---
layout: default
title: "ROS 2 for Programmers Part 1"
permalink: /ros2/part-1/
---

# ROS 2 for Programmers Part 1

*What ROS 2 is, why it exists, and how its software architecture works*

Imagine writing software for a robot that delivers supplies around a building. You need to read sensors, estimate where the robot is, find a route, avoid people, and command its wheels. Meanwhile, an operator wants a dashboard, and your team wants to record what happened when the robot got stuck outside a lift.

These responsibilities run concurrently, often at different rates and on different computers. A camera might produce images on an onboard computer, a motor controller might run on embedded hardware, and your debugging tools might run on a laptop.

ROS 2 gives these pieces a shared way to communicate, along with tools and reusable software for assembling them into a robotic system. For a programmer entering robotics, understanding that architecture is a useful first step toward understanding the field.

This two-part introduction assumes you know how software works but have little robotics experience. Part 1 explains ROS 2 itself. Part 2 connects it to the vocabulary of physical robots: coordinate frames, state estimation, planning, control, and simulation.

## What ROS 2 actually is

**ROS 2 is an open-source software framework and ecosystem for building robotic applications.** Its name expands to Robot Operating System, but it normally runs on top of an operating system such as Linux. It supplies communication libraries, common interfaces, development tools, and access to a large collection of robotics packages. See the official [ROS overview](https://docs.ros.org/en/rolling/About-ROS.html).

For someone with a software background, three aspects are worth separating:

- **Infrastructure:** components exchange typed data and requests across process and machine boundaries.
- **Tools:** developers can inspect a running system, visualize its data, and record and replay messages.
- **An ecosystem:** projects provide capabilities such as navigation, motion planning, and hardware integration.

That last distinction matters. A navigating robot needs suitable algorithms, drivers, a robot model, and configuration. ROS 2 makes those pieces easier to connect and reuse.

You can also use it for just part of a product. A robot might use ROS 2 for perception and planning while a dedicated controller handles motor electronics.

## How ROS became ROS 2

ROS took shape in 2007 through work at Stanford University and Willow Garage, with Willow Garage’s PR2 research robot as an early focus. A central goal was software reuse: a useful component should be able to work on more than the robot for which it was originally written. ROS co-creator Morgan Quigley describes these origins in his [overview of the project](https://www.irill.org/videos/Other-Archives/fosdem2013/maintracks/ROS__towards_open_source_in_robotics.html).

The original system, now called **ROS 1**, spread beyond its initial research setting. That success exposed assumptions in its design. The early use case centered on a single robot with substantial computing resources and good connectivity; demanding timing requirements could be handled separately.

In 2012, the Open Source Robotics Foundation was established as an independent nonprofit. It became a home for the development and stewardship of ROS and Gazebo, alongside a growing community of contributors. Open Robotics recounts that transition in its [ten-year retrospective](https://www.openrobotics.org/blog/2022/3/22/a-decade-of-open-robotics).

ROS 2 was a redesign intended to better support multiple robots, embedded systems, less reliable networks, controlled startup, and production deployments. These motivations are explained in the original [Why ROS 2 design article](https://design.ros2.org/articles/why_ros2.html).

The first ROS 2 distribution, Ardent Apalone, arrived in December 2017. ROS 1 and ROS 2 then coexisted for years. ROS 1 Noetic, the final ROS 1 distribution, reached its official end of life on May 31, 2025. That did not make installed robots stop working, but it changed the support picture. See the [ROS release history](https://github.com/ros2/ros2_documentation/blob/rolling/source/Releases.rst) and the [OSRA record of the Noetic end-of-life decision](https://discourse.openrobotics.org/t/osra-tgc-meeting-minutes-for-april-2025/44334).

ROS 2 retains familiar ideas from ROS 1, but the APIs and communication architecture changed. A ROS 1 tutorial can therefore explain a recognizable concept while giving instructions that do not apply to ROS 2.

## Nodes and the ROS graph

A **node** is a participant in a ROS system responsible for some coherent function: reading a camera, estimating motion, or managing a task.

The nodes and their communication relationships form the **ROS graph**. Here, “graph” means the running software network. It is different from a map or a motion planner’s search graph.

Our delivery robot might have nodes for a laser scanner driver, a state estimator, a navigation subsystem, and a base controller. Some subsystems contain several nodes internally. One node can publish data, subscribe to other data, and handle requests at the same time. The [nodes documentation](https://docs.ros.org/en/rolling/ROS-Framework/About-Nodes.html) describes these roles.

A node is a logical software boundary, **not necessarily an operating-system process**. Nodes may run in separate processes, share a process, or communicate across machines. ROS 2 calls packaging suitable nodes together in a process **composition**. This trades some process isolation for potentially lower communication overhead. See the [composition guide](https://docs.ros.org/en/rolling/ROS-Framework/nodes/About-Composition.html).

If you are familiar with microservices, the separation of responsibilities may feel familiar. In robotics, the choice of process and machine boundaries also needs to account for sensor bandwidth, latency, and timing requirements.

[![A laser driver sends scans to navigation and RViz. A state estimator supplies navigation with state estimates, a task manager exchanges navigation action goals and results, and navigation sends velocity commands to a base controller.]({{ '/assets/01-ros-graph.png' | relative_url }})]({{ '/assets/01-ros-graph.png' | relative_url }})

*Figure 1. A simplified delivery-robot architecture. Navigation groups several nodes. The arrows preview the topic and action interfaces explained below; they do not specify which processes or computers run the components.*

## Topics carry streams of messages

A **topic** is a named channel over which nodes publish and receive typed **messages**. Publishers send data; subscribers register interest in receiving it. A topic can have multiple publishers and multiple subscribers.

For example, a laser scanner driver might publish distance measurements on `/scan`. Both obstacle processing and a visualization tool can subscribe to the same stream. The driver does not need to know what those subscribers do.

Topics suit ongoing observations and commands: images, joint measurements, estimated velocity, or repeated movement commands. They do not inherently return a result to the publisher. A topic is also not a durable event log; retention depends on the communication settings, and recording data is a separate task. See the [topics documentation](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/About-Topics.html).

Names and types are separate. `/scan` is a topic name; `sensor_msgs/msg/LaserScan` is a message type. Interface definitions generate language-specific representations, allowing a C++ publisher and a Python subscriber to exchange compatible data. ROS 2 commonly uses `.msg`, `.srv`, and `.action` files to define message, service, and action interfaces. See the [interface documentation](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Interfaces.html).

Matching a schema is only part of compatibility. Components must also agree on what the fields mean, including units, coordinate frames, and timestamps. We will return to those physical meanings in Part 2.

## Services and actions express requests

Topics are one of three main communication patterns:

| Pattern | Interaction | Example on our robot |
| --- | --- | --- |
| Topic | Publish and subscribe to messages | Stream laser measurements |
| Service | Send a request and receive a response | Query a device setting |
| Action | Send a goal, receive feedback and a result, and request cancellation | Navigate to the loading bay |

A **service** suits an operation expected to finish quickly. For a programmer, it resembles a remote procedure call. The client can wait asynchronously for the response; “request and response” does not mean the calling thread must block. Services do not provide the standard progress and cancellation protocol that actions do. See the [services documentation](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/About-Services.html).

An **action** represents a goal that takes time. A navigation client sends a destination, receives feedback during execution, and eventually receives a result. It can also request cancellation. The server controls whether and how it accepts goals and cancellation requests; cancellation is not an instantaneous physical stop. See the [actions documentation](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/About-Actions.html).

These patterns often work together. A navigation action can remain active for a minute while sensor and velocity-command topics carry hundreds of messages. The action describes the task; the topics carry the observations and commands needed to execute it.

[![Sequence diagrams show topic samples flowing from publisher to subscriber, a service request and response, and an action goal with feedback, optional cancellation, and a final outcome. Time moves downward.]({{ '/assets/02-communication-patterns.png' | relative_url }})]({{ '/assets/02-communication-patterns.png' | relative_url }})

*Figure 2. Topics carry streams, services provide short request-and-response interactions, and actions add a goal lifecycle. The dashed cancellation request is optional and subject to the server’s response.*

## Parameters and names make components reusable

**Parameters** configure individual nodes. A scanner node might have a device address; a controller might have a maximum speed. Parameters can be supplied at startup, often through YAML configuration files. Nodes can also support runtime updates, subject to validation and read-only settings. ROS 2 parameters belong to nodes rather than a single global parameter server. See the [parameter documentation](https://docs.ros.org/en/rolling/ROS-Framework/About-Parameters.html).

A useful distinction is that “the maximum permitted speed is 0.5 metres per second” is configuration, while “drive forward now” is an operational command.

**Namespaces** organize names. Two robots might expose `/robot_1/scan` and `/robot_2/scan`. **Remapping** changes the names a component uses when it starts, helping connect reusable software without editing its source. These facilities are described in the [node arguments guide](https://docs.ros.org/en/rolling/Developer-Tools/Launch/Node-arguments.html).

Namespaces alone do not solve fleet coordination. They help organize interfaces; the robots still need an application that decides how to share space and tasks.

## Middleware handles communication underneath

Application code typically uses client libraries such as **rclcpp** for C++ or **rclpy** for Python. Below them, ROS 2 uses an abstraction called **RMW**, the ROS middleware interface, to connect to a communication implementation.

Many ROS 2 deployments use **DDS**, the Data Distribution Service standard, through implementations such as Fast DDS or Cyclone DDS. DDS provides mechanisms for discovery and data exchange. ROS 2 also supports alternatives such as **Zenoh** through an RMW implementation. Consequently, “ROS 2 uses DDS” is a useful introduction, but “ROS 2 can only use DDS” is inaccurate. See the [middleware implementations documentation](https://docs.ros.org/en/rolling/ROS-Framework/middleware/About-Middleware-Implementations.html).

**Discovery** is how participants learn about one another and their interfaces. Unlike ROS 1’s usual architecture, ROS 2 does not require a ROS master. DDS deployments commonly use distributed discovery, although discovery servers and other arrangements also exist. Zenoh configurations can involve routers. The [nodes documentation](https://docs.ros.org/en/rolling/ROS-Framework/About-Nodes.html) explains these distinctions.

With DDS-based setups, a **ROS domain ID** helps separate logical communication groups on a shared network. It is useful when several teams are testing robots nearby. It does not provide authentication or a security boundary. Network configuration still affects whether discovery and communication work.

[![C++ and Python nodes use rclcpp and rclpy, which connect through shared ROS client support and the RMW interface to a chosen DDS-based or Zenoh middleware implementation. The operating system provides execution and networking.]({{ '/assets/03-middleware-layers.png' | relative_url }})]({{ '/assets/03-middleware-layers.png' | relative_url }})

*Figure 3. The application-facing APIs are separated from the middleware implementation. The arrows show software dependencies, not the path of a message between two nodes. The middleware choices shown are alternative configurations.*

## Quality of Service controls delivery behavior

Robotics exposes a tension that ordinary application software can sometimes ignore: receiving every sample may matter less than receiving a recent sample promptly.

Suppose our robot loses one laser scan over Wi-Fi. A newer scan may already be available. Waiting to recover old data can be less useful than continuing with fresh observations.

ROS 2 exposes **Quality of Service**, or **QoS**, settings for these tradeoffs:

- **Reliability:** best effort permits loss; reliable delivery uses mechanisms such as retransmission.
- **History and depth:** control how many samples are retained, subject to resource limits.
- **Durability:** transient local can retain samples for compatible late subscribers; volatile does not retain them for that purpose.
- **Deadline, lifespan, and liveliness:** describe update expectations, sample expiry, and indications that a publisher remains alive.

Publisher and subscriber policies must be compatible. For example, a subscriber requesting reliable delivery cannot match a publisher offering only best effort. Both can appear in the graph while exchanging no data. See the [QoS documentation and compatibility tables](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/topics/About-Quality-of-Service-Settings.html).

Reliable delivery does not guarantee that an application processes a message before a physical deadline. Middleware delivery, callback execution, and actuator response are different parts of the system.

## Executors determine when callbacks run

Receiving data and running application code are separate events. An **executor** manages the execution of callbacks for subscriptions, timers, services, and other events. A callback is the function invoked to handle an event, such as a new scan.

An executor can use one thread or multiple threads. **Callback groups** constrain which callbacks may run concurrently. A slow callback can therefore delay other work even when the network delivers data promptly. Adding threads does not automatically remove those constraints or make shared state safe. See the [executor documentation](https://docs.ros.org/en/rolling/ROS-Framework/client-libraries/About-Executors/About-Executors.html).

When someone says a robot has a latency problem, it is useful to ask where the delay occurs: sensor acquisition, transport, callback scheduling, computation, or hardware response. “ROS is slow” leaves most of the diagnosis unresolved.

## Packages and startup complete the picture

Several terms describe how a ROS 2 application is assembled:

| Term | Meaning |
| --- | --- |
| Package | A unit containing code, interface definitions, configuration, or other resources, with metadata and dependencies |
| Workspace | A development environment containing packages and their build outputs |
| colcon | A tool that orchestrates building multiple packages |
| ament | ROS 2 build infrastructure, including support around CMake |
| Launch file | A description of processes to start and their configuration |

Launch files can supply parameters, namespaces, and remappings so that a system starts consistently. See the [build tools overview](https://docs.ros.org/en/rolling/Developer-Tools/About-Build.html) and [launch overview](https://docs.ros.org/en/rolling/Developer-Tools/About-Launch.html).

Some nodes also implement a **managed lifecycle**, with states such as unconfigured, inactive, and active. This allows a supervisor to prepare hardware and configuration before activating a subsystem. Starting a process and making its robot functionality ready are separate steps. Lifecycle behavior is something a node implements, rather than a guarantee for every node. See the [managed node design](https://design.ros2.org/articles/node_lifecycle.html).

A **distribution** is a versioned collection of ROS packages. Names such as Humble, Jazzy, and Lyrical identify distributions, each with supported platforms and a support window. Rolling is the development distribution. For a project, choose a supported release that matches your hardware, required packages, and simulator, and read that release’s documentation. The [release list](https://docs.ros.org/en/rolling/Releases.html) is the reference to check as these details change.

## Reading a ROS 2 architecture conversation

Consider this description:

> The driver publishes scans. The costmap subscribes to them. Navigation accepts an action goal and publishes velocity commands. Everything starts through launch, but the controller stays inactive until bringup finishes.

The architecture is now readable. A sensor produces a stream. Another component consumes it to represent the environment. A task interface accepts a destination. Repeated commands drive movement. Startup configuration and lifecycle management decide when the pieces become operational. **Bringup** is the practical process of starting and preparing those pieces.

The remaining questions concern the robot’s physical interpretation of that data. Where is an obstacle measured from? How does the robot know where it is? Who turns a desired velocity into wheel motion? Those are the subjects of Part 2.

## Further reading

- [ROS 2 documentation](https://docs.ros.org/) is the main entry point; select your distribution before following implementation instructions.
- [ROS 2 design articles](https://design.ros2.org/) explain the reasoning behind architectural decisions.
- [Robot Operating System 2: Design, architecture, and uses in the wild](https://doi.org/10.1126/scirobotics.abm6074), by Macenski and colleagues, gives a broader account of the platform and its applications.

*Continue with [ROS 2 for Programmers Part 2]({{ '/ros2/part-2/' | relative_url }}) for the concepts that connect this software architecture to a moving robot.*

[Back to all articles]({{ '/' | relative_url }})
