# 宇树 R1 (EDU 专业版) 人形机器人二次开发调研报告

---

## 一、产品概况

**产品名称**：宇树 R1（Unitree R1）  
**公司**：杭州宇树科技股份有限公司（Unitree Robotics）  
**官网**：https://www.unitree.com  
**文档中心**：https://support.unitree.com/main/en  
**产品页**：https://www.unitree.com/R1

> 宇树科技是全球领先的四足/人形机器人公司，成立于 2016 年，总部位于杭州。R1 是其面向消费/教育市场的轻量级人形机器人产品，定位为"智能先锋"。

### 版本对比

| 特性 | R1 AIR | R1 | R1 EDU（专业版） |
|------|--------|-----|-------------------|
| 价格 | $4,900 | $5,900 | **联系销售** |
| 自由度 | 20 | 26 | **26-40（可扩展）** |
| 腰部自由度 | / | 2 | 2 |
| 头部自由度 | / | 2 | 2 |
| 灵巧手 | / | / | **可选配** |
| 相机 | 单目 | 双目 | **双目** |
| 高算力模组 | / | / | **多品牌可选（Orin 40-100TOPS 等）** |
| **二次开发** | **不支持** | **不支持** | **支持** |
| 保修期 | 6 个月 | 8 个月 | **12 个月** |

**核心参数（EDU版）**：
- 高度：123 cm
- 重量：约 29 kg（含电池）
- 单臂自由度：5；单腿自由度：6
- 全关节中空内走线
- 8 核高性能 CPU（基础算力）
- WiFi 6 + 蓝牙 5.2
- 4 麦克风阵列 + 扬声器
- 快拆锂电池，续航约 1 小时
- OTA 智能升级
- 低速高扭内转子 PMSM 关节电机

> **只有 R1 EDU 专业版支持二次开发**，AIR 和标准版仅面向固定应用场景。

---

## 二、是否支持二次开发

**支持。** R1 EDU 专业版明确标注"二次开发：YES"，并提示"请阅读二次开发手册"。

官方产品页中强调 R1 EDU：
- 完全开放的关节与传感器控制接口
- 支持主流仿真平台
- 支持算法无缝迁移至物理世界
- 可扩展算力模组（NVIDIA Orin 等）
- 可选配灵巧手

---

## 三、如何进行二次开发

### 3.1 开发路径概览

宇树提供了**层次分明的四种开发方式**：

#### 路径 1：SDK2 原生开发（推荐入门）

使用 `unitree_sdk2`（C++）或 `unitree_sdk2_python` 直接控制机器人。

- 支持 DDS（Data Distribution Service）通信
- 提供运动控制、状态读取、传感器数据获取等接口
- 支持机器人：Go2, B2, H1, G1, H2, **R1**, A2

#### 路径 2：ROS/ROS2 开发

- **ROS1**：`unitree_ros` 提供 R1 的 URDF 模型与仿真环境
- **ROS2**：`unitree_ros2` 目前主要支持 Go2/B2；R1 的 SDK2 接口可通过 ROS2 桥接使用

#### 路径 3：强化学习训练与部署

- **Isaac Gym**：`unitree_rl_gym`（3.4k stars）— 基于 NVIDIA Isaac Gym 的 RL 训练
- **Isaac Lab**：`unitree_rl_lab`（1.1k stars）— 基于 IsaacLab 的 RL 实现
- **MuJoCo**：`unitree_rl_mjlab` + `unitree_mujoco` — MuJoCo 仿真与 sim-to-real

#### 路径 4：应用模板快速开发

使用 `unitree-app-templates` 提供的开箱即用开发环境快速构建应用。

### 3.2 通信架构

R1 EDU 通过 DDS（Data Distribution Service）进行内部与外部通信：

```
开发者主机 <-- Ethernet/WiFi (DDS) --> R1 板载计算机
                                    --> 关节控制器
                                    --> 传感器
```

