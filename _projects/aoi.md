---
layout: project
title: "Automated Optical Inspection (AOI)"
category: Embedded Systems
description: "A machine I built that checks circuit boards automatically with a camera."
tags: [Python, OpenCV, PyQt5, Firebase]
date: 2026-05-01
splash_image: /assets/images/projects/aoi.webp
github: https://github.com/Tristan-Bihler/Feintechnikschule_Gesellenstueck_AOI
---

<div class="travel-gallery">
  <figure>
    <img src="{{ '/assets/images/projects/aoi.webp' | relative_url }}" alt="AOI machine with touchscreen, emergency stop and red ring light">
    <figcaption>I built this machine to check assembled circuit boards for faults.</figcaption>
  </figure>
</div>


A camera with a red ring light takes a picture of the board, and the software compares it to a reference.

A check takes less than 5 seconds and finds over 97% of the defined faults.

It taught me how to bring mechanics, camera, motors and user interface together in one system.
