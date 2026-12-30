---
name: Hand Gesture Control
side: true
tools: [Python, Arduino, OpenCV]
image: https://manavthakkar.github.io/assets/images/hand-gesture.png
description: Switching LEDs and playing the Chrome Dino game with hand gestures.
---
# Hand Gesture Control

I came across OpenCV and MediaPipe during an internship and wanted to try them out, so I used them to control LEDs with hand gestures.

![Hand gesture detection]({{ '/assets/images/hand-gesture.png' | relative_url }})

A Python script finds the hand landmarks in the camera image and counts the raised fingers. The result goes over a serial connection to an Arduino, which switches the LEDs. I was new to programming then, and getting Python and the Arduino to talk to each other was the hardest part.

The project won second prize in the All India Automation Contest 2021.

<p class="text-center">
{% include elements/button.html link="https://www.linkedin.com/feed/update/urn:li:activity:6822224336858955776/" text="Video" %}
{% include elements/button.html link="https://circuitdigest.com/microcontroller-projects/gesture-based-intelligent-appliance-control" text="Write-up" %}
</p>

## Chrome Dino game

Someone suggested trying the same with the Chrome Dino game. Here, the distance between the thumb and the index fingertip decides when the dino jumps.

![Playing the Chrome Dino game with hand gestures]({{ '/assets/images/chrome-dino.png' | relative_url }})

<p class="text-center">
{% include elements/button.html link="https://www.linkedin.com/feed/update/urn:li:activity:6824778804926418944/" text="Video" %}
</p>