### 3.3 仿真平台支持

| 仿真平台 | 对应仓库 | 说明 |
|----------|----------|------|
| **MuJoCo** | `unitree_mujoco` | 支持 C++/Python 接口，地形生成，sim-to-real |
| **Isaac Gym** | `unitree_rl_gym` | NVIDIA Isaac Gym，RL 训练 |
| **Isaac Lab** | `unitree_rl_lab` / `unitree_sim_isaaclab` | 高保真仿真，同DDS接口 |

### 3.4 高级功能

- **XR 遥操作**：`xr_teleoperate`（1.5k stars）— 支持 Apple Vision Pro / PICO / Quest 遥操作
- **模仿学习**：`unitree_lerobot` — 端到端具身AI方案
- **VLA 大模型**：`unifolm-vla` — 视觉-语言-动作大模型

---

## 四、官方开发文档与开源项目

### 4.1 官方文档

| 资源 | 地址 |
|------|------|
| **文档中心（开发者）** | https://support.unitree.com/home/en/developer |
| **文档中心（主站）** | https://support.unitree.com/main/en |
| **下载中心** | https://www.unitree.com/download/go1 |
| **GitHub 组织** | https://github.com/unitreerobotics（6.4k followers） |

> 宇树文档中心为在线形式，需购机后通过账户登录访问完整开发手册。

### 4.2 核心开源仓库

宇树在 GitHub 维护 47 个公开仓库，以下是 R1 相关的核心项目：

#### SDK 层

| 仓库 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) | 1.2k | C++ | **主 SDK**，支持 R1/Go2/B2/H1/G1/H2 等 |
| [unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) | — | Python | SDK2 的 Python 绑定 |

#### ROS 层

