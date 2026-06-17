# 逐际动力 TRON (科研版) 人形机器人二次开发调研报告

---

## 一、产品概况

**公司**：深圳逐际动力科技有限公司（LimX Dynamics）  
**官网**：https://www.limxdynamics.com （中文） | https://www.limxdynamics.com/en （英文）  
**GitHub**：https://github.com/limxdynamics（583 followers，25 个仓库）

> 逐际动力成立于 2022 年，总部位于深圳，是 AI 驱动机器人公司，2026 年 2 月完成 2 亿美元 B 轮融资。产品线覆盖多形态双足机器人 TRON 1、多形态具身机器人 TRON 2、全尺寸通用人形 Oli、全尺寸交互人形 Luna。

### TRON 系列产品

| 产品 | 定位 | 版本 |
|------|------|------|
| **TRON 1** | 多形态双足机器人，"强化学习入门不二之选" | 标准版 / **EDU 科研版** |
| **TRON 2** | 多形态具身机器人（双臂+移动底盘） | **EDU 版**（面向科研） |

### TRON 1 核心参数

| 参数 | 值 |
|------|-----|
| 尺寸 | ≤392 × 420 × 845 mm |
| 净重 | ≤ 20 kg |
| 材质 | 铝合金 + 工程塑料 |
| 算力平台 | 第 12 代 Intel i3 / 16G RAM / 512G SSD |
| 电池 | 46.8V 三元锂电池，4.5Ah，续航 ≤2h |
| 快充 | <1h（20%-80%），1.5h（充满） |
| 关节驱动 | 48V，额定 30 N·m，峰值 60 N·m，峰值转速 15 rad/s |
| 负载能力 | ≤ 10 kg |
| 移动速度 | 足式 <1 m/s，轮式 ≤3 m/s |
| 最大爬坡 | ≤30°（轮式） |
| 扩展接口 | USB 3.0 ×1，千兆以太网 ×1，24V 电源输出（100W/峰值200W） |
| 传感器 | IMU（标配），RGBD 相机（EDU 版） |
| 遥控器 | 手持遥控，50m 通信距离，远程急停 |

### 三形态足端（一机三用）

| 形态 | 能力 |
|------|------|
| **点足**（Point-Foot） | 四向移动、转向、跨步、下蹲、高度调节、离地检测 |
| **足底**（Sole） | 四向移动、静态站立、摔倒起立、离地检测 |
| **轮式**（Wheeled） | 轮式移动、转向、原地站立、摔倒起立 |

---

## 二、是否支持二次开发

**支持。** TRON 1 提供标准版（Std. Ed.）和 EDU 科研版两个版本，**EDU 版面向科研二次开发**。

产品页明确标注：
- 完全开放的 SDK 与硬件接口
- 支持全流程 Python 开发，**无需 C++**
- 提供详细用户手册、专业二次开发指南与代码示例
- GitHub 持续更新二次开发支持

**TRON 2** 同样支持二次开发，提供完全开放的 SDK、高低层接口、全 Python + ROS1/ROS2 开发。

---

## 三、如何进行二次开发

### 3.1 开发亮点

TRON 1 的核心理念是**"强化学习入门不二之选"**和**"人形机器人运动控制入门平台"**：

- **全 Python 开发**：官方明确"兼容全流程 Python 开发，无需 C++"
- **开箱即用**：内置高性能运动控制算法，到手即可用
- **快拆机构**：不同足端高效切换，自动硬件识别 + 软件适配

### 3.2 开发路径

#### 路径 A：强化学习训练（推荐，TRON 1 的核心卖点）

| 步骤 | 工具/平台 | 仓库 |
|------|-----------|------|
| 仿真训练 | Isaac Gym / Isaac Lab | `tron1-rl-isaacgym`（123 stars）/ `tron1-rl-isaaclab`（66 stars） |
| Sim-to-Real | Python 部署 | `tron1-rl-deploy-python`（27 stars） |
| ROS 部署 | ROS1 / ROS2 | `tron1-rl-deploy-ros` / `tron1-rl-deploy-ros2`（16 stars） |

#### 路径 B：仿真开发

| 仿真平台 | 仓库 | 接口 |
|----------|------|------|
| **MuJoCo** | `tron1-mujoco-sim`（24 stars） | Python |
| **Gazebo + ROS1** | `tron1-gazebo-ros` | C++/Python + ROS1 |
| **Gazebo + ROS2** | `tron1-gazebo-ros2` | C++/Python + ROS2 |
| **NVIDIA Isaac Sim** | 官方提供 | Python |

#### 路径 C：扩展套件开发

