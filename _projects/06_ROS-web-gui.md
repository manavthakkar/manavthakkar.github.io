---
name: ROS Web GUI
tools: [ROS, GUI, Quadruped]
image: https://manavthakkar.github.io/assets/gifs/ROS-web-gui.gif
description: A browser interface for driving a quadruped, with live video and a person-following mode.
---
# ROS Web GUI

A web interface for controlling a ROS-based quadruped, built in a group project for the course Construction Robotics at TU Hamburg.

![The web interface](https://manavthakkar.github.io/assets/images/web-gui.png)

- **Manual control:** direction buttons, a joystick and predefined actions, with live video from the robot
- **Person following:** MediaPipe detects body landmarks, and the robot follows a point on the abdomen

The page is plain HTML, CSS and JavaScript, and talks to ROS through Rosbridge. The university Wi-Fi added too much delay, so we ran everything over a mobile hotspot.

<p class="text-center">
{% include elements/button.html link="https://www.linkedin.com/feed/update/urn:li:activity:7162078663511896064/" text="Video" %}
{% include elements/button.html link="https://drive.google.com/file/d/1J3n438PW5EqMj7WWqf7FyHSNZ-YNkqSv/view?usp=drive_link" text="Paper" %}
{% include elements/button.html link="https://github.com/manavthakkar/construction-robotics-TUHH" text="GitHub" %}
</p>
