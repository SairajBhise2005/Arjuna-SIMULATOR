# 🤖 Arjuna Robot Simulator

A Gazebo simulator for the **Arjuna AMR** (autonomous mobile robot) that runs in Docker. It is the test environment for **ARJUNA**, a project that distills a 421M-parameter model into an 11M-parameter student that runs on a Jetson Nano. Robot code written here runs **unchanged on the real robot**, because the simulator publishes the same ROS topics, sensors, and robot dimensions as the hardware.

![ROS](https://img.shields.io/badge/ROS_Melodic-22314E?style=flat-square&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-F58113?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Why it exists

Testing on a physical robot is slow and risky. This simulator lets you develop and test robot behaviour in a browser, on any machine or an EC2 instance. To move to the real Jetson Nano, you only change `ROS_MASTER_URI`.

### ARJUNA project results (on the real robot)
| Metric | Result |
|---|---|
| Model size | 421M (teacher) → **11M BERT-mini** (student) |
| Time per decision on Jetson Nano (TensorRT) | **6.2 ms** |
| Skill accuracy | **98.65%** |
| Unsafe decisions in 152 danger scenes | **0** |
| Stopping distance when the model was deliberately wrong | **0.34 m** |

## What's simulated

| Component | Real robot | Simulator |
|---|---|---|
| Drive | Quad motors, differential drive | Gazebo diff-drive plugin |
| LiDAR | RPLidar C1M1, 360°, 0.15–12 m, 10 Hz | Ray sensor, same parameters |
| Camera | OAK-D Lite (RGB + stereo depth) | RGB + depth plugin |
| IMU | BNO055 | Gazebo IMU plugin |
| Encoders | Optical, 4095 ticks/rev | Bridge that converts joint states to encoder ticks |

The simulator publishes the same topics as the real robot: `/cmd_vel`, `/scan`, `/odom`, `/frames`, `/oak/depth_value`, `/oak/depth/points`, `/imu/data`, `/left_ticks`, `/right_ticks`.

## Quick start

```bash
cd arjuna_sim/arjuna_sim
docker compose build      # first build ~10–15 min
docker compose up
# open http://localhost:6080/vnc.html  (or http://<EC2_IP>:6080/vnc.html)
```

Run your own code inside the container. The `my_robot_code/` folder is shared with the container, so edits take effect without rebuilding:

```bash
docker exec -it arjuna_sim bash
source /catkin_ws/devel/setup.bash
python3 /catkin_ws/src/my_robot_code/obstacle_avoidance.py
```

## Repository layout

```
arjuna_sim/arjuna_sim/
├── docker/              # Ubuntu 18 + ROS Melodic + Gazebo + noVNC
├── robot_description/   # URDF/xacro model with all sensor plugins
├── ros_packages/        # launch file, world, encoder & depth bridges, RViz config
├── my_robot_code/       # your nodes (shared with the container)
└── docker-compose.yml
```

📖 **Full setup guide, EC2 instructions, and troubleshooting:** [`arjuna_sim/arjuna_sim/README.md`](arjuna_sim/arjuna_sim/README.md)

## Related
- [Arjuna-Demo-WS](https://github.com/SairajBhise2005/Arjuna-Demo-WS): ROS 2 camera workspace for the OAK-D Lite

---
Built by [Sairaj Bhise](https://github.com/SairajBhise2005) · [LinkedIn](https://www.linkedin.com/in/sairaj-bhise/)
