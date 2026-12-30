---
name: ADBot
tools: [ROS, Navigation, AMR]
image: https://manavthakkar.github.io/assets/gifs/adbot.gif
description: An indoor delivery robot that navigates to a location chosen on a map and unlocks with a QR code.
---
# ADBot: Autonomous Delivery Robot

ADBot is an indoor delivery robot for places like offices and hospitals, built as our final-year bachelor's project. The sender picks a destination on a map, the robot drives there while avoiding obstacles, and the recipient unlocks it with a QR code.

![ADBot drawing](https://manavthakkar.github.io/assets/images/adbot-drawing.jpeg)

## What I worked on

- **Design:** the CAD model and the 3D-printed body
- **Navigation:** autonomous navigation with the ROS navigation stack and a 2D LiDAR
- **Integration:** connecting the subsystems in ROS, including live video from a Raspberry Pi camera

Most of the work went into tuning the navigation parameters, largely by trial and error.

![ADBot](https://manavthakkar.github.io/assets/images/adbot.jpeg)

**Build log:**
[Concept](https://www.linkedin.com/posts/open-source-robotics-foundation_project-ros-technology-activity-6920412550727708672-o6te?utm_source=share&utm_medium=member_desktop) ·
[3D printing](https://www.linkedin.com/posts/manavt2000_3dprinting-robotics-amr-activity-6922137953884405760-YUPW/) ·
[Teleoperation](https://www.linkedin.com/posts/manavt2000_delivery-robot-amr-activity-6922869511616372736-_omh/) ·
[QR code](https://www.linkedin.com/feed/update/urn:li:activity:6925658072698761216/) ·
[Mapping](https://www.linkedin.com/posts/open-source-robotics-foundation_slam-robotics-deliveryrobot-activity-6929844665529614336-7qFD?utm_source=share&utm_medium=member_desktop) ·
[Navigation](https://www.linkedin.com/feed/update/urn:li:activity:6933326224974852096/)
