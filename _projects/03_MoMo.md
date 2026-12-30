---
name: MoMo - Modular Mobile Robot
tools: [AMR, ROS2, Open Source, nav2]
image: https://manavthakkar.github.io/assets/gifs/momo-with-localization-module.gif
description: An open-source, modular research platform developed at ITL, TU Hamburg. I worked on its CAD model, navigation and simulation.
---

# MoMo: Modular Mobile Robot

MoMo is an open-source mobile robot for research, developed at the Institut für Technische Logistik, TU Hamburg. Its top modules can be swapped, so the same base can be used for different experiments. I worked on it with [Markus Knitt](https://de.linkedin.com/in/markus-knitt-a67498127).

![MoMo Robot](https://manavthakkar.github.io/assets/images/momo.jpeg)

*Image source: ITL TUHH Social Media*

## What I worked on

- **Robot model:** the CAD model in SolidWorks, exported as a URDF for Gazebo and Isaac Sim
- **Navigation:** mapping with slam_toolbox, localization with AMCL, and planning with Nav2
- **Sensor fusion:** wheel odometry and LiDAR, using robot_localization
- **Simulation:** Gazebo and NVIDIA Isaac Sim, with simulated sensors
- **Experiments:** odometry experiments using a motion capture system
- **Documentation:** the project website, with assembly animations made in Fusion 360

<p class="text-center">
{% include elements/button.html link="https://tore.tuhh.de/entities/publication/26e95c56-8320-42a0-91a5-01432206b62c" text="Paper" %}
{% include elements/button.html link="https://tuhh-itl.github.io/MoMo/" text="Documentation" %}
{% include elements/button.html link="https://github.com/TUHH-ITL/MoMo" text="GitHub" %}
</p>
