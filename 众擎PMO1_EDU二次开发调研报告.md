# 众擎 PM01 EDU 人形机器人二次开发调研报告

---

## 一、产品概况

**产品名称**：众擎 PM01（ENGINEAI PM01）  
**公司**：深圳众擎机器人科技有限公司（EngineAI Robotics）  
**官网**：https://www.engineai.com.cn （中文） | https://en.engineai.com.cn （英文）

PM01 定位为"轻量级、高动态、全开放通用具身智能体"，是众擎公司面向开发者与教育场景推出的双足人形机器人。

### 版本差异（关键）

| 特性 | 商业版 | 教育版（EDU） |
|------|--------|---------------|
| 自由度 | 23 | **24** |
| 算力模组 | 无 | **NVIDIA Jetson Orin NX (16G)** |
| 感知传感器 | / | **深度相机 ×2（头部+腰部）** |
| 触摸屏幕 | 无 | **有** |
| **二次开发** | **不支持** | **支持** |
| 重量 | ~42kg | ~43kg |

> 综上：**只有教育版（PM01 EDU）支持二次开发**，商业版仅面向展示/表演等固定场景使用。

---

## 二、是否支持二次开发

**支持。** PM01 EDU 明确标注"二次开发：支持"，并提供完整的开源工具链和开发文档。

官方产品页中强调了"极致开源，共创生态"，提供硬件底层接口与训练、部署代码支持。

---

## 三、如何进行二次开发

### 3.1 开发方式概述

PM01 EDU 提供**两种主要的开发路径**：

#### 路径 A：基于 ROS2 的高层开发（推荐入门）

- 使用 EngineAI 提供的 `engineai_ros2_workspace` 开源工作空间
- 通过 ROS2 topic/service 与机器人通信
- 可用于运动控制、感知集成、应用层开发等
- 支持仿真（MuJoCo）和真机部署

#### 路径 B：基于底层 C++ SDK 的深度开发

- 使用 `engineai_humanoid` 仓库进行底层运动控制算法开发
- 基于 MIT Cheetah Software 架构
- 支持强化学习（RL）策略训练与部署
- 支持 `engineai_robotics_native_sdk` 原生控制 SDK

### 3.2 连接方式

1. 通过机器人背部的以太网口连接开发主机
2. 机器人内部网络：`192.168.0.0/24`
3. 机器人 IP 地址：`192.168.0.163`
4. SSH 连接：`ssh user@192.168.0.163`，默认密码 `1`
5. **注意**：不要使用 USB 网卡，可能导致 ROS2 通信异常

### 3.3 工作流程

1. **仿真验证** → 2. **本地编译** → 3. **同步到机器人板载计算机** → 4. **真机部署测试**

---

## 四、官方开发文档与开源项目

### 4.1 官方开源代码仓库（GitHub）

EngineAI 在 GitHub 上维护了以下开源仓库（组织：`engineai-robotics`，261 followers）：