| 扩展套件 | 功能 |
|----------|------|
| **机械臂套件** | 移动操作、全身控制、运动规划 |
| **语音交互套件** | NVIDIA NX 模组 + 高保真麦克风阵列，语音唤醒/控制 |
| **传感器套件** | LiDAR + 深度相机，3D 建图、导航、避障 |

### 3.3 开发流程

```
仿真训练 (Isaac Gym/Lab) → Sim-to-Real 验证 (MuJoCo/Gazebo) → Python 部署 → 真机运行
```

官方提供详细的 URDF 模型，最小化 Sim-to-Real 差距。

---

## 四、官方开发文档与开源项目

### 4.1 官方支持体系

| 资源 | 地址 |
|------|------|
| **文档中心** | https://www.limxdynamics.com/en/documents |
| **下载中心** | https://www.limxdynamics.com/en/downloads |
| **知识库** | https://www.limxdynamics.com/en/knowledge |
| **视频中心** | https://www.limxdynamics.com/en/videos |
| **GitHub** | https://github.com/limxdynamics |
| **产品手册** | TRON 1 用户手册 V1.0（PDF，文档中心可下载） |

### 4.2 文档中心已发布文档（EDU 版）

| 文档 | 适用版本 | 日期 |
|------|----------|------|
| **TRON1 User manual V1.0** | 标准版 + EDU 版 | 2026-01-16 |
| **TRON1 RL Training and Deployment Guide（Isaac Lab）** | EDU 版 | 2026-01-16 |
| **TRON1 RL Training & Deployment Guide（Isaac Gym）** | EDU 版 | 2026-01-15 |
| **TRON 1 SDK Development Guide** | EDU 版 | 2026-01-15 |
| TRON1 Quick Start Guide for Sensor Expansion Kit | 传感器套件 | 2026-01-15 |
| TRON 1 Start Guide for Arm Expansion Kit | 机械臂套件 | 2026-01-15 |
| TRON1 Voice Interaction Kit-Quick Start Guide | 语音套件 | 2026-01-15 |
| TRON1 Sensor Expansion Kit SDK Documentation | 传感器套件 | 2026-01-15 |

### 4.3 GitHub 开源仓库（TRON 1 生态）

