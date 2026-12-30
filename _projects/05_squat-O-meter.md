---
name: Squat-O-Meter
side: true
tools: [Python, GUI, Signal Processing]
image: https://manavthakkar.github.io/assets/gifs/squat-o-meter.gif
description: A desktop app that counts squats using a phone's accelerometer.
---
# Squat-O-Meter

Squat-O-Meter counts squats from the accelerometer of a phone held in your hands. The phone streams its data over the local network with the Phyphox app, and a Python app counts each squat and announces it.

![The app counting squats](https://raw.githubusercontent.com/manavthakkar/squat-o-meter/main/screenshot.png)

A squat is detected as a local minimum in the acceleration. An adjustable threshold and a minimum time between squats reduce false counts. Workouts are saved, so progress can be plotted over time.

![Progress over time](https://raw.githubusercontent.com/manavthakkar/squat-o-meter/main/Progress_Report.png)

<p class="text-center">
{% include elements/button.html link="https://www.linkedin.com/feed/update/urn:li:activity:7187826427742879745/" text="Video" %}
{% include elements/button.html link="https://github.com/manavthakkar/squat-o-meter" text="GitHub" %}
</p>
