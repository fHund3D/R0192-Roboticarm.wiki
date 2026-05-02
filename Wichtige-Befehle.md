## 💻 Software-Installation

### Voraussetzungen
* Ubuntu 24.04 LTS
* [ROS 2 Jazzy Jalisco](https://docs.ros.org/en/jazzy/Installation.html)

### Build-Prozess
```bash
# Workspace sourcen
source /opt/ros/jazzy/setup.bash

# Verzeichnis erstellen & Klonen
mkdir -p ~/R0192_ws/src
cd ~/R0192_ws/src
git clone [https://github.com/DEIN_USERNAME/Roboticarm-R0192.git](https://github.com/DEIN_USERNAME/Roboticarm-R0192.git) .

# Abhängigkeiten installieren
cd ..
rosdep install --from-paths src --ignore-src -r -y

# Kompilieren
colcon build --symlink-install
source install/setup.bash
## Verwendung
```

### CAN-Bus einrichten
```bash
sudo ip link set can0 up type can bitrate 500000
candump can0
```

### Roboterstartfrequenz starten
```bash
cd roboticarm_r0192_ws/
source install/setup.bash
ros2 launch r0192_bringup real_robot.launch.py
```

### CAN-Steuerung starten
```bash
ros2 run r0192_can_control can_service_node
```

### Motor-Befehle senden

#### Set Controller Mode
```bash
ros2 service call /send_motor_command r0192_can_control/srv/MotorCommand "{node_id: 1, command_id: 0x00B, control_mode: 3, input_mode: 3}" (3: Position Filtering)
ros2 service call /send_motor_command r0192_can_control/srv/MotorCommand "{node_id: 1, command_id: 0x00B, control_mode: 3, input_mode: 9}" (9: Motion Control (MIT))
```

#### Set Axis State (Motor On: value = 8.0, Motor Idle: value = 1.0)
```bash
ros2 service call /send_motor_command r0192_can_control/srv/MotorCommand "{node_id: 1, command_id: 0x007, axis_requested_state: 8}"
ros2 service call /send_motor_command r0192_can_control/srv/MotorCommand "{node_id: 1, command_id: 0x007, axis_requested_state: 1}"
```

#### Set Input Position (Go to 3.14)
```bash
ros2 service call /send_motor_command r0192_can_control/srv/MotorCommand "{node_id: 1, command_id: 0x00C, value: 3.14, velocity: 1, torque: 1}"
ros2 service call /send_motor_command r0192_can_control/srv/MotorCommand "{node_id: 1, command_id: 0x00C, value: 0.0, velocity: 1, torque: 1}"
```

#### Set Limit
```bash
ros2 service call /send_motor_command r0192_can_control/srv/MotorCommand "{node_id: 1, command_id: 0x00F, vel: 1, current: 1}"
```

#### Listen to Axis 1
```bash
ros2 topic echo /axis1/state
ros2 topic echo /axis1/state --field position (only Position)
```

#### Motion Control (MIT)
```bash
ros2 service call /send_motor_command r0192_can_control/srv/MotorCommand "{node_id: 1, command_id: 0x008, value: 0.5, velocity: 0.0, kp: 10.0, kd: 0.5, torque: 0.0}"
```

### Simulation starten (falls URDF verfügbar)
```bash
ros2 launch r0192_description display.launch.py
```

## Entwicklung

- **Code-Style**: Folge ROS 2 C++ Style Guide
- **Tests**: Verwende `colcon test` für Unit-Tests
- **Linting**: `ament_cpplint` und `ament_cppcheck`

## Beitragen

1. Fork das Repository
2. Erstelle einen Feature-Branch (`git checkout -b feature/AmazingFeature`)
3. Commit deine Änderungen (`git commit -m 'Add some AmazingFeature'`)
4. Push zum Branch (`git push origin feature/AmazingFeature`)
5. Öffne einen Pull Request