| 仓库 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [tron1-rl-isaacgym](https://github.com/limxdynamics/tron1-rl-isaacgym) | 123 | Python | Isaac Gym RL 训练框架 |
| [tron1-rl-isaaclab](https://github.com/limxdynamics/tron1-rl-isaaclab) | 66 | Python | Isaac Lab RL 训练框架 |
| [tron1-rl-deploy-python](https://github.com/limxdynamics/tron1-rl-deploy-python) | 27 | Python | Python RL 部署 |
| [tron1-mujoco-sim](https://github.com/limxdynamics/tron1-mujoco-sim) | 24 | Python | MuJoCo 仿真 |
| [tron1-rl-deploy-ros2](https://github.com/limxdynamics/tron1-rl-deploy-ros2) | 16 | C++ | ROS2 RL 部署 |
| [tron1-rl-deploy-ros](https://github.com/limxdynamics/tron1-rl-deploy-ros) | — | C++ | ROS1 RL 部署 |
| [tron1-gazebo-ros2](https://github.com/limxdynamics/tron1-gazebo-ros2) | 8 | C++ | Gazebo ROS2 仿真 |
| [tron1-gazebo-ros](https://github.com/limxdynamics/tron1-gazebo-ros) | — | C++ | Gazebo ROS1 仿真 |

### 4.4 其他开源项目（公司级）

| 仓库 | 说明 |
|------|------|
| [humanoid-description](https://github.com/limxdynamics/humanoid-description) | Oli 机器人模型文件（URDF/USD/XML） |
| [humanoid-mujoco-sim](https://github.com/limxdynamics/humanoid-mujoco-sim) | Oli MuJoCo 仿真 |
| [humanoid-rl-deploy-python](https://github.com/limxdynamics/humanoid-rl-deploy-python) | Oli Python RL 部署 |
| [humanoid-rl-deploy-cpp](https://github.com/limxdynamics/humanoid-rl-deploy-cpp) | Oli C++ RL 部署（纯 C++，无 ROS） |
| [humanoid-rl-deploy-ros2](https://github.com/limxdynamics/humanoid-rl-deploy-ros2) | Oli ROS2 RL 部署 |
| [humanoid-rl-deploy-ros](https://github.com/limxdynamics/humanoid-rl-deploy-ros) | Oli ROS1 RL 部署 |
| [FluxVLA Engine](http://fluxvla.limxdynamics.com/en/) | 开源 VLA 工程底座 |

---

## 五、开发语言

| 语言 | 用途 | 备注 |
|------|------|------|
| **Python** | 主要使用语言（RL 训练/部署/仿真/脚本） | **官方主打**，宣称"全流程 Python 开发，无需 C++" |
| **C++** | ROS 部署节点、底层高性能模块 | 可选，SDK 和部署框架均提供 C++ 版本 |

> TRON 1 的设计哲学是 **Python-first**，极大降低入门门槛。RL 训练和部署的主力语言为 Python，ROS 部署框架同时提供 C++ 和 Python 两种选择。

---

## 六、开发软件与环境配置

### 6.1 推荐 IDE

- **VSCode**（通用推荐，Python/C++ 均可）
- 任何 Python IDE（PyCharm 等）

### 6.2 RL 训练环境（TRON 1 核心开发路径）

#### 方案 A：Isaac Gym（推荐）

| 组件 | 要求 |
|------|------|
| 操作系统 | Ubuntu 20.04 / 22.04 |
| GPU | NVIDIA RTX 3060 及以上 |
| Isaac Gym | Preview 4 |
| Python | 3.8+ |
| PyTorch | 2.x |
| CUDA | 11.x / 12.x |

```bash
# 克隆训练框架
git clone https://github.com/limxdynamics/tron1-rl-isaacgym
cd tron1-rl-isaacgym
pip install -r requirements.txt
```

#### 方案 B：Isaac Lab

| 组件 | 要求 |
|------|------|
| 操作系统 | Ubuntu 22.04 |
| Isaac Sim | 4.2+ |
| Isaac Lab | 1.0+ |
| Python | 3.10 |

```bash
git clone https://github.com/limxdynamics/tron1-rl-isaaclab
# 按照仓库 README 配置 Isaac Lab 扩展
```

### 6.3 仿真环境

#### MuJoCo 仿真

```bash
git clone https://github.com/limxdynamics/tron1-mujoco-sim
pip install mujoco
# 按照仓库 README 运行仿真
```

#### Gazebo + ROS2

| 组件 | 版本 |
|------|------|
| 操作系统 | Ubuntu 22.04 |
| ROS2 | Humble |
| Gazebo | Ignition / Fortress |

```bash
git clone https://github.com/limxdynamics/tron1-gazebo-ros2
# 按照仓库 README 编译运行
```

#### Gazebo + ROS1

| 组件 | 版本 |
|------|------|
| 操作系统 | Ubuntu 20.04 |
| ROS1 | Noetic |
| Gazebo | 与 Noetic 兼容版本 |

### 6.4 RL 策略部署

```bash
# Python 部署（推荐，最简单）
git clone https://github.com/limxdynamics/tron1-rl-deploy-python
pip install -r requirements.txt

# ROS2 部署
git clone https://github.com/limxdynamics/tron1-rl-deploy-ros2
colcon build

# ROS1 部署
git clone https://github.com/limxdynamics/tron1-rl-deploy-ros
catkin build
```

### 6.5 连接机器人

TRON 1 通过以下方式与开发主机通信：
- **以太网**（千兆网口）
- **WiFi**（内置无线模块）
- 支持 OTA 远程软件升级
- 手持遥控器 50m 范围操控

---

## 七、TRON 2 补充说明

TRON 2 是多形态具身机器人（双臂+可切换足/轮式底盘），面向更高阶的科研场景：

- 7-DoF 单臂，70cm 臂展，10kg 双臂负载
- 原生 VLA 平台：全流程数据采集→清洗→标注→训练→推理
- 内置 ACT、Pi0.5 等经典模型
- 100+ 示例教程，100+ 真实场景开源数据集
- 宣称"2 小时掌握 VLA"
- 支持 ROS1、ROS2、全 Python 开发

---

## 八、总结

| 调研问题 | 结论 |
|----------|------|
| 是否支持二次开发 | **支持**（EDU 科研版），标准版受限制 |
| 如何开发 | **Python-first**：RL 训练(Isaac Gym/Lab) → 仿真(MuJoCo/Gazebo) → Python/ROS 部署 |
| 官方文档/项目 | 文档中心 8+ 份开发文档 + GitHub 25 个开源仓库（583 followers） |
| 开发语言 | **Python** 为主（官方主打"无需 C++"），C++ 可选 |
| 开发软件 | **VSCode**（推荐），Ubuntu 20.04/22.04 + Isaac Gym/Lab（需 NVIDIA GPU） |

**关键链接汇总**：

- 官网：https://www.limxdynamics.com
- TRON 1 产品页：https://www.limxdynamics.com/en/products/tron1
- 文档中心：https://www.limxdynamics.com/en/documents
- GitHub：https://github.com/limxdynamics
- RL 训练（IsaacGym）：https://github.com/limxdynamics/tron1-rl-isaacgym
- RL 训练（IsaacLab）：https://github.com/limxdynamics/tron1-rl-isaaclab
- Python 部署：https://github.com/limxdynamics/tron1-rl-deploy-python

---

*调研日期：2026年6月17日*
