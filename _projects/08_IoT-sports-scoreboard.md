---
name: IoT Sports Scoreboard
side: true
tools: [Microcontroller, IoT, ESP32]
image: https://manavthakkar.github.io/assets/images/iot-sports-scoreboard.png
description: Live cricket scores on an ESP32 and a small LCD.
---
# IoT Sports Scoreboard

An ESP32 that shows the live score of a cricket match on a 16×2 LCD, so you can follow the game without opening a website.

![The scoreboard showing a live score]({{ '/assets/images/iot-sports-scoreboard.png' | relative_url }})

The scores come from Cricbuzz through a small API set up in ThingSpeak. The ESP32 fetches them over Wi-Fi and updates the display. The code is written in C++ with the Arduino IDE.

<p class="text-center">
{% include elements/button.html link="https://www.linkedin.com/posts/manavt2000_iot-internetofthings-esp32-ugcPost-6792124845103583232-5Qhq/" text="Video" %}
</p>
