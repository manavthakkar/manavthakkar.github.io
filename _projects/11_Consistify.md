---
name: Consistify
side: true
tools: [Python, Streamlit, Image Processing]
image: https://raw.githubusercontent.com/manavthakkar/consistify/refs/heads/main/assets/filled-year.png
description: "A habit tracker that works on paper: fill in a template, then upload a photo at the end of the month."
---
# Consistify

![Consistify logo](https://raw.githubusercontent.com/manavthakkar/consistify/refs/heads/main/assets/consistify-logo-full.png)

I wanted to track habits without opening an app every day. With Consistify, you mark your habits on a printed template and upload a photo once a month. The app reads the marks and creates monthly and yearly reports.

<div style="text-align: center;">
  <img src="../assets/images/process-template.png" alt="Steps from a photo of the template to the extracted habit data" style="max-width: 100%; height: auto;">
  <p><em>Reading the template</em></p>
</div>

The template is read with OpenCV. The app is built with Streamlit, with Firebase for accounts and storage. I designed the templates and reports in Figma.

<div style="text-align: center;">
  <img src="../assets/images/insights.png" alt="Monthly and yearly habit reports" style="max-width: 100%; height: auto;">
  <p><em>Monthly and yearly reports</em></p>
</div>

<p class="text-center">
{% include elements/button.html link="https://consistify.streamlit.app" text="Open the app" %}
{% include elements/button.html link="https://www.linkedin.com/feed/update/urn:li:activity:7280232565288927232/" text="Video" %}
{% include elements/button.html link="https://github.com/manavthakkar/consistify" text="GitHub" %}
</p>
