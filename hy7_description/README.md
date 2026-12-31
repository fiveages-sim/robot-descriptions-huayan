# HY7 Description

This package provides HY7 robot models and OCS2 settings for
single-arm and dual-arm configurations.

## 1. Build

```bash
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --packages-up-to hy7_description --symlink-install
source install/setup.bash
```

## 2. Visualize the robot

### 2.1 Full Robot

```bash
ros2 launch robot_common_launch manipulator.launch.py robot:=hy7
```

The default configuration is dual-arm (`type:=dual`), with a stand and bare end flanges.
No grippers are included.

### 2.2 Components

- Left arm

```bash
ros2 launch robot_common_launch manipulator.launch.py robot:=hy7 type:=left
```

- Right arm

```bash
ros2 launch robot_common_launch manipulator.launch.py robot:=hy7 type:=right
```

## 3. OCS2 Demo

Close the visualization instance before starting control.

### 3.1 Official OCS2 Mobile Manipulator Demo

- Dual-arm

```bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=hy7
```

- Single arm left (use `type:=right` for the right arm)

```bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=hy7 type:=left task_file:=single
```

### 3.2 OCS2 Arm Controller Demo

- Mock Components

```bash
ros2 launch ocs2_arm_controller demo.launch.py robot:=hy7 hardware:=mock_components
```

- Mock Components, left arm (use `type:=right` for the right arm)

```bash
ros2 launch ocs2_arm_controller demo.launch.py robot:=hy7 type:=left variant:=single hardware:=mock_components
```

- Isaac Sim

```bash
ros2 launch ocs2_arm_controller demo.launch.py robot:=hy7 hardware:=isaac enable_gripper:=false
```

- Real Hardware

**By default, the driver enables both arms and starts ServoJ, even in
single-arm mode.** Real-hardware checks have covered ServoJ and optional
impedance startup, but not every load or Cartesian motion. Online self-collision
checking is disabled. Verify the robot model, controller IP and motion limits.
Use exclusive access. Keep both arms stationary, clear the workspace and have
an operator ready at the emergency stop.

```bash
ros2 launch ocs2_arm_controller demo.launch.py \
  robot:=hy7 type:=dual hardware:=real \
  hardware_device_ip:=192.168.0.10
```

`hardware:=real` loads `huayan_ros2_control/HuayanHardware`.
Set `hardware_device_ip` to the controller IP. For single-arm control, append
`type:=left variant:=single` or `type:=right variant:=single`.
See [robot.xacro](xacro/ros2_control/robot.xacro) for hardware defaults.
Optional joint or Cartesian impedance control is selected with
`hardware_arm_ctrl_mode:=JOINT_IMPEDANCE` or `hardware_arm_ctrl_mode:=CART_IMPEDANCE` and
the related gain arguments;
see the `huayan_ros2_control` package README for defaults and constraints.

Confirm HOLD and fresh feedback before sending a target. Stop with Ctrl+C in
the launch terminal and verify that both arms are stationary and disabled.
