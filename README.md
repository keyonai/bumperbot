# Bumperbot: ROS 2 Differential-Drive Mobile Robot (C++)

A real differential-drive robot built in ROS 2 Jazzy with C++ nodes, simulated in Gazebo Harmonic and running on a Raspberry Pi with an Arduino motor/encoder interface. The project grows over time to add odometry, Kalman-filter sensor fusion, LiDAR mapping and localization (SLAM), autonomous navigation (Nav2), and camera-based perception.

**Status:** In progress

## Capabilities

- [ ] Robot model (URDF/Xacro) in Gazebo & RViz
- [ ] Differential-drive kinematics (C++)
- [ ] Wheel odometry (C++)
- [ ] Kalman-filter sensor fusion, wheel odometry + IMU (C++)
- [ ] Real hardware: Raspberry Pi + Arduino, encoders, MPU6050 IMU
- [ ] LiDAR mapping & localization (SLAM)
- [ ] Autonomous navigation (Nav2)
- [ ] Camera perception & visual odometry

## Hardware

| Part | Details |
| --- | --- |
| Main computer | Raspberry Pi |
| Microcontroller | Arduino Nano |
| Motors | 2× JGA25-371 12V 200 RPM encoder motors with 65 mm wheels |
| IMU | MPU6050 |
| Motor driver | L298N |
| Voltage regulator | LM2596 buck converter |
| Battery | 3S LiPo |
| LiDAR | RPLidar A1 (planned) |
| Chassis | 3D-printed |

## Repository Structure

```text
bumperbot_robot_ws/
├── src/
│   ├── bumperbot_description/    # URDF/Xacro model, meshes, Gazebo and RViz launch files
│   │   ├── urdf/
│   │   ├── meshes/
│   │   ├── launch/
│   │   └── rviz/
│   ├── bumperbot_controller/     # Kinematics, odometry, ros2_control config
│   │   ├── src/
│   │   ├── include/bumperbot_controller/
│   │   └── config/
│   ├── bumperbot_localization/   # Kalman filter / sensor fusion
│   │   ├── src/
│   │   ├── include/bumperbot_localization/
│   │   └── config/
│   └── bumperbot_bringup/        # Launch files that start the whole system
│       └── launch/
├── bumperbot_firmware/           # Arduino firmware (not a ROS package)
├── images/                       # Screenshots and GIFs
├── LICENSE
└── README.md
```

## Build & Run

```bash
cd ~/bumperbot_robot_ws
colcon build
source install/setup.bash
```

## Related

Python learning versions of each topic are in my ros2-odometry-control repo.

## Acknowledgments

Robot design and portions of the code are adapted from AntoBrandi's Bumperbot (Apache License 2.0).
