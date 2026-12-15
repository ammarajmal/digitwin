# digitwin: ROS 2 Model of a Five-Storey Shear-Building Specimen

A ROS 2 (Jazzy) package with a URDF/xacro model of the five-storey shear-building specimen used in the laboratory tests of [ros-multicam-displacement-tracking](https://github.com/ammarajmal/ros-multicam-displacement-tracking). Each floor is connected to the one below by a joint, so the model can show measured inter-storey motion in RViz. It is the starting point for a digital twin driven by camera-measured displacement.

![Shear-building model in RViz, floors moved with the joint state publisher](docs/rviz_shear_building.png)

**Status:** early-stage. The kinematic model and visualisation work; streaming live camera displacement into the joints is not implemented yet.

## Contents

| Path | Purpose |
|---|---|
| `urdf/digitwin.urdf.xacro` | Base table and five floors with inter-storey joints |
| `launch/robot_state_publisher.launch.py` | Publishes the model to `/robot_description` and TF |
| `frames/` | TF tree export and screenshots |

## Run

```bash
cd ~/ros2_ws/src && git clone https://github.com/ammarajmal/digitwin.git
cd ~/ros2_ws && colcon build --packages-select digitwin && source install/setup.bash
ros2 launch digitwin robot_state_publisher.launch.py
ros2 run joint_state_publisher_gui joint_state_publisher_gui   # move the floors
rviz2   # add RobotModel (topic /robot_description) and TF
```

## Author

**Ammar Ajmal**, PhD (Chung-Ang University, Seoul), Robotics Perception & Computer Vision Engineer
[LinkedIn](https://www.linkedin.com/in/ammarajmal) · [Google Scholar](https://scholar.google.com/citations?user=x70zFbcAAAAJ) · [GitHub](https://github.com/ammarajmal)
