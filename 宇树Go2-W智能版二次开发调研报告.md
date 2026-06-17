# 宇树 Go2-W（智能版）四足轮式机器人二次开发调研报告

---

## 一、产品概况

**产品名称**：宇树 Go2-W（Unitree Go2-W，"Driving All Terrain"）  
**公司**：杭州宇树科技股份有限公司（Unitree Robotics）  
**官网**：https://www.unitree.com  
**产品页**：https://www.unitree.com/go2-w  
**文档中心**：https://support.unitree.com/main/en

> Go2-W 是宇树 Go2 系列四足机器人的轮式变体，搭载轮毂电机与 7 寸充气轮胎，定位为全地形移动平台。Go2 本体有 AIR/PRO/X/EDU 四个版本，Go2-W 为独立产品线，内置二次开发支持。

### Go2 系列版本对比

| 版本 | Go2 AIR | Go2 PRO | Go2 X | Go2 EDU | **Go2-W** |
|------|---------|---------|-------|---------|-----------|
| 价格 | $1,600 | $2,800 | $4,500 | 联系销售 | 联系销售 |
| 算力 | / | 8核 CPU | 8核 CPU | 8核 CPU | **8核 CPU** |
| 可选算力模组 | / | / | / | Orin 等 | **Orin NX 等** |
| 深度相机 | / | / | / | ● | / |
| 充电桩兼容 | / | / | ● | ● | / |
| 足端力传感器 | / | / | / | ● | / |
| **二次开发** | **不支持** | **不支持** | **部分支持** | **完全支持** | **支持** |
| 保修 | 6个月 | 12个月 | 12个月 | 12个月 | **12个月** |

### Go2-W 核心参数

| 参数 | 值 |
|------|-----|
| 站立尺寸 | 70 × 43 × 50 cm |
| 重量（含电池） | 约 18 kg |
| 电压 | 33.6V |
| 负载 | ≈8 kg（最大 ~12 kg） |
| 速度 | 0 ~ 2.5 m/s |
| 最大越障高度 | < 70 cm |
| 最大爬坡角度 | 35° |
| 关节电机 | 16 个铝合金膝关节电机 |
| 最大关节扭矩 | 约 45 N·m |
| 轮胎 | 7 寸充气轮胎 |
| 传感器 | 超广角 3D LiDAR + 高清广角相机 |
| 通信 | WiFi6 + 4G + 蓝牙 5.2 |
| 电池 | 15000mAh（长续航），1.5 ~ 3h |
| 充电器 | 快充 33.6V 9A |
| 语音功能 | 支持 |
| 智能 OTA | 支持 |
| APP 支持 | 支持 |

---

## 二、是否支持二次开发

**支持。** Go2-W 产品页明确标注"二次开发：●"（支持），并提示"请阅读二次开发手册"。

Go2 系列的二次开发支持取决于版本：
- AIR / PRO：不支持
- X：部分支持
- EDU：完全支持
- **Go2-W 智能版：支持**

Go2-W 还支持扩展算力模组（如 NVIDIA Orin NX），为感知、AI 等高级算法部署提供硬件基础。

---

## 三、如何进行二次开发

### 3.1 开发方式概览

Go2-W 完全兼容宇树统一的 SDK 生态，提供**三种层次的开发路径**：

#### 路径 1：SDK2 高层开发（推荐入门）

使用 `unitree_sdk2`（C++，1.2k stars）或 `unitree_sdk2_python`（Python 绑定）进行运动控制和应用开发。

- 基于 Cyclone DDS 通信
- 提供高层运动接口（Sport Mode）和底层关节接口
- 支持 Go2/B2/H1/G1/H2/R1/A2 全系列

#### 路径 2：ROS2 开发（推荐学术科研）

使用 `unitree_ros2`（733 stars）直接在 ROS2 生态中控制机器人。

- 无需封装 SDK 接口，直接通过 ROS2 topic 通信
- 支持 ROS2 Foxy（Ubuntu 20.04）和 Humble（Ubuntu 22.04，推荐）
- 与 unitree_sdk2 接口一致
- 支持 RViz2 可视化 LiDAR 等传感器数据

#### 路径 3：强化学习训练与部署

使用宇树 RL 训练框架进行自主运动策略训练：

| 平台 | 仓库 | Stars |
|------|------|-------|
| **Isaac Gym** | `unitree_rl_gym` | 3.4k |
| **Isaac Lab** | `unitree_rl_lab` | 1.1k |
| **MuJoCo** | `unitree_rl_mjlab` + `unitree_mujoco` | — |

### 3.2 控制层次

Go2-W 提供**两层控制接口**：

#### 高层运动控制（Sport Mode）

- 通过 ROS2 topic `/api/sport/request` 发送运动请求
- 支持：姿态控制、速度控制、步态切换、舞蹈动作等
- 示例：`go2_sport_client`、`go2_stand_example`

#### 底层关节控制（Low-Level）