| 仓库 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [unitree_ros](https://github.com/unitreerobotics/unitree_ros) | 1.4k | C++ | ROS1 仿真包，含 R1 URDF 模型 |
| [unitree_ros2](https://github.com/unitreerobotics/unitree_ros2) | — | C++ | ROS2 环境（Go2/B2，可扩展到 R1） |

#### 仿真与 RL

| 仓库 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [unitree_rl_gym](https://github.com/unitreerobotics/unitree_rl_gym) | 3.4k | Python | Isaac Gym RL 训练框架 |
| [unitree_rl_lab](https://github.com/unitreerobotics/unitree_rl_lab) | 1.1k | Python | IsaacLab RL 实现 |
| [unitree_rl_mjlab](https://github.com/unitreerobotics/unitree_rl_mjlab) | — | Python | MuJoCo RL 实现 |
| [unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco) | — | C++/Python | MuJoCo 仿真与 sim-to-real |
| [unitree_sim_isaaclab](https://github.com/unitreerobotics/unitree_sim_isaaclab) | — | Python | IsaacLab 高保真仿真 |

#### 应用与工具

| 仓库 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) | 1.5k | Python | XR 遥操作（Apple Vision Pro 等） |
| [unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot) | — | Python | 模仿学习端到端方案 |
| [unitree-app-templates](https://github.com/unitreerobotics/unitree-app-templates) | — | — | 应用开发模板（快速上手） |
| [teleimager](https://github.com/unitreerobotics/teleimager) | — | — | 多相机视频流发布 |
| [unitree_model](https://github.com/unitreerobotics/unitree_model) | — | — | USD 机器人模型（含 H2/G1 等） |

#### AGI 大模型

| 仓库 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [unifolm-world-model-action](https://github.com/unitreerobotics/unifolm-world-model-action) | 1k | Python | 世界模型-动作架构 |
| [unifolm-vla](https://github.com/unitreerobotics/unifolm-vla) | — | Python | 视觉-语言-动作大模型 |

---

## 五、开发语言

根据各开源仓库的语言构成：

| 语言 | 用途 |
|------|------|
| **C++** | SDK 核心开发（`unitree_sdk2` 99.2% C++）、运动控制、ROS 节点 |
| **Python** | 强化学习训练/部署、遥操作、机器人学习、SDK2 Python 绑定 |
| **CMake** | 构建系统配置 |

> 核心开发以 **C++** 和 **Python** 并重。SDK2 使用 C++，Python 绑定额外提供。RL 训练和 AI 应用以 Python 为主。

---

## 六、开发软件与环境配置

### 6.1 推荐 IDE

- **VSCode**（`unitree_sdk2` 仓库提供 `.devcontainer` 配置，支持开箱即用）
- 任何支持 C++/Python/CMake 的 IDE（CLion、PyCharm 等）均可使用。

### 6.2 开发环境要求

#### SDK2 原生开发（C++）

| 组件 | 版本/要求 |
|------|-----------|
| 操作系统 | **Ubuntu 20.04 LTS** |
| CPU 架构 | x86_64 / aarch64 |
| GCC | 9.4.0 |
| CMake | >= 3.10 |

**依赖安装**：

```bash
sudo apt-get update
sudo apt-get install -y cmake g++ build-essential libyaml-cpp-dev libeigen3-dev libboost-all-dev libspdlog-dev libfmt-dev
```

#### SDK2 Python 开发

在 C++ SDK2 基础上额外安装 Python 绑定包即可使用 Python API。

#### RL 训练（需 GPU）

| 组件 | 要求 |
|------|------|
| NVIDIA GPU | 推荐 RTX 3060 及以上 |
| Isaac Gym | Preview 4 或更新 |
| Isaac Lab | 4.0+ |
| Python | 3.8 / 3.10 |
| PyTorch | 2.x |
| CUDA | 11.x / 12.x |

#### ROS1 仿真（unitree_ros）

| 组件 | 版本 |
|------|------|
| 操作系统 | Ubuntu 20.04 |
| ROS | ROS Noetic Desktop |
| Gazebo | 与 ROS Noetic 兼容版本 |

### 6.3 编译与运行

#### SDK2 编译

```bash
git clone https://github.com/unitreerobotics/unitree_sdk2
cd unitree_sdk2
mkdir build && cd build
cmake ..
make -j$(nproc)

# 安装到系统
sudo make install
```

#### 创建自己的应用

可以在 `example` 目录中找到示例代码，或使用 CMake 引用安装后的 SDK：

```cmake
find_package(unitree_sdk2 REQUIRED)
target_link_libraries(your_app unitree_sdk2)
```

### 6.4 与机器人连接

R1 EDU 通过 **WiFi 6** 或**以太网**与开发主机通信，基于 DDS 协议。具体网络配置需参考官方文档中心获取。

### 6.5 模式切换

通过手持遥控器进行操作，SDK2 提供模式切换接口，开发者可通过 API 控制机器人的运动模式。

---

## 七、总结

| 调研问题 | 结论 |
|----------|------|
| 是否支持二次开发 | **支持**（仅 EDU 专业版） |
| 如何开发 | 四种路径：SDK2 原生 / ROS / RL训练部署 / 应用模板，DDS通信 |
| 官方文档/项目 | 在线文档中心 + 47 个 GitHub 开源仓库（6.4k followers），生态成熟 |
| 开发语言 | **C++**（SDK/控制）和 **Python**（RL/AI/脚本）并重 |
| 开发软件 | **VSCode**（推荐，有 devcontainer），运行环境 **Ubuntu 20.04** |

**关键链接汇总**：

- 官网：https://www.unitree.com
- R1 产品页：https://www.unitree.com/R1
- 文档中心（开发者）：https://support.unitree.com/home/en/developer
- GitHub 组织：https://github.com/unitreerobotics
- SDK2 仓库：https://github.com/unitreerobotics/unitree_sdk2
- RL 训练框架：https://github.com/unitreerobotics/unitree_rl_gym

---

*调研日期：2026年6月17日*
