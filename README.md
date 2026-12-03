<h1 align="center">Sakshi Bhatia</h1>

<p align="center">
  <b>Robot learning · Manipulation · Simulation</b><br>
  MS Robotics, Northeastern University · Helping Hands Lab (Prof. Robert Platt)
</p>

<p align="center">
  <a href="https://sakshi79.github.io">Website</a> ·
  <a href="https://medium.com/@sakshi77">Blog</a> ·
  <a href="https://www.linkedin.com/in/sakshi-bhatia-sb/">LinkedIn</a> ·
  <a href="mailto:sakshib.grads@gmail.com">Email</a>
</p>

I build every piece of the robot learning loop: hardware that collects demonstrations, simulators that test policies fast, and the policies themselves. Outside robotics, I build real-time vision and 3D apps in C++ and Python.

**Open to** robotics, ML and software engineering roles · happy to relocate across the globe.

---

### Featured: RoboMimic2D

<a href="https://github.com/sakshi79/robomimic2d"><img src="https://github.com/sakshi79/robomimic2d/raw/master/assets/lift2d_demo.gif" width="420" align="right" alt="Lift2D demo"></a>

**[RoboMimic2D](https://github.com/sakshi79/robomimic2d)** is a 2D manipulation benchmark that mirrors RoboMimic's task structure, so policy ideas can be tested in minutes instead of hours.

- Rigid-body physics in Pymunk, with grip force derived from friction and a contact-based grasp state machine
- Gymnasium API, teleoperated demo recording into a zarr replay buffer
- Full robomimic pipeline: 4 policies, evaluated on 50 held-out seeds over 3 training seeds
- From pixels, Diffusion Policy reaches 100% vs. 69% for BC-RNN

<sub>Pymunk · Gymnasium · zarr · robomimic · PyTorch</sub>

<br clear="right">

---

### More projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sakshi79/Augmented_Reality"><img src="https://github.com/sakshi79/Augmented_Reality/raw/HEAD/assets/ar_shaded_helix.png" width="100%" alt="OpenGL-shaded DNA helix rendered on a checkerboard"></a>
<h4><a href="https://github.com/sakshi79/Augmented_Reality">Camera calibration & AR</a></h4>
Real-time AR pipeline: calibrates the camera from a checkerboard, estimates pose with solvePnP, and renders virtual 3D objects that track the target, in wireframe or OpenGL-shaded mode. Also tracks any flat textured target using ORB features and a RANSAC homography.
<br><sub>C++17 · OpenCV · OpenGL · GLFW · CMake</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/sakshi79/physics_sim"><img src="https://github.com/sakshi79/physics_sim/raw/HEAD/cannonball.gif" width="100%" alt="Cannonball simulation"></a>
<h4><a href="https://github.com/sakshi79/physics_sim">Physics simulations, two ways</a></h4>
Each simulation is written twice: physics from scratch in NumPy with Pygame rendering, and again on the Pymunk engine. Includes a cannonball and a billiard table with an adjustable coefficient of restitution.
<br><sub>Python · NumPy · Pygame · Pymunk</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<!-- Screenshot goes here once committed to earth_sim/assets -->
<h4><a href="https://sakshi79.github.io/earth_sim/">Earth Sim</a> · <a href="https://github.com/sakshi79/earth_sim">code</a></h4>
Browser game on a 3D globe: pick any place on Earth and explore it on foot over real terrain built from NASA imagery and elevation tiles, on desktop or phone. Typed, unit-tested, and deployed automatically by GitHub Actions.
<br><sub>TypeScript · three.js · Vite · Vitest · GitHub Actions</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/sakshi79/video_effects"><img src="https://github.com/sakshi79/video_effects/raw/HEAD/assets/effects_strip.png" width="100%" alt="Gradient magnitude, emboss and color-face effects"></a>
<!-- TODO: add footage credit line here (creator + reel link) -->
<h4><a href="https://github.com/sakshi79/video_effects">Real-time video effects</a></h4>
Live webcam filters toggled from the keyboard: Sobel edges, gradient magnitude, emboss, blur-and-quantize, plus face-aware effects using Haar-cascade detection. An optimized blur runs about 6× faster than the naive version (0.79 s → 0.13 s per image).
<br><sub>C++17 · OpenCV · CMake</sub>
</td>
</tr>
</table>

**Also:** built a GELLO teleoperation rig for demonstration collection on a UR5 arm · [aefaalgo](https://pypi.org/project/aefaalgo/), a pip-installable Python implementation of the Artificial Electric Field Algorithm (Yadav et al.) · runner-up, Best Android XR App with Gemini Live API (Google DeepMind), MIT Reality Hack 2026

---

### Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-1F2937?style=flat-square)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
