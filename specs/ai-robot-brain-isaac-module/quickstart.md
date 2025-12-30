# Module 3 Quick Start Guide

## Overview

This quick start guide will help you get up and running with Module 3: The AI-Robot Brain (NVIDIA Isaac™). Follow these steps to set up your environment and begin working with perception, localization, and navigation systems.

## Prerequisites

Before starting, ensure you have:

- NVIDIA GPU with CUDA support (RTX 3080 or higher recommended)
- 32GB RAM minimum
- Ubuntu 20.04 or Windows 10/11
- ROS 2 Humble Hawksbill installed
- CUDA 11.8 or higher
- Basic understanding of ROS 2 concepts

## Environment Setup

### 1. Install NVIDIA Isaac Sim

1. Go to the [NVIDIA Developer website](https://developer.nvidia.com/)
2. Download Isaac Sim
3. Extract and run the installer
4. Verify installation by launching Isaac Sim

### 2. Install Isaac ROS Packages

```bash
# Add NVIDIA package repository
wget -O- https://repo.download.nvidia.com/jetson-agx-xavier/jetson-agx-xavier.pub | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-archive-keyring.gpg

# Add the repository
echo "deb [signed-by=/usr/share/keyrings/nvidia-archive-keyring.gpg] https://repo.download.nvidia.com/jetson-agx-xavier/jetson-agx-xavier/ all main" | sudo tee /etc/apt/sources.list.d/nvidia.list

# Update package list
sudo apt update

# Install Isaac ROS common packages
sudo apt install ros-humble-isaac-ros-common
```

### 3. Install Navigation2

```bash
# Install Navigation2 packages
sudo apt install ros-humble-navigation2 ros-humble-nav2-bringup
```

## Basic Perception Setup

### 1. Launch Isaac Sim

```bash
# Launch Isaac Sim
./isaac-sim/python.sh
```

### 2. Set up a Basic Perception Scene

1. Create a new scene in Isaac Sim
2. Add a humanoid robot model
3. Configure RGB and depth cameras
4. Set up lighting conditions

### 3. Run Perception Pipeline

```python
# Example perception pipeline
import omni
from pxr import Gf

# Initialize Isaac Sim
omni.kit.run_app({"headless": False})

# Load scene and robot
world = World(stage_units_in_meters=1.0)
robot = Robot(
    prim_path="/World/Robot",
    name="humanoid_robot",
    usd_path="path/to/humanoid.usd"
)

# Configure perception sensors
camera = Camera(
    prim_path="/World/Robot/camera",
    name="rgb_camera",
    translation=np.array([0.0, 0.0, 0.5])
)

# Run simulation and collect data
for i in range(100):
    world.step(render=True)
    rgb_image = camera.get_rgb()
    # Process perception data

omni.kit.close_app()
```

## Localization Setup

### 1. Configure Isaac ROS Visual SLAM

```bash
# Source ROS 2 environment
source /opt/ros/humble/setup.bash

# Launch Visual SLAM
ros2 launch my_robot_vslam visual_slam.launch.py
```

### 2. Verify Localization

Monitor the localization system using RViz2:

```bash
# Launch RViz2
ros2 run rviz2 rviz2
```

Add the following displays:
- Robot Model
- LaserScan
- Map
- Pose
- Path

## Navigation Setup

### 1. Configure Navigation2

Create a launch file for navigation:

```python
# navigation_launch.py
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='nav2_controller',
            executable='controller_server',
            name='controller_server'
        ),
        Node(
            package='nav2_planner',
            executable='planner_server',
            name='planner_server'
        ),
        # Add other Navigation2 nodes...
    ])
```

### 2. Test Navigation

```bash
# Launch navigation
ros2 launch my_robot_nav navigation_launch.py

# Send a navigation goal
ros2 run nav2_msgs navigation_test --ros-args -p goal:="[2.0, 2.0, 0.0]"
```

## Next Steps

After completing this quick start guide, you should:

1. Complete the detailed chapters on perception, localization, and navigation
2. Practice with the exercises provided in each chapter
3. Experiment with different scenarios and configurations
4. Integrate your own humanoid robot model
5. Optimize the system for your specific use case

## Troubleshooting

### Common Issues

- **Isaac Sim won't launch**: Ensure your GPU supports Isaac Sim and drivers are up to date
- **Localization fails**: Check that your robot has appropriate sensors and the environment has distinctive features
- **Navigation fails**: Verify that costmaps are properly configured and obstacles are detected

For more detailed troubleshooting, refer to the individual chapter documentation.