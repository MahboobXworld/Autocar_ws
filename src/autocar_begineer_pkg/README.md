# Autocar Beginner Package

`autocar_begineer_pkg` is a ROS package for a custom four-wheel robot model, RViz visualization, and a Python-based motor controller.

## Project Overview

This package includes:

- `urdf/car.xacro` — robot description for a four-wheel autocar
- `launch/display.launch` — launch file for RViz, map server, and wheel controller
- `rviz/full_stack.rviz` — RViz visualization configuration
- `mapping/map/map01.pgm` and `mapping/map/map01.yaml` — sample 2D map
- `control/controller.py` — Python wheel controller and odometry TF broadcaster

## Requirements

- ROS 1 (Noetic or compatible distribution)
- `catkin` build tool
- ROS packages:
  - `rospy`
  - `std_msgs`
  - `sensor_msgs`
  - `geometry_msgs`
  - `tf`
  - `tf2_ros`
  - `robot_state_publisher`
  - `joint_state_publisher`
  - `rviz`
  - `map_server`
  - `xacro`

## Build Instructions

1. Place this package inside your `src/` directory of a Catkin workspace.
2. Build the workspace:

```bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

3. Launch the package:

```bash
roslaunch autocar_begineer_pkg display.launch
```

## Usage

The launch file starts:

- the robot URDF using Xacro
- `robot_state_publisher`
- `joint_state_publisher`
- RViz visualization
- `control/controller.py`
- `map_server` with the sample 2D map
- a static transform from `map` to `odom`

To control the robot, publish a `geometry_msgs/Twist` message to `/cmd_vel`:

```bash
rostopic pub /cmd_vel geometry_msgs/Twist '{linear: {x: 0.2, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.2}}' -r 10
```

## Topics

- `/cmd_vel` (`geometry_msgs/Twist`) — velocity commands for the wheel controller
- `/joint_states` (`sensor_msgs/JointState`) — wheel joint positions and velocities

## Notes

- This package is designed for visualization and robot control in ROS, not Gazebo simulation.
- The controller node publishes wheel joint states and the `odom -> base_link` transform.
- Customize `control/controller.py` to integrate your own autonomous drive logic.

## License

This project is licensed under the MIT License. See `LICENSE` for details.

```
