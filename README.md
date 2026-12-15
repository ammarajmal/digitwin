<div align="center">

# shear-building-digital-twin

### A digital twin of a five-storey shear-building test specimen
**SolidWorks → URDF → Gazebo / RViz** · ROS 2 Jazzy

![ROS 2](https://img.shields.io/badge/ROS_2-Jazzy-22314E?style=flat&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-simulation-F58113?style=flat)
![SolidWorks](https://img.shields.io/badge/SolidWorks-CAD-E2231A?style=flat)
![URDF](https://img.shields.io/badge/URDF-xacro-2E3440?style=flat)

</div>

<p align="center">
  <img src="docs/physical_digital_twin.gif" width="560" alt="Physical shear building on the shaking table with camera-tracked floors (left) and its digital twin moving with it (right)">
  <br><sub><b>Physical ↔ digital:</b> the specimen on the shaking table with camera-tracked floors (left) and the digital building following the same motion (right).</sub>
</p>

<table>
<tr>
<td align="center" width="30%"><img src="docs/solidworks_model.png" height="300" alt="SolidWorks model of the five-storey shear building"></td>
<td align="center" width="70%"><img src="docs/real_vs_twin.jpg" height="300" alt="Physical specimen on the shaking table next to its RViz model"></td>
</tr>
<tr>
<td align="center"><sub><b>CAD</b> · SolidWorks model of the specimen</sub></td>
<td align="center"><sub><b>Twin</b> · physical specimen and its RViz model</sub></td>
</tr>
</table>

## Why

My PhD validated a multi-camera vision system that measures the floor displacements of a five-storey shear-building model on a shaking table ([ros-multicam-displacement-tracking](https://github.com/ammarajmal/ros-multicam-displacement-tracking), *IEEE Access* 2026). A digital twin closes the loop between **measurement** and **model**:

- **Before experiments:** test camera placement, marker visibility and the tracking pipeline in simulation, without the shaking table.
- **During experiments:** drive the twin with camera-measured floor displacements, to see the building's motion in 3-D next to the live video.
- **After experiments:** compare measured motion with a model, a step towards model updating and structural health monitoring.

## How it was built

| Step | What I did |
|---|---|
| **CAD** | Modelled the specimen in SolidWorks: base plate, five floor plates with added masses, slender side columns |
| **Export** | Exported each storey as a link (STL meshes, inertias) and each inter-storey connection as a joint |
| **Simulation (ROS 1)** | Gazebo model with five prismatic floor joints, a shaking-table base and a simulated camera sensor, in [`gsim_urdf_pkg`](https://github.com/ammarajmal/ros-multicam-displacement-tracking/tree/noetic-devel/src/gsim_urdf_pkg) |
| **Twin (ROS 2, this repo)** | Lightweight xacro model (table + five floors + inter-storey joints) published with `robot_state_publisher`, visualised in RViz 2 |

```text
 SolidWorks CAD ──► URDF / STL meshes ──► Gazebo (simulation, simulated camera)
                                     └──► RViz 2 twin ◄── floor displacements (camera system, planned)
```

## Status

| | |
|---|---|
| ✅ | SolidWorks model, Gazebo simulation with simulated camera (ROS 1) |
| ✅ | ROS 2 kinematic twin: five storeys, joint per storey, RViz visualisation |
| 🔜 | Stream live floor displacements from the camera system into the joint states |

## Run (ROS 2 Jazzy)

The ROS 2 package inside this repository is named `digitwin`.

```bash
cd ~/ros2_ws/src && git clone https://github.com/ammarajmal/shear-building-digital-twin.git
cd ~/ros2_ws && colcon build --packages-select digitwin && source install/setup.bash

ros2 launch digitwin robot_state_publisher.launch.py
ros2 run joint_state_publisher_gui joint_state_publisher_gui   # move each storey
rviz2                                                           # add RobotModel + TF
```

## Repository layout

| Path | Contents |
|---|---|
| `urdf/digitwin.urdf.xacro` | Table and five floors with inter-storey joints (`table_to_firstFloor` … `fourthFloor_to_fifthFloor`) |
| `launch/robot_state_publisher.launch.py` | Processes the xacro and publishes `/robot_description` and TF |
| `frames/` | TF tree export and RViz screenshots |
| `docs/` | Figures used in this README |

---

**Ammar Ajmal**, PhD · Robotics Perception & Computer Vision Engineer
[LinkedIn](https://www.linkedin.com/in/ammarajmal) · [Google Scholar](https://scholar.google.com/citations?user=x70zFbcAAAAJ) · [GitHub](https://github.com/ammarajmal)
