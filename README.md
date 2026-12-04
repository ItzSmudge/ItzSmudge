<h1 align="center">Hi, I'm Helitha 👋</h1>

<p align="center">
  <b>MEng Robotics &amp; AI @ University College London</b><br>
  Robot learning · simulation · control · embedded systems
</p>

<p align="center">
  <!-- TODO: replace with your LinkedIn URL -->
  <a href="https://www.linkedin.com/in/helitha-cooray/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://github.com/ItzSmudge?tab=repositories"><img src="https://img.shields.io/badge/All_projects-181717?style=for-the-badge&logo=github&logoColor=white" alt="All projects"></a>
</p>

I build robots and the software that teaches them. Most of my recent work turns teleoperated demonstrations into data that a robot policy can learn from, across both MuJoCo simulation and real hardware.

---

## 🦾 Featured projects

### Vision-Language-Action policy on a real xArm 7
**[IXN-Project-Team-Extensify](https://github.com/ItzSmudge/IXN-Project-Team-Extensify)** · *UCL IXN industry project with Extend Robotics*

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/ixn-act-rollout.gif" alt="Trained ACT policy autonomously picking a cylinder and inserting it into a slot on a real xArm 7" width="100%"><br>
      <sub><b>Trained ACT policy</b> running autonomously (1.5× speed)</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/ixn-groot-rollout.gif" alt="Fine-tuned NVIDIA GR00T N1.5 policy autonomously picking a cylinder and inserting it into a slot on a real xArm 7" width="100%"><br>
      <sub><b>Fine-tuned GR00T N1.5</b> running autonomously (1.5× speed)</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="assets/ixn-xarm7-demo.gif" alt="Teleoperated demonstration from the training dataset, seen from the static camera and the wrist camera" width="640"><br>
      <sub>A teleoperated training demonstration, shown from the static camera and the wrist camera.</sub>
    </td>
  </tr>
</table>

We trained policies that let a real **xArm 7** with a 2-finger gripper pick up a cylinder and insert it into a slot, with no human input at run time.

- **Data:** we recorded and curated teleoperated demonstrations from two cameras (static and wrist). The pipeline trims and pads each episode, then labels and validates it in **LeRobot** format before upload to **Hugging Face**.
- **Policies:** we trained **ACT** and fine-tuned **NVIDIA GR00T N1.5** and **SmolVLA** on UCL's remote RTX GPU workstations.
- **Deployment:** an inference server sends the policy's actions to a robot client that drives the arm.

`Python` `PyTorch` `LeRobot` `GR00T N1.5` `ACT` `SmolVLA` `Hugging Face`

<br>

### Robot Arm Simulator: a multi-robot MuJoCo + ROS 2 data engine for VLA
**[robot-arm-simulator](https://github.com/ItzSmudge/robot-arm-simulator)**

<p align="center">
  <img src="assets/arm-sim-grid.gif" alt="xArm7, UR5e and Franka Panda rigs performing the same pick-and-place task in MuJoCo" width="720">
</p>

This is the simulation half of the project. You teleoperate any arm in MuJoCo, render up to four camera views, and record demonstrations to Parquet, ready for VLA training.

- **Any arm, any end-effector:** scenes are assembled at runtime with `MjSpec.attach`. The xArm7, UR5e and Franka Panda work with an xArm gripper, a Robotiq 2F-85 or the 12-DOF xHand1. Adding a robot only needs a YAML config.
- **6-DOF IK with orientation lock:** holds orientation to within 0.03°. **29/29** scripted pick-and-place on every gripper rig.
- **Real-time 1 kHz physics** on about 0.6 CPU cores, with `/joint_states` published at a steady 150 Hz.
- **Ground-truth task success**, automatic *approach → grasp → transport → place* subtask labels, and **domain randomisation that the seed alone reproduces**.

`MuJoCo` `ROS 2 Humble` `Python` `Docker` `Parquet`

---

## 🔬 More projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ItzSmudge/Black-Hole-Light-Path-Simulation">
        <img src="https://raw.githubusercontent.com/ItzSmudge/Black-Hole-Light-Path-Simulation/main/blackhole_light_rays.gif" alt="Light rays bending around a black hole" width="100%">
      </a>
      <h3><a href="https://github.com/ItzSmudge/Black-Hole-Light-Path-Simulation">Black Hole Light Path Simulation</a></h3>
      Traces photon paths in Schwarzschild spacetime by integrating the geodesic equations with Christoffel symbols. It shows gravitational lensing, photon capture and the photon sphere.<br>
      <b>Graded 95%</b> · UCL Modelling &amp; Simulation<br>
      <code>MATLAB</code> <code>Numerical methods</code> <code>General relativity</code>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ItzSmudge/UCL-Robotics-Challenge">PAXTON: Autonomous Obstacle-Course Robot</a></h3>
      Built by Team 404 for the UCL Robotics &amp; AI Year 1 Challenge. The wheels change shape on their own for rough terrain, it combines Ackermann steering with differential drive, and a servo-actuated gripper hooks onto the zipline and lava-pit crossings. The control software includes PID line following, crossroad handling, IR wall following and a WiFi kill switch.<br>
      <code>Arduino / C++</code> <code>PID control</code> <code>Sensor fusion</code>
    </td>
  </tr>
</table>

<details>
<summary><b>Other things I've built</b></summary>
<br>

- [**Inverted Pendulum Control System**](https://github.com/ItzSmudge/Inverted-Pendulum-Control-System): PID, LQR and swing-up control on an Arduino Giga cart, with an RK4 simulation and a SysML model
- [**London MATLABATHON 2025**](https://github.com/ItzSmudge/London-MATLABATHON-2025): an ML fitness tracker that classifies activities from GPS and accelerometer data
- [**terminal-space-game**](https://github.com/ItzSmudge/terminal-space-game): a space game in C with ncurses
- [**MD5 Hash Decryption**](https://github.com/ItzSmudge/MD5-Hash-Decryption-Program-) · [**local-http-server**](https://github.com/ItzSmudge/local-http-server) · [**GUI Calculator**](https://github.com/ItzSmudge/Simple-Arithmetic-Calculator-with-GUI): early Python projects

</details>

---

## 🛠️ Toolbox

<p>
  <a href="https://docs.python.org/3/"><img src="https://skillicons.dev/icons?i=python&theme=dark" alt="Python" title="Python" width="48"></a>
  <a href="https://en.cppreference.com/w/cpp"><img src="https://skillicons.dev/icons?i=cpp&theme=dark" alt="C++" title="C++" width="48"></a>
  <a href="https://en.cppreference.com/w/c"><img src="https://skillicons.dev/icons?i=c&theme=dark" alt="C" title="C" width="48"></a>
  <a href="https://pytorch.org/docs/stable/"><img src="https://skillicons.dev/icons?i=pytorch&theme=dark" alt="PyTorch" title="PyTorch" width="48"></a>
  <a href="https://docs.ros.org/en/humble/"><img src="https://skillicons.dev/icons?i=ros&theme=dark" alt="ROS 2" title="ROS 2" width="48"></a>
  <a href="https://docs.arduino.cc/"><img src="https://skillicons.dev/icons?i=arduino&theme=dark" alt="Arduino" title="Arduino" width="48"></a>
  <a href="https://www.mathworks.com/help/matlab/"><img src="https://skillicons.dev/icons?i=matlab&theme=dark" alt="MATLAB" title="MATLAB" width="48"></a>
  <a href="https://docs.opencv.org/4.x/"><img src="https://skillicons.dev/icons?i=opencv&theme=dark" alt="OpenCV" title="OpenCV" width="48"></a>
  <a href="https://scikit-learn.org/stable/"><img src="https://skillicons.dev/icons?i=sklearn&theme=dark" alt="scikit-learn" title="scikit-learn" width="48"></a>
  <a href="https://docs.docker.com/"><img src="https://skillicons.dev/icons?i=docker&theme=dark" alt="Docker" title="Docker" width="48"></a>
  <a href="https://www.kernel.org/doc/html/latest/"><img src="https://skillicons.dev/icons?i=linux&theme=dark" alt="Linux" title="Linux" width="48"></a>
  <a href="https://git-scm.com/doc"><img src="https://skillicons.dev/icons?i=git&theme=dark" alt="Git" title="Git" width="48"></a>
</p>

**Also:** [MuJoCo](https://mujoco.readthedocs.io/) · [LeRobot](https://huggingface.co/docs/lerobot) · [GR00T](https://github.com/NVIDIA/Isaac-GR00T) · [Hugging Face](https://huggingface.co/docs)
