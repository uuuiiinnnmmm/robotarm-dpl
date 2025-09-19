---

# UR5e-Deep-Grasping: 基于ROS 2和深度学习的智能抓取系统

**UR5e-Deep-Grasping** 是一个基于 **ROS 2 Humble** 和 **MoveIt2** 开发的、集成了深度学习视觉感知的智能抓取系统。本项目旨在实现 **UR5e 机械臂**在非结构化环境中，对目标物体进行自主识别、最优抓取点生成、动态路径规划与精准抓取。

---

## 🚀 项目特性

- **🧠 深度学习赋能**：集成先进的抓取检测模型（如 GG-CNN, GraspNet），从RGB-D数据中实时预测高质量的6D抓取姿态，告别手动示教或简单模板匹配。
- **🤖 ROS 2 & MoveIt2 核心**：完全基于现代机器人操作系统 ROS 2 Humble 构建，利用 MoveIt2 强大的运动规划、碰撞检测和运动学求解能力。
- **🖐️ 精准硬件控制**：深度集成 **UR5e 机械臂** 和 **Robotiq 2F-85** 自适应手爪，通过 `ros2_control` 实现仿真与真实硬件的无缝切换。
- **👁️ 3D视觉感知**：支持 **Intel RealSense** 等主流深度相机，结合 **OctoMap** 动态三维环境建图，实现对障碍物的实时感知与规避。
- **📦 模块化与可扩展**：项目采用模块化设计，将硬件驱动、机器人模型、感知算法、运动规划和应用逻辑解耦，方便移植到不同机器人平台或替换核心算法。
- **🛠️ 仿真驱动开发**：提供与真实环境高度一致的 **Gazebo** 仿真平台，支持在没有物理硬件的情况下完成大部分算法的开发与测试。

---

## ✨ 系统架构

1.  **感知 (Perception)**：**深度相机 (RealSense)** 节点发布RGB图像与点云数据。
2.  **决策 (Decision)**：**深度学习抓取节点 (Grasp Detector)** 订阅视觉数据，运行神经网络推理，计算出场景中最佳的抓取姿态，并通过ROS 2服务提供给上层应用。
3.  **规划 (Planning)**：**主控制节点 (Main Controller)** 获取抓取姿态后，进行必要的**TF坐标变换**，然后调用 **MoveIt2** 服务，请求一条从当前状态到目标抓取位置的无碰撞轨迹。规划过程中会考虑由 **OctoMap** 生成的实时环境地图。
4.  **执行 (Execution)**：MoveIt2 将规划成功的轨迹发送给 **`ros2_control`** 控制器，驱动 **Gazebo** 中的仿真机械臂或**真实UR5e机械臂**完成动作。手爪的开合也由相应的控制器执行。

---

## 🛠️ 技术栈

| 类别 | 技术 | 版本/说明 |
| :--- | :--- | :--- |
| **机器人系统** | ROS 2 | Humble Hawksbill |
| **运动规划** | MoveIt2 | - |
| **物理仿真** | Gazebo | Fortress (Ignition) 或 Classic |
| **硬件控制** | ros2_control | - |
| **机械臂** | Universal Robots UR5e | `ur_robot_driver` |
| **手爪** | Robotiq 2F-85 Gripper | - |
| **3D视觉** | Intel RealSense | `realsense-ros` |
| **环境建图** | OctoMap | `octomap_server` |
| **深度学习框架**| PyTorch / TensorFlow | - |

---

## 📦 功能包说明

| 功能包 | 描述 |
| :--- | :--- |
| **`ur_robot_driver`** | 通用UR机器人驱动包，连接真实与仿真硬件。 |
| **`ur5e_gripper_description`** | 包含UR5e与Robotiq手爪组合后的URDF/XACRO模型文件。 |
| **`ur5e_gripper_moveit_config`**| 完整机器人的MoveIt2配置包，包含SRDF、运动学、OMPL规划器等配置。 |
| **`grasp_detector`** | **[核心]** 深度学习抓取检测节点，负责运行模型并发布抓取姿态。 |
| **`ur5e_gripper_control`** | 包含`ros2_control`的控制器配置(YAML)和用于启动仿真的Launch文件。 |
| **`main_control`** | **[核心]** 应用层主控节点，负责串联感知、决策、规划和执行的整个业务逻辑。 |
| **`sim_assets`** | 存放仿真环境中使用的额外模型，如桌子、待抓取物体等。 |

---

## 🏁 快速开始

### 1. 环境配置

```bash
sudo apt install ros-humble-moveit ros-humble-gazebo-* ros-humble-ros2-control
```
### 2. 构建工作空间

```bash
mkdir -p ~/ur5e_ws/src
cd ~/ur5e_ws
```

# 克隆本项目及相关依赖
```bash
git clone https://github.com/YourUsername/UR5e-Deep-Grasping.git src/UR5e-Deep-Grasping
```
# 使用 vcs 工具导入所有依赖
```bash
vcs import src < src/UR5e-Deep-Grasping/dependencies.repos
```
# 安装ROS依赖
```
rosdep install --from-paths src --ignore-src -r -y
```
# 编译
```
colcon build --symlink-install
```

### 3. 运行仿真环境

在一个终端中启动完整的Gazebo仿真和MoveIt2规划环境：
```bash
source ~/ur5e_ws/install/setup.bash
ros2 launch ur5e_gripper_control ur5e_sim_with_moveit.launch.py
```

### 4. 运行智能抓取应用

在另一个终端中启动感知和决策节点：
```bash
source ~/ur5e_ws/install/setup.bash
ros2 launch main_control start_grasping.launch.py
```

现在，你应该可以在RViz2中看到相机视野、点云、OctoMap以及机械臂规划的轨迹。系统会自动识别物体并执行抓取。

---

## 许可协议

本项目基于 [MIT License](LICENSE) 开源。

---

## 致谢

- [Universal_Robots_ROS2_Driver](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver)
- [MoveIt 2](https://moveit.ros.org/)

---
