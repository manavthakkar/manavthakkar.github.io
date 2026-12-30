---
name: Autonomous Navigation with Elevation Mapping
tools: [C++, ROS, Quadruped]
image: https://manavthakkar.github.io/assets/images/obstacles.png
description: Obstacle avoidance for a quadruped, using elevation maps built from a depth camera.
---
# Autonomous Navigation with Elevation Mapping

The Velodyne LiDAR on our Unitree A1 quadruped did not detect every obstacle in its path. In this project, I added 2.5D elevation mapping to its navigation, so that it could plan around them. I did it at the Institute of Digital and Autonomous Construction, TU Hamburg, supervised by [Aditya Tandon](https://de.linkedin.com/in/tandon-aditya).

<div style="display: flex; justify-content: center; align-items: center; gap: 20px;">
  <div>
    <img src="../assets/gifs/obstacle.gif" alt="The robot navigating without elevation mapping" style="max-width: 100%; height: auto;">
    <p style="text-align: center;"><em>Without elevation mapping</em></p>
  </div>
  <div>
    <img src="../assets/gifs/avoid-obstacle.gif" alt="The robot navigating with elevation mapping" style="max-width: 100%; height: auto;">
    <p style="text-align: center;"><em>With elevation mapping</em></p>
  </div>
</div>

## How it works

- An Intel RealSense D435i depth camera provides the point cloud
- The [elevation_mapping](https://github.com/ANYbotics/elevation_mapping) package turns it into a height map around the robot
- A custom [costmap_2d](http://wiki.ros.org/costmap_2d) layer passes the height information to the ROS navigation stack, which replans around obstacles
- Mapping runs on an Intel NUC, and everything else on a Jetson Xavier NX

I tested it indoors, including on a mock construction site.

{% include elements/video.html id="CFtqexe72H4" %}

<p class="text-center">
{% include elements/button.html link="https://docs.google.com/presentation/d/1ZUIUlANvL4nHu4aaX5m-RTa3UdeAc5lBVQsdEUl_fEc/edit?usp=sharing" text="Presentation" %}
</p>