- 通过 ROS2 topic `/lowcmd` 发送关节指令
- 支持：力矩控制、位置控制、速度控制
- 可获取 20 个电机的状态数据（角度、速度、加速度、估计力矩等）
- 示例：`low_level_ctrl`、`read_low_state`

### 3.3 连接方式

1. 使用**以太网线**连接开发主机与机器人
2. 将主机 IP 设置为 `192.168.123.99`，子网掩码 `255.255.255.0`
3. 机器人通过 Cyclone DDS 与主机通信
4. 也可通过 WiFi6 无线连接

### 3.4 开发流程

```
环境配置 → 连接机器人 → 验证通信(ros2 topic list) → 运行示例 → 自主开发
```

---

## 四、官方开发文档与开源项目

### 4.1 官方文档资源

| 资源 | 地址 |
|------|------|
| **文档中心** | https://support.unitree.com/main/en |
| **开发者文档** | https://support.unitree.com/home/en/developer |
| **运动服务文档** | https://support.unitree.com/home/en/developer/sports_services |
| **基础服务文档** | https://support.unitree.com/home/en/developer/Basic_services |
| **遥控器状态文档** | https://support.unitree.com/home/en/developer/Get_remote_control_status |
| **开源页面** | https://www.unitree.com/opensource |

### 4.2 核心开源仓库

#### SDK 层

| 仓库 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) | 1.2k | C++ | **主 SDK**，支持 Go2/B2/H1/G1/H2/R1/A2 |
| [unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) | — | Python | SDK2 的 Python 绑定 |

#### ROS 层

