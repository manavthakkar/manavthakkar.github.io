---
name: Image-Guided Robotic Needle Placement
tools: [Python, NumPy, ROS]
image: https://manavthakkar.github.io/assets/gifs/robotic-needle-placement.gif
description: Planning and executing a needle insertion with a 7-axis Franka Emika arm.
---
# Image-Guided Robotic Needle Placement

In this course project, a Franka Emika arm inserts a needle into a plastic tumor placed inside a model skeleton. One team located the tumor and the entry point with a depth camera. I was on the team that planned and executed the robot's motion.

![The robot arm above the model skeleton](https://manavthakkar.github.io/assets/images/robotic-surgery.png)

## How it works

- Inverse kinematics written by hand, without MoveIt
- Fifth-degree polynomial trajectories for smooth motion
- A straight-line path from the entry point to the tumor

Some motions that worked in simulation caused errors on the real arm, so much of the work was finding out why.

Done for the course Robotics and Navigation in Medicine at the [Institute of Medical Technology and Intelligent Systems](https://mtec.et8.tuhh.de/), TU Hamburg.

<p class="text-center">
{% include elements/button.html link="https://drive.google.com/drive/u/1/folders/1APgcHeqcUnNbrICeB_O92IPUFeoDNwJ5" text="Project files" %}
</p>
