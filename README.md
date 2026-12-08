# Autonav Competition Stack for STEVE Bot

This is the official repository for the **Autonav Competition Stack** for **STEVE Bot**, developed by **Project Manas** from **Manipal Institute of Technology**. This stack was successfully deployed for the **Intelligent Ground Vehicle Competition (IGVC) 2025**.

The legacy competition stack under `src/` is built on **Ubuntu 20.04** and
**ROS Noetic**. A ROS 2 Jazzy port of the sparse Bayesian mapper and its
simulation path is available under [`ros2_ws/`](ros2_ws/).

## ROS 2 Jazzy mapper port

The ROS 2 port contains the sparse occupancy-grid core, the image-mask filter,
timestamped cloud-to-odometry transformation, and a Gazebo Harmonic simulation
path derived from the original IGVC course and robot. It is intentionally
scoped to the mapping pipeline; Nav2, real-robot drivers, GPS goals, and the
rest of the ROS 1 competition stack have not yet been ported.

The port source is in:

- [`ros2_ws/src/sparse_mapper/`](ros2_ws/src/sparse_mapper/) — mapper core,
  ROS 2 nodes, mask filter, and launch files.
- [`ros2_ws/src/igvc_sim_jazzy/`](ros2_ws/src/igvc_sim_jazzy/) — Harmonic
  asset generator, bridge, and simulator launch.
- [`ros2_ws/scripts/`](ros2_ws/scripts/) — build, launch, static, and live
  simulation checks.

Run the ROS-independent static checks:

```bash
bash ros2_ws/scripts/test_static.sh
```

On Ubuntu 24.04 with ROS 2 Jazzy and Gazebo Harmonic, launch the simulator and
mapper with:

```bash
IGVC_VENV=ros2_ws/.venv bash ros2_ws/scripts/run_sim.sh
```

Then verify the live ROS/Gazebo topic contract from another terminal:

```bash
bash ros2_ws/scripts/check_sim.sh
```

See [`ros2_ws/README.md`](ros2_ws/README.md) for dependencies, virtual
environment setup, renderer details, and diagnostics.

---

## Overview

### Bot and Pipeline Overview

Below images are of the bot **STEVE** and the stack pipeline:

## ![STEVE Bot](images/steve.jpg)

## ![Stack Pipeline](images/pipeline.png)

## Sensors

The stack integrates a variety of advanced sensors for navigation and mapping:

1. **ZED2i Camera**:
   - Used for lane detection and obstacle identification.
2. **Ouster OS1 LIDAR**:
   - Provides 3D point cloud data for obstacle detection and provide odometry.
3. **GPS (WIT)**:
   - Supplies GPS waypoints for global navigation.
4. **IMU (CUAV)**:
   - Provides orientation and motion data for smooth navigation.

---

## Package Documentation

Each package in the stack has detailed documentation within its respective folder.

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone git@github.com:asmit-mit/autonav-ws.git --recurisve
   ```
2. Navigate build and source:
   ```bash
   cd autonav-ws
   catkin_make
   source devel/setup.bash
   ```
3. Launch the stack:
   ```bash
   roslaunch launcher sb.launch
   ```
4. Launch goal calculator node:
   ```bash
   roslaunch launcher goal_calculator.launch
   ```

## To Launch the Simulation

1. Launch the stack:
   ```bash
   roslaunch launcher sb_sim.launch
   ```
2. Launch goal calculator node:
   ```bash
   roslaunch launcher goal_calculator_sim.launch
   ```