| 仓库 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [unitree_ros2](https://github.com/unitreerobotics/unitree_ros2) | 733 | C++ | **Go2/B2/H1 ROS2 支持**，直接 ROS2 topic 通信 |
| [unitree_ros](https://github.com/unitreerobotics/unitree_ros) | 1.4k | C++ | ROS1 仿真包，含 Go2/Go2-W URDF 模型 |

#### 仿真与 RL

| 仓库 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [unitree_rl_gym](https://github.com/unitreerobotics/unitree_rl_gym) | 3.4k | Python | Isaac Gym RL 训练框架（支持 Go2） |
| [unitree_rl_lab](https://github.com/unitreerobotics/unitree_rl_lab) | 1.1k | Python | IsaacLab RL 实现（支持 Go2 Velocity 任务） |
| [unitree_rl_mjlab](https://github.com/unitreerobotics/unitree_rl_mjlab) | — | Python | MuJoCo RL 实现 |
| [unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco) | — | C++/Python | MuJoCo Sim-to-Real |
| [unitree_model](https://github.com/unitreerobotics/unitree_model) | — | — | USD 机器人模型 |

#### 应用与工具

| 仓库 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [unitree-app-templates](https://github.com/unitreerobotics/unitree-app-templates) | — | — | 应用开发模板 |
| [teleimager](https://github.com/unitreerobotics/teleimager) | — | — | 多相机视频流发布 |

### 4.3 Go2-W URDF 模型

宇树在 `unitree_ros` 仓库中提供了 Go2-W 的 URDF 模型文件：

- **go2w_description**：https://github.com/unitreerobotics/unitree_ros/tree/master/robots/go2w_description

可用于 Gazebo、MuJoCo、Isaac Sim 等仿真平台。

---

## 五、开发语言

| 语言 | 用途 | 说明 |
|------|------|------|
| **C++** | SDK 核心（`unitree_sdk2` 99.2%）、ROS2 节点（98.7%）、底层控制 | 主力语言 |
| **Python** | RL 训练/部署、SDK2 Python 绑定、数据脚本 | 强化学习与 AI 应用 |
| **CMake** | 构建系统 | — |
| **Shell** | 环境配置脚本 | — |

> Go2-W 开发以 **C++** 为主（SDK 和 ROS2 核心），**Python** 为辅（RL 训练和快速原型）。

---

## 六、开发软件与环境配置

### 6.1 推荐 IDE

- **VSCode**（推荐，`unitree_sdk2` 和 `unitree_ros2` 均提供 `.devcontainer` 配置，支持 GitHub Codespaces 一键开发环境）
- 任何支持 C++/Python/CMake 的 IDE（CLion、PyCharm 等）

### 6.2 SDK2 原生开发环境

| 组件 | 版本/要求 |
|------|-----------|
| 操作系统 | **Ubuntu 20.04 LTS** |
| CPU 架构 | x86_64 / aarch64 |
| GCC | 9.4.0 |
| CMake | >= 3.10 |

```bash
sudo apt-get update
sudo apt-get install -y cmake g++ build-essential libyaml-cpp-dev libeigen3-dev libboost-all-dev libspdlog-dev libfmt-dev

# 编译 SDK2
git clone https://github.com/unitreerobotics/unitree_sdk2
cd unitree_sdk2 && mkdir build && cd build
cmake .. && make -j$(nproc)
sudo make install
```

### 6.3 ROS2 开发环境（推荐）

| 组件 | Foxy 方案 | Humble 方案（推荐） |
|------|-----------|---------------------|
| 操作系统 | Ubuntu 20.04 | **Ubuntu 22.04** |
| ROS2 | Foxy | **Humble** |
| DDS | Cyclone DDS 0.10.2 | Cyclone DDS（内置） |

**依赖安装（Humble）**：

```bash
sudo apt install ros-humble-rmw-cyclonedds-cpp
sudo apt install ros-humble-rosidl-generator-dds-idl
sudo apt install libyaml-cpp-dev
```

**克隆并编译 ROS2 工作空间**：

```bash
git clone https://github.com/unitreerobotics/unitree_ros2
cd unitree_ros2

# 配置网络（setup.sh），修改网络接口名为实际接口
# 例如: enp3s0

source setup.sh
cd cyclonedds_ws
colcon build
```

**编译并运行示例**：

```bash
cd ~/unitree_ros2/example
colcon build
source ~/unitree_ros2/setup.sh

# 查看机器人话题
ros2 topic list

# 读取运动状态
./install/unitree_ros2_example/bin/read_motion_state

# 运动控制示例
./install/unitree_ros2_example/bin/sport_mode_ctrl

# Go2 站立示例
./install/unitree_ros2_example/bin/go2_stand_example
```

### 6.4 网络配置

连接 Go2-W 的步骤：

1. 用以太网线连接机器人到主机
2. 设置主机 IP：`192.168.123.99`，掩码 `255.255.255.0`
3. 在 `setup.sh` 中指定正确的网络接口名（如 `enp3s0`）
4. 加载环境：`source ~/unitree_ros2/setup.sh`
5. 验证通信：`ros2 topic list`

### 6.5 RL 训练环境（需 GPU）

| 组件 | 要求 |
|------|------|
| NVIDIA GPU | RTX 3060 及以上 |
| Isaac Gym | Preview 4 |
| Isaac Lab | 4.0+ |
| Python | 3.8 / 3.10 |
| PyTorch | 2.x |
| CUDA | 11.x / 12.x |

```bash
# Isaac Gym RL 训练
git clone https://github.com/unitreerobotics/unitree_rl_gym
cd unitree_rl_gym
pip install -r requirements.txt
# 按 README 运行 Go2 训练任务
```

### 6.6 Docker 开发环境

两个仓库均提供 Docker 支持：
- `.devcontainer` 目录包含 Dockerfile
- 支持 VSCode Dev Container 功能
- 支持 GitHub Codespaces 一键启动

---

## 七、Go2-W 与 Go2 的关键区别

| 特性 | Go2（EDU） | Go2-W（智能版） |
|------|-----------|-----------------|
| 移动方式 | 四足行走 | **轮式驱动（7寸充气胎）** |
| 速度 | 最高 ~5 m/s | 0 ~ 2.5 m/s |
| 越障 | ~16 cm | **< 70 cm** |
| 爬坡 | 40° | 35° |
| 重量 | ~15 kg | ~18 kg |
| 关节数 | 12 | **16** |
| 续航 | 2 ~ 4h（15000mAh） | 1.5 ~ 3h（15000mAh） |
| 深度相机 | ● | / |
| 足端力传感器 | ● | / |
| 价格 | 联系销售 | 联系销售 |

> Go2-W 牺牲了四足的全地形通过性，换取了更高的速度和更大的越障高度，更适合需要快速移动的巡检、物流等场景。

---

## 八、总结

| 调研问题 | 结论 |
|----------|------|
| 是否支持二次开发 | **支持**（Go2-W 智能版内置二次开发能力） |
| 如何开发 | 三种路径：SDK2 原生(C++/Python) / ROS2 开发 / RL 训练部署，支持高层运动控制+底层关节控制 |
| 官方文档/项目 | 在线文档中心 + 47 个 GitHub 开源仓库（6.4k followers），其中 unitree_ros2 733 stars |
| 开发语言 | **C++** 为主（SDK/ROS2），**Python** 为辅（RL/脚本） |
| 开发软件 | **VSCode**（推荐，有 devcontainer），Ubuntu 20.04/22.04 + ROS2 Humble（推荐） |

**关键链接汇总**：

- 官网：https://www.unitree.com
- Go2-W 产品页：https://www.unitree.com/go2-w
- 文档中心：https://support.unitree.com/home/en/developer
- GitHub：https://github.com/unitreerobotics
- SDK2：https://github.com/unitreerobotics/unitree_sdk2
- ROS2 支持：https://github.com/unitreerobotics/unitree_ros2
- Go2-W URDF：https://github.com/unitreerobotics/unitree_ros/tree/master/robots/go2w_description
- RL 训练：https://github.com/unitreerobotics/unitree_rl_gym

---

*调研日期：2026年6月17日*
