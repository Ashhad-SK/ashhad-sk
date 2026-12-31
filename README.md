# Hi, I'm Ashhad SK

3rd-year B.E. Robotics & Artificial Intelligence student (VTU, Karnataka, India) building autonomous mobile robots, manipulation pipelines, and perception systems with **ROS 2 Jazzy**. Open to robotics internships (remote or Karnataka / South India).

[LinkedIn](https://www.linkedin.com/in/ashhad-sk) · [Portfolio](https://ashhad-sk.netlify.app/) · [ashhadsk599@gmail.com](mailto:ashhadsk599@gmail.com)

## Featured Robotics Repositories

| Repository | Summary | CI |
|---|---|---|
| [`amr-nav2-gazebo`](https://github.com/Ashhad-SK/amr-nav2-gazebo) | Differential-drive AMR in Gazebo Harmonic with LiDAR + IMU, EKF sensor fusion, SLAM Toolbox, and Nav2 waypoints | [![build](https://github.com/Ashhad-SK/amr-nav2-gazebo/actions/workflows/build.yml/badge.svg)](https://github.com/Ashhad-SK/amr-nav2-gazebo/actions/workflows/build.yml) |
| [`llm-ros2-navigator`](https://github.com/Ashhad-SK/llm-ros2-navigator) | Natural-language commands to validated Nav2 waypoint actions (OpenAI-compatible, Gemini, offline parser; 21 unit tests) | [![ci](https://github.com/Ashhad-SK/llm-ros2-navigator/actions/workflows/ci.yml/badge.svg)](https://github.com/Ashhad-SK/llm-ros2-navigator/actions/workflows/ci.yml) |
| [`vision-pick-place-moveit2`](https://github.com/Ashhad-SK/vision-pick-place-moveit2) | 6-DOF tabletop arm URDF, MoveIt 2 SRDF/KDL config, OpenCV HSV & ArUco 3D ray-plane localization (`0.40–1.46 mm` synthetic error), 10-step planner | [![ci](https://github.com/Ashhad-SK/vision-pick-place-moveit2/actions/workflows/ci.yml/badge.svg)](https://github.com/Ashhad-SK/vision-pick-place-moveit2/actions/workflows/ci.yml) |
| [`pid-line-follower-esp32`](https://github.com/Ashhad-SK/pid-line-follower-esp32) | Competition PID line follower: closed-loop simulator (`83%` RMS CTE reduction), matplotlib error plots, Arduino & ESP32 micro-ROS Jazzy firmware | [![ci](https://github.com/Ashhad-SK/pid-line-follower-esp32/actions/workflows/ci.yml/badge.svg)](https://github.com/Ashhad-SK/pid-line-follower-esp32/actions/workflows/ci.yml) |
| [`yolo-person-follower-ros2`](https://github.com/Ashhad-SK/yolo-person-follower-ros2) | YOLOv8 person-following ROS 2 node, IoU-gated tracker (`0` distractor swaps, occlusion recovery), PD visual servoing & Colab GPU notebook | [![ci](https://github.com/Ashhad-SK/yolo-person-follower-ros2/actions/workflows/ci.yml/badge.svg)](https://github.com/Ashhad-SK/yolo-person-follower-ros2/actions/workflows/ci.yml) |

## Visual Results Gallery

<table>
  <tr>
    <td width="50%" align="center">
      <b>AMR Warehouse SDF, LiDAR &amp; Waypoints</b><br/>
      <a href="https://github.com/Ashhad-SK/amr-nav2-gazebo"><img src="https://raw.githubusercontent.com/Ashhad-SK/amr-nav2-gazebo/main/docs/warehouse_layout_waypoints.png" width="100%" alt="AMR warehouse blueprint"/></a>
    </td>
    <td width="50%" align="center">
      <b>LLM → Nav2 Plan &amp; Safety Rejections</b><br/>
      <a href="https://github.com/Ashhad-SK/llm-ros2-navigator"><img src="https://raw.githubusercontent.com/Ashhad-SK/llm-ros2-navigator/main/docs/nav_plan_demo.png" width="100%" alt="LLM Nav2 plan demo"/></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>OpenCV HSV + ArUco 3D Workcell Trajectories</b><br/>
      <a href="https://github.com/Ashhad-SK/vision-pick-place-moveit2"><img src="https://raw.githubusercontent.com/Ashhad-SK/vision-pick-place-moveit2/main/docs/pick_place_trajectory.png" width="100%" alt="Pick and place trajectories"/></a>
    </td>
    <td width="50%" align="center">
      <b>PID Line Follower — Cross-Track Error (−83% RMS)</b><br/>
      <a href="https://github.com/Ashhad-SK/pid-line-follower-esp32"><img src="https://raw.githubusercontent.com/Ashhad-SK/pid-line-follower-esp32/main/docs/pid_comparison.png" width="100%" alt="PID comparison plot"/></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>YOLOv8 Person Follower — Telemetry &amp; Recovery</b><br/>
      <a href="https://github.com/Ashhad-SK/yolo-person-follower-ros2"><img src="https://raw.githubusercontent.com/Ashhad-SK/yolo-person-follower-ros2/main/docs/following_telemetry.png" width="100%" alt="Person follower telemetry"/></a>
    </td>
    <td width="50%" align="center">
      <b>YOLOv8 Person Follower — Top-Down Trajectory</b><br/>
      <a href="https://github.com/Ashhad-SK/yolo-person-follower-ros2"><img src="https://raw.githubusercontent.com/Ashhad-SK/yolo-person-follower-ros2/main/docs/following_trajectory.png" width="100%" alt="Person follower trajectory"/></a>
    </td>
  </tr>
</table>

## Core Stack

- **Robotics:** ROS 2 Jazzy, Nav2, SLAM Toolbox, MoveIt 2, Gazebo Harmonic, URDF/Xacro, `robot_localization`
- **Perception & AI:** OpenCV, ArUco, YOLOv8, NumPy, Python, C++
- **Embedded & Control:** Arduino, ESP32, micro-ROS, PID Control, AutoCAD
- **Automation & Tooling:** REST APIs, webhooks, Make.com, n8n, Docker, GitHub Actions

## Competitions & Background

- **Robo Soccer** — Shaastra, IIT Madras (Dec 2024 – Jan 2025)
- **PID Line Follower (Path Pilot)** — Technocultura, PES College of Engineering, Mandya (2025)
- **Co-founder & Automation Engineer** — A&A Media.co (Aug 2025 – Present): built API/webhook automation pipelines reducing manual ops by ~70% for 25+ clients
