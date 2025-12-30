# VLA Module Quickstart Guide

## Prerequisites

Before starting with the Vision-Language-Action (VLA) module, ensure you have:

- ROS 2 Humble Hawksbill installed
- Python 3.8 or higher
- Git for version control
- Basic familiarity with ROS 2 concepts
- Docker (optional, for containerized deployment)

## Setup Environment

### 1. Clone the Repository
```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Install Dependencies
```bash
# Navigate to the VLA module directory
cd my-website

# Install Node.js dependencies
npm install
# OR
yarn install
```

### 3. Install Python Dependencies
```bash
# Create a virtual environment
python -m venv vla_env
source vla_env/bin/activate  # On Windows: vla_env\Scripts\activate

# Install required packages
pip install rclpy
pip install openai  # or your preferred LLM library
pip install opencv-python
pip install speechrecognition
pip install torch torchvision  # for vision processing
```

### 4. Configure API Keys (if using commercial LLMs)
```bash
# Create a .env file in the project root
echo "OPENAI_API_KEY=your_api_key_here" > .env
```

## Running the Examples

### 1. Start ROS 2 Environment
```bash
# Source ROS 2
source /opt/ros/humble/setup.bash

# Start the ROS 2 daemon
ros2 daemon start
```

### 2. Launch the VLA System
```bash
# In one terminal, start the ROS 2 launch file
ros2 launch vla_module vla_system.launch.py
```

### 3. Run Voice Command Example
```bash
# In another terminal
ros2 run vla_module voice_command_node
```

### 4. Test Vision Processing
```bash
# Launch the vision processing node
ros2 run vla_module vision_processor_node
```

## Basic Usage Examples

### Voice Command Processing
```python
# Example of processing a voice command
import rclpy
from vla_interfaces.msg import VoiceCommand

def send_voice_command():
    rclpy.init()
    node = rclpy.create_node('command_sender')

    publisher = node.create_publisher(VoiceCommand, 'voice_commands', 10)

    # Create and send a voice command
    msg = VoiceCommand()
    msg.text = "Move forward 1 meter"
    msg.confidence = 0.9

    publisher.publish(msg)
    node.destroy_node()
    rclpy.shutdown()
```

### Vision-Guided Action
```python
# Example of vision-guided action execution
from sensor_msgs.msg import Image
from geometry_msgs.msg import Pose

def process_vision_action(image_msg):
    # Process the image to detect objects
    detected_objects = detect_objects(image_msg)

    # Plan actions based on vision input
    action_plan = plan_vision_guided_action(detected_objects)

    return action_plan
```

## Testing Your Setup

### 1. Run Basic Tests
```bash
# Execute unit tests
python -m pytest tests/unit/

# Execute integration tests
python -m pytest tests/integration/
```

### 2. Validate ROS 2 Communication
```bash
# Check active topics
ros2 topic list

# Check active services
ros2 service list

# Echo a topic to verify data flow
ros2 topic echo /vla_commands
```

## Troubleshooting

### Common Issues

1. **ROS 2 Not Found**
   - Ensure ROS 2 is sourced: `source /opt/ros/humble/setup.bash`

2. **Python Package Import Errors**
   - Activate your virtual environment
   - Install missing packages: `pip install <package_name>`

3. **LLM API Connection Issues**
   - Verify API keys are set correctly
   - Check network connectivity
   - Confirm API provider is accessible

### Quick Fixes

- Restart ROS 2 daemon: `ros2 daemon stop && ros2 daemon start`
- Clear build artifacts: `rm -rf build/ install/ log/`
- Update dependencies: `pip install --upgrade -r requirements.txt`

## Next Steps

After completing the quickstart:

1. Explore Chapter 1: Voice-to-Action Interfaces
2. Dive into Chapter 2: Language-Based Cognitive Planning
3. Implement Chapter 3: Vision-Guided Action Execution
4. Complete the integrated exercises
5. Build your own VLA application

## Getting Help

- Check the documentation in the `docs/` directory
- Review the examples in the `examples/` directory
- Join the community forum
- File issues on the project repository