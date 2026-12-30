---
name: Mechano-B
tools: [Kinematics, CAD, 3D printing]
image: https://manavthakkar.github.io/assets/gifs/mechano-b.gif
description: A 12-degree-of-freedom quadruped that walks, trots and turns. Built with a team for a state-level robotics competition.
---
# Mechano-B

Mechano-B is a quadruped robot with three motors per leg, built with a team for a state-level robotics competition. The goal was to walk on flat ground and slopes.

![Mechano-B quadruped robot](https://manavthakkar.github.io/assets/images/mechano-b.png)

## What I worked on

- **Design:** from sketches to the SolidWorks model used for 3D printing
- **Walking gait:** inverse kinematics solved with SolidWorks motion analysis, then programmed on an Arduino

The hardest part was coordinating and calibrating all 12 motors for a stable walk. We also wanted it to climb stairs, but didn't get that far.

It won the four-legged robot category at ROBOFEST-Gujarat 2.0 and was selected for display at Gujarat Science City.

<details class="mb-4">
  <summary>Result letter</summary>
  <img src="{{ '/assets/images/quadruped_result.jpg' | relative_url }}" alt="Letter from the Gujarat Council on Science and Technology announcing the competition result" class="img-fluid mt-3">
</details>

<p class="text-center">
{% include elements/button.html link="https://www.youtube.com/watch?v=STtnWCDY_4Q" text="Video" %}
{% include elements/button.html link="https://www.linkedin.com/feed/update/urn:li:activity:6917747085748449280/" text="LinkedIn post" %}
</p>
