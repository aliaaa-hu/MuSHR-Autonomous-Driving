# MuSHR Autonomous Vehicle | Navigation & Control


How does a small robotic car find its position, choose a route and steer through a turn? This project connected LiDAR localization, path planning and steering control on the MuSHR platform using Python, NumPy and ROS.

[Watch the full vehicle demo (5 min 43 s, muted MP4)](https://raw.githubusercontent.com/aliaaa-hu/MuSHR-Autonomous-Driving/main/demos/full-run.mp4) · [View file on GitHub](demos/full-run.mp4)

## Three controllers on the car

| PID | Pure Pursuit | Model predictive control |
| :---: | :---: | :---: |
| ![MuSHR turning under PID control](demos/pid.gif) | ![MuSHR following a path with Pure Pursuit](demos/pp.gif) | ![MuSHR steering with MPC](demos/mpc.gif) |
| Corrects tracking error over time | Steers toward a point ahead on the path | Compares predicted trajectories before steering |

Each clip shows six seconds of a separate physical run. The routes and camera angles differ, so these clips illustrate behavior without ranking the controllers.

## From a LiDAR scan to a route

| Position estimate in simulation | Planned turn in RViz |
| :---: | :---: |
| ![Estimated and reference paths overlap through a turn](images/localization.png) | ![A curved path on the roadmap in RViz](images/planning.png) |

**Localization.** The particle filter predicts how each candidate pose changes as the car moves, then weights the candidates by how well they explain the LiDAR scan. In the 60-second simulation shown above, the median position error was **0.040 m** and the median absolute heading error was **0.004 rad**. These measurements apply to this simulated run only.

**Planning.** A* searches a roadmap for a route to the goal. A shortcutting pass checks whether a direct connection can replace intermediate waypoints without crossing an obstacle. The controller then follows the resulting reference path.

## Handling a failed navigation request

A language model can ask the car to visit a station, inspect a sign or avoid a zone. If the planner reports that a destination is unreachable, repeating the same request can waste the remaining mission steps.

The agent validates tool calls and records non-retryable failures along with the destination, current location and avoided zones. It blocks repeated requests under unchanged conditions and limits repeated attempts when no path exists. This lets the agent respond to a failure without continuously sending the same command to the car.

## Project scope

This portfolio presents university coursework completed with the MuSHR platform and course-provided software. It includes selected demonstrations and results. Course source files, assignment solutions, grading tools and raw mission logs remain private.
