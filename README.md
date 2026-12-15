# cr_hand_interfaces
[![CI](https://github.com/CuriousRoboticsJP/cr_hand_interfaces/actions/workflows/ci.yml/badge.svg)](https://github.com/CuriousRoboticsJP/cr_hand_interfaces/actions/workflows/ci.yml)

ROS 2 message definitions for the Curious Robotics CR Hand.
Made for ROS 2 Jazzy (Ubuntu 24.04); ROS 2 Humble also builds, and CI checks both.

* `HandCommand`: target position for the palm and each finger, 0.0 to 1.0 of the servo range.
* `HandState`: position of the palm and each finger as `sensor_msgs/JointState`.

To build it together with the servo node, follow the quick start in
[cr_pololu_maestro_servo_node](https://github.com/CuriousRoboticsJP/cr_pololu_maestro_servo_node#quick-start).

## License
Apache License 2.0, see [LICENSE](LICENSE).