| 仓库名称 | Stars | 语言 | 说明 |
|----------|-------|------|------|
| [engineai_legged_gym](https://github.com/engineai-robotics/engineai_legged_gym) | 512 | Python | 强化学习训练框架（足式机器人） |
| [engineai_humanoid](https://github.com/engineai-robotics/engineai_humanoid) | 161 | C++ | 双足运动控制算法（基于 MIT Cheetah） |
| [engineai_ros2_workspace](https://github.com/engineai-robotics/engineai_ros2_workspace) | 64 | C++/Python | ROS2 开发工作空间与接口示例 |
| [engineai_robotics_native_sdk](https://github.com/engineai-robotics/engineai_robotics_native_sdk) | 39 | C++ | 原生控制 SDK（人形机器人应用开发与系统集成） |
| [engineai_amp](https://github.com/engineai-robotics/engineai_amp) | 25 | Python | AMP（对抗运动先验）算法 |

### 4.2 官方知识库

- **EngineAI 开源知识库**（飞书/Lark）：https://dx3a2bminsq.feishu.cn/wiki/P6izwRvaDi9Zo3kR0okc2kg7n2c
  - 包含机器人架构说明、操作指南等

### 4.3 官方文档与资源

- **产品说明书**：可在[自助服务页](https://www.engineai.com.cn/product-support-pm01.html)下载 PDF（中文）
- **技术文档**：指向 https://github.com/engineai-robotics/engineai_humanoid
- **软件升级**：提供 `.deb` 格式固件更新包（如 PM01.1.0.7）
- **视频教程**：PM01 开箱使用视频（产品教学页面）
- **售后支持**：微信小程序（维修预约、人工咨询）

---

## 五、开发语言

根据各开源仓库的语言构成：

| 语言 | 用途 |
|------|------|
| **C++** | 主要使用语言（运动控制、ROS2 节点、SDK 底层） |
| **Python** | 强化学习训练、ROS2 示例脚本、数据处理 |
| **CMake** | 构建系统配置 |
| **Shell** | 编译脚本、部署脚本 |
| **Java** | LCM 数据传输（engineai_humanoid 中） |

> 核心开发以 **C++** 和 **Python** 为主，ROS2 工作空间中 C++ 约占 66%，Python 约占 18%。

---

## 六、开发软件与环境配置

### 6.1 推荐 IDE

**VSCode**（官方仓库包含 `.vscode` 配置目录，开箱即用）。

也可使用任何支持 C++/Python/CMake 的 IDE（CLion、PyCharm 等）。

### 6.2 开发主机环境要求

#### ROS2 开发路径（engineai_ros2_workspace）

| 组件 | 版本/要求 |
|------|-----------|
| 操作系统 | **Ubuntu 22.04** |
| ROS2 | **ROS2 Humble Desktop** |
| GCC | >= 11 |
| CMake | >= 3.22 |
| Python | >= 3.10 |

**依赖安装命令**：

```bash
sudo apt update
sudo apt install rsync sshpass openssh-client libglfw3-dev libxinerama-dev libxcursor-dev
sudo apt install ros-dev-tools ros-humble-rmw-cyclonedds-cpp ros-humble-ros-base
```

**环境变量配置**：

```bash
export ROS_DOMAIN_ID=69
export ROS_LOCALHOST_ONLY=0
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

建议写入 `~/.bashrc`：

```bash
echo -e '\nexport ROS_DOMAIN_ID=69\nexport ROS_LOCALHOST_ONLY=0\nexport RMW_IMPLEMENTATION=rmw_cyclonedds_cpp' >> ~/.bashrc && source ~/.bashrc
```

#### 底层控制开发路径（engineai_humanoid）

| 组件 | 版本/要求 |
|------|-----------|
| 操作系统 | **Ubuntu 20.04** |
| ROS | ROS Noetic |
| CMake | >= 3.26 |
| Eigen | 3.3.7+ |
| yaml-cpp | 0.6.3 |
| LCM | 1.4.0 / 1.5.0 |
| ONNX Runtime | 1.19.0 |
| libmotor | motor-mcu_1.0.8（仓库内提供 .deb） |

### 6.3 代码编译流程

#### ROS2 工作空间编译

```bash
# 在开发主机上
git clone https://github.com/engineai-robotics/engineai_ros2_workspace
cd engineai_ros2_workspace
./src/third_party/install.sh
./scripts/build_nodes.sh example    # 编译示例代码
source install/setup.bash
```

#### 仿真运行

```bash
# 终端1: 启动仿真器
./scripts/build_nodes.sh sim
source install/setup.bash
ros2 launch mujoco_simulator mujoco_simulator.launch.py

# 终端2: 运行控制示例
python src/interface_example/scripts/body_velocity_control_example.py
```

#### 真机部署

```bash
# 同步代码到机器人板载计算机（Orin）
./scripts/sync_src.sh orin

# SSH 登录机器人并编译
ssh user@192.168.0.163
cd ~/source/engineai_workspace
./scripts/build_nodes.sh
```

### 6.4 机器人操作模式

通过手持遥控器切换模式：

- **被动模式**（Passive Mode）
- **关节桥接模式**（Joint Bridge Mode）— 允许外部程序通过关节指令控制
- **PD 站立模式**（PD-Stand Mode）— 机器人自主站立
- **RL 运动模式**（RL Locomotion Mode）— 强化学习策略行走

---

## 七、总结

| 调研问题 | 结论 |
|----------|------|
| 是否支持二次开发 | **支持**（仅教育版 PM01 EDU） |
| 如何开发 | 通过 ROS2 接口或底层 C++ SDK，支持仿真 → 真机部署 |
| 官方文档/项目 | 5 个 GitHub 开源仓库 + 飞书知识库 + 产品说明书 |
| 开发语言 | C++（核心）、Python（训练/脚本）、CMake、Shell |
| 开发软件 | **VSCode**（推荐），运行环境 **Ubuntu 22.04 + ROS2 Humble** |

**关键链接汇总**：

- 官网：https://www.engineai.com.cn
- PM01 产品页：https://www.engineai.com.cn/product-pm01.html
- PM01 技术支持页：https://www.engineai.com.cn/product-support-pm01.html
- GitHub 组织：https://github.com/engineai-robotics
- 开源知识库：https://dx3a2bminsq.feishu.cn/wiki/P6izwRvaDi9Zo3kR0okc2kg7n2c

---

*调研日期：2026年6月17日*
