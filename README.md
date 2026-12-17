<h1 align="center">Sakshi Bhatia</h1>

<p align="center">
  <b>Robot learning · Manipulation · Generalization to unseen objects</b><br>
  MS Robotics, Northeastern University · Helping Hands Lab (Prof. Robert Platt)
</p>

<p align="center">
  <a href="https://sakshi79.github.io">Website</a> ·
  <a href="https://medium.com/@sakshi77">Blog</a> ·
  <a href="https://www.linkedin.com/in/sakshi-bhatia-sb/">LinkedIn</a> ·
  <a href="mailto:sakshib.grads@gmail.com">Email</a>
</p>

I build every piece of the robot learning loop: hardware that collects demonstrations, simulators that test policies fast, benchmarks that check whether a policy generalizes to new objects, and the policies that generalize out-of-distribution.
<table>
  <tr>
    <td align="center"><img src="assets/OOD_unseen.gif" height = "200" width="200" alt="Policy grasping unseen YCB objects zero-shot"></a></td>
    <td align="center"><a href="https://github.com/sakshi79/robomimic2d"><img src="assets/lift2d.gif" height = "200" width="200" alt="Diffusion Policy rollout in RoboMimic2D"></a></td>
    <td align="center"><a href="https://github.com/sakshi79/robosuiteYCB"><img src="assets/011_banana.png" width="380" align="right" alt="PSwapping YCB objects into robosuite PickPlace"></a></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Zero-shot on unseen objects (Trained only on Cube) </b></sub></td>
    <td align="center"><sub><b>RoboMimic2D: 2D simulation env for policy learning</b></sub></td>
    <td align="center"><sub><b>robosuiteYCB: 37 objects, one argument</b></sub></td>
  </tr>
</table>

**Open to** robot learning, ML and software engineering roles

---

### Robot learning

**An attempt towards visual generalization.** · first-author paper, in preparation

- **Zero-shot evaluation** on unseen YCB objects.
- **Foundation models explored:** SAM3 for text-prompted object masks at test time, and DepthPro for a metric-depth channel in RGB-D training

<sub>PyTorch · Diffusion Policy · robomimic · robosuite · MuJoCo · SAM3 & DepthPro via Hugging Face Transformers · NVIDIA A100 / RTX 5090</sub>

<br>

<a href="https://github.com/sakshi79/robomimic2d"><img src="https://github.com/sakshi79/robomimic2d/raw/master/assets/lift2d_demo.gif" width="380" align="right" alt="Lift2D demo"></a>

**[RoboMimic2D](https://github.com/sakshi79/robomimic2d)**: a 2D manipulation benchmark that mirrors RoboMimic's task structure, so policy ideas can be tested in minutes instead of hours.

- Rigid-body physics in Pymunk, with grip force derived from friction and a contact-based grasp state machine
- Gymnasium API, teleoperated demo recording into a zarr replay buffer
- Full robomimic pipeline: 4 policies, evaluated on 50 held-out seeds over 3 training seeds
- From pixels, Diffusion Policy reaches 100% vs. 69% for BC-RNN

<sub>Pymunk · Gymnasium · zarr · robomimic · PyTorch</sub>

<br clear="right">

<a href="https://github.com/sakshi79/robosuiteYCB"><img src="assets/011_banana.png" width="380" align="right" alt="PickPlaceCan with a YCB banana in place of the can"></a>

**[robosuiteYCB](https://github.com/sakshi79/robosuiteYCB)**: adds the YCB object set to robosuite, so manipulation policies can be tested on objects they never saw in training.

- Swap any of 37 YCB objects into Lift or the PickPlace tasks with one argument: `object_type="011_banana"`
- The new object keeps the original object's observation names, success check and target bin, so already-trained policies run unchanged
- Camera observations show textured YCB meshes

<sub>robosuite · MuJoCo · Python</sub>

<br clear="right">

**Also:** built a GELLO teleoperation rig for collecting demonstrations on a UR5 arm.

---

### Perception & simulation

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sakshi79/Augmented_Reality"><img src="assets/ar_shaded_helix.png" width="100%" alt="OpenGL-shaded DNA helix rendered on a checkerboard"></a>
<h4><a href="https://github.com/sakshi79/Augmented_Reality">Pose estimation, object tracking and Augemented Reality</a></h4>
Calibrates a camera from a checkerboard, estimates the target's 6-DoF pose with solvePnP every frame, and renders 3D objects locked to it, in wireframe or OpenGL-shaded mode. Also tracks any flat textured target using ORB features and a RANSAC homography.
<br><sub>C++17 · OpenCV · OpenGL · GLFW · CMake</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/sakshi79/physics_sim"><img src="https://github.com/sakshi79/physics_sim/raw/HEAD/cannonball.gif" width="100%" alt="Cannonball simulation"></a>
<h4><a href="https://github.com/sakshi79/physics_sim">Physics simulations, two ways</a></h4>
Each simulation is written twice: physics from scratch in NumPy with Pygame rendering, and again on the Pymunk engine. Includes a cannonball and a billiard table with an adjustable coefficient of restitution.
<br><sub>Python · NumPy · Pygame · Pymunk</sub>
</td>
</tr>
</table>

**Also:**

- [aefaalgo](https://pypi.org/project/aefaalgo/): a pip-installable Python implementation of the Artificial Electric Field Algorithm (Yadav et al.)
- Runner-up, Best Android XR App with Gemini Live API (Google DeepMind), MIT Reality Hack 2026

---

### Toolbox

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-1F2937?style=flat-square)
![robosuite](https://img.shields.io/badge/robosuite-1F2937?style=flat-square)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
