# LiDAR SLAM Mecanum Rover

A four-wheel mecanum rover that builds and saves LiDAR occupancy-grid maps and tracks its own pose while driving. Motor control runs on an RP2040; a Raspberry Pi 5 handles ROS 2 perception and SLAM.

**Project by Vraj Patel · July to August 2026** · [Project write-up and browser demo](https://originalgoodusername.github.io/projects/lidar-rover/)

<!-- Hero photo reserved for a side view of the rover strafing. -->

## Features

- Saves an occupancy-grid map of a real environment using an RPLIDAR C1 and `slam_toolbox`.
- Tracks the rover's position and orientation on the map while it drives.
- Drives forward, strafes sideways and rotates in place under manual control.
- Splits time-critical motor control (RP2040) from mapping (Raspberry Pi 5), joined by a serial micro-ROS bridge.

## Hardware

| Component | Role |
|---|---|
| Raspberry Pi 5 | High-level ROS 2 computation and SLAM |
| Raspberry Pi Pico (RP2040) | Motor control and wheel encoder decoding |
| RPLIDAR C1 | 360-degree LiDAR scans for mapping <!-- I-07 --> |
| BNO055 9-DOF IMU | Inertial data for localization |
| Four encoder motors with mecanum wheels | Omnidirectional drivetrain |

## Architecture

```mermaid
flowchart LR
    L[RPLIDAR C1] --> P[Raspberry Pi 5: ROS 2 and slam_toolbox]
    I[9-DOF IMU] --> F[Encoder/IMU odometry fusion]
    E[Four wheel encoders] --> R[RP2040: motor control and quadrature decoding]
    R --> F
    F --> P
    P <-->|Serial micro-ROS bridge| R
    R --> M[Four mecanum wheel motors]
    P --> O[Saved occupancy-grid map and live pose]
```

The diagram shows functional data flow. It is not a wiring diagram and does not say which processor hosts each fusion component.

- **RP2040:** mecanum drive firmware plus interrupt-driven quadrature decoding for all four wheel encoders.
- **micro-ROS:** the micro-ROS agent on the Pi makes the RP2040 appear as a ROS 2 node, so wheel commands and encoder data travel as ordinary topics. <!-- I-03 -->
- **Raspberry Pi 5:** ROS 2 with `slam_toolbox`, fed by LiDAR scans and odometry from the encoders and the IMU.

## My contribution

- Split time-critical motor control from perception and SLAM across the RP2040 and Raspberry Pi 5.
- Wrote the mecanum drive firmware and interrupt-driven quadrature decoding for four wheel encoders.
- Integrated the two processors over a serial micro-ROS bridge.
- Integrated encoder odometry and a 9-DOF IMU for localization.
- Brought up the drive hardware, then tested mapping, live localization and omnidirectional teleoperation.

ROS 2, micro-ROS and `slam_toolbox` provide the middleware and SLAM software. My work is the rover firmware, hardware integration and system configuration; I did not author those upstream packages.

## Setup and build

The RP2040 firmware, ROS 2 workspace and launch files have not been uploaded yet, so there is nothing to build from this repository today. Once they are added, this section will list the Pico build steps, the micro-ROS agent command and the ROS 2 launch files.

## Testing

My observations from the completed build:

| Check | Observed result |
|---|---|
| Wheel bring-up | Correct spin direction and encoder counts on all four motors; motor mapping checked before driving |
| Mecanum teleoperation | Forward motion, strafing and rotation under manual command |
| SLAM mapping | RPLIDAR C1 and `slam_toolbox` generated and saved an occupancy-grid map of a real environment |
| Localization while driving | Rover pose tracked live on the map during motion |

The demonstrated driving mode was teleoperation. These results do not establish autonomous navigation, localization accuracy, mapping error, repeatability or worst-case motor-control latency.

## Status

- Documentation and test summary only. The RP2040 firmware, ROS workspace, configuration files, saved map and media are not uploaded yet.
- There is no runnable release here yet.
- Planned evidence: an overall rover photo, a saved-map screenshot and a short video of forward motion, strafing, rotation and live localization.
