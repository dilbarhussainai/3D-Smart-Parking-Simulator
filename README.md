# 3D Smart Parking Simulator

A 3D smart parking simulator built for a university HCI & Computer Graphics project at Allama Iqbal Open University (AIOU). It models the AIOU parking area with 10 bays (P1–P10) and shows how a smart parking system can guide a driver from entry to exit.

## Features

- **Live bay sensors** — every bay P1–P10 has a sensor indicator that turns green when free (~3.1 m) and red when occupied (~1.1 m), with the distance also shown on the 2D slot map.
- **ANPR gate camera** — number plate scan with flash animation on entry and exit, recording plate number and entry time.
- **Billing & receipt** — parking fee calculated on exit (Rs 50/hour, accessible bay free) with a full receipt showing bay, entry/exit times, duration and total.
- **A\* Auto Park** — finds the nearest free bay and drives the car there along the shortest route using the A\* pathfinding algorithm.
- **Bay types** — P1 accessible bay, P9–P10 EV charging bays, standard bays in between.
- **Manual driving** — WASD keyboard controls and touch buttons.
- **4 camera views** — overview, chase, driver seat and gate CCTV.
- **Live traffic and night mode** — other cars arrive and leave; headlights and lamps switch on at night.

## HCI concepts

- Visibility of system status (green/red bay indicators, live slot map)
- Accessibility (dedicated accessible bay, clear large controls)
- Nielsen's usability heuristics applied to the interface

## Computer Graphics concepts

- 3D modelling with Three.js / WebGL
- Transformations (translation, rotation) for cars and the automatic gate
- Projection and multiple camera views
- Lighting, shading, shadows and tone mapping
- Z-buffer depth handling

## How to run

Open `index.html` in any modern browser. No build step or server is required; Three.js loads from a CDN.

> Note: bay sensors and plate recognition are simulated in software. A real deployment would use ultrasonic bay sensors, a magnetic loop at the gate, a camera with OCR for plates, and a microcontroller such as Arduino or ESP32.

## Author

**Dilbar Hussain** — BS Computer Science student at Allama Iqbal Open University, interested in AI.
GitHub: [@dilbarhussainai](https://github.com/dilbarhussainai)
