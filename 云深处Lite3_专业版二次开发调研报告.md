# 云深处 绝影 Lite3（专业版）四足机器人二次开发调研报告

---

## 一、产品概况

**产品名称**：绝影 Lite3（Jueying Lite3）  
**公司**：杭州云深处科技股份有限公司（DEEP Robotics）  
**官网**：https://www.deeprobotics.cn  
**国际站**：https://www.deeprobotics.us  
**GitHub**：https://github.com/DeepRoboticsLab（648 followers，19 个仓库）  
**Discord 社区**：https://discord.gg/gdM9mQutC8

> 云深处科技是具身智能技术创新与行业应用引领者，成立于 2017 年，产品线覆盖四足机器人（绝影系列）、人形机器人（DR01/DR02）、轮式机器人（山猫系列）及机器人关节模组。

### Lite3 四版本对比

| 参数 | 基础版 | 探索版 | **专业版** | 激光版 |
|------|--------|--------|------------|--------|
| 站立尺寸 | 610×370×406mm | 610×370×445mm | **610×370×450mm** | 610×370×496mm |
| 重量（含电池） | 12kg | 12.2kg | **12.9kg** | 13.5kg |
| 持续行走负载 | 5kg | 4.5kg | **4kg** | 2.5kg |
| 最大爬坡 | 40° | 40° | **40°** | 40° |
| 续航时间 | 1.5~2h | 1.5~2h | **1.5~2h** | 1.5~2h |
| 续航里程 | 5km | 4km | **3.4km** | 2.7km |
| 前后停障/跟随 | ● | ● | **●** | ● |
| 前向避障 | / | / | **●** | ● |
| 自主导航 | / | / | **/** | ● |
| 硬件接口 | 无 | Ethernet×2, 外接电源 | **USB3.0, HDMI, Ethernet, 外接电源(24V/12V/5V)** | USB3.0, HDMI, Ethernet, 外接电源, 电源接口 |
| **二次开发** | **提供SDK** | **提供SDK** | **提供SDK** | **提供SDK** |

### 专业版特色

- 丰富的硬件扩展接口：USB3.0、HDMI、Ethernet、多电压外接电源
- 前向避障能力
- 适合加装传感器、机械臂等外设，满足科研与教学需求

---

## 二、是否支持二次开发

**支持。** Lite3 **全系列**（基础/探索/专业/激光）均提供二次开发支持：

> "提供模型、运动开发SDK和API、感知开发软件接口及例程"

官方教育科研页面强调：
- 多元化开发支持（产品手册 + 教学视频）
- 二次开发实操案例
- 开发者社区（Discord）
- 支持 ROS 暑期学校课程

---

## 三、如何进行二次开发

### 3.1 开发方式概览

Lite3 提供**四个层次的开发路径**：

#### 路径 1：运动控制 SDK（推荐入门）

使用 `Lite3_MotionSDK`（C++，87 stars）直接控制机器人运动。

- 基于 **UDP 协议**通信（非 DDS）
- 提供高层运动指令（行走、转向、步态切换等）
- 可通过 `gamepad` 仓库监听遥控器事件

#### 路径 2：ROS/ROS2 集成

使用 `Lite3_ROS`（41 stars）实现 ROS ↔ UDP 消息转换：

- 支持 ROS1（Ubuntu 18.04/20.04）和 ROS2 Foxy（Ubuntu 20.04）
- 实现感知主机与运动主机之间的数据传输
- 可与 ROS 生态（Rviz、MoveIt、Navigation2 等）对接

#### 路径 3：强化学习训练与部署

| 阶段 | 工具 | 仓库 | Stars |
|------|------|------|-------|
| 训练 | IsaacLab | `rl_training` | 218 |
| 训练 | — | `Lite3_rl_training` | 8 |
| 部署（UDP） | C++ | `Lite3_rl_deploy` | 124 |
| 部署（ROS2） | C++ | `sdk_deploy` | 25 |

#### 路径 4：感知算法二次开发

- **FAST-LIVO2**：LiDAR-惯性-视觉里程计（`fast-livo2-deep-robotics`，16 stars）
- **Lightning-LM**：LiDAR 定位与建图（`lightning-lm-deep-robotics`，25 stars）

### 3.2 通信架构

```
开发者主机 ←→ [ROS/ROS2 桥接] ←→ UDP ←→ Lite3 运动主机
                                              ↕
                                         感知主机（可选）
```

- 机器人内部使用 **UDP** 协议通信
- 外部通过 ROS/ROS2 桥接接入标准 ROS 生态
- Ethernet 接口连接开发主机

### 3.3 模型资源

`deep_robotics_model` 仓库（47 stars）提供 Lite3 的：
- **URDF** — ROS/Gazebo 仿真
- **MJCF** — MuJoCo 仿真
- **USD** — Isaac Sim 仿真

### 3.4 电机级开发

`Deep_Motor_SDK` 提供 J60 关节电机的 CAN 通信、使能和控制功能，含单关节/多关节控制示例及调试工具。

---

## 四、官方开发文档与开源项目

### 4.1 官方资源

| 资源 | 地址 |
|------|------|
| **官网** | https://www.deeprobotics.cn |
| **服务支持页** | https://www.deeprobotics.cn/robot/index/support.html |
| **GitHub** | https://github.com/DeepRoboticsLab |
| **Discord 社区** | https://discord.gg/gdM9mQutC8 |
| **Bilibili** | https://space.bilibili.com/22477177 |
| **YouTube** | https://www.youtube.com/@deeprobotics8601 |

### 4.2 官方视频教程

| 教程 | 内容 |
|------|------|
| 绝影Lite3首次使用指南 | 开箱与基础操作 |
| 绝影Lite3运动控制 | 运动模式与控制 |
| 绝影Lite3手柄感知功能使用 | 传感器操作 |
| 绝影Lite3异常处理与安全使用 | 故障排除 |
| 绝影Lite3易损件自行更换教学 | 维护保养 |
| ROS暑期学校-四足机器狗基础知识 | ROS 入门 |
| ROS暑期学校-机器狗强化学习基础 | RL 入门 |
| ROS暑期学校-机器狗强化学习运动控制 | RL 运动控制 |
| ROS暑期学校-机器狗全场景解决方案 | 综合应用 |
| ROS暑期学校-云深处机器狗 | 实操讲解 |

### 4.3 GitHub 开源仓库

| 仓库 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [rl_training](https://github.com/DeepRoboticsLab/rl_training) | 218 | Python | IsaacLab RL 训练（支持 Lite3/M20） |
| [Lite3_rl_deploy](https://github.com/DeepRoboticsLab/Lite3_rl_deploy) | 124 | C++ | Lite3 RL Sim-to-Real 部署（UDP版） |
| [Lite3_MotionSDK](https://github.com/DeepRoboticsLab/Lite3_MotionSDK) | 87 | C++ | Lite3 运动控制 SDK |
| [robotserver_sdk](https://github.com/DeepRoboticsLab/robotserver_sdk) | 57 | C++ | 机器人服务端 SDK |
| [deep_robotics_model](https://github.com/DeepRoboticsLab/deep_robotics_model) | 47 | — | URDF/MJCF/USD 模型（Lite3/X30/M20） |
| [Lite3_ROS](https://github.com/DeepRoboticsLab/Lite3_ROS) | 41 | C++ | ROS ↔ UDP 桥接（ROS1+ROS2） |
| [sdk_deploy](https://github.com/DeepRoboticsLab/sdk_deploy) | 25 | C++ | RL Sim-to-Real 部署（ROS2版，支持Lite3/M20） |
| [lightning-lm-deep-robotics](https://github.com/DeepRoboticsLab/lightning-lm-deep-robotics) | 25 | C++ | LiDAR 定位建图 |
| [fast-livo2-deep-robotics](https://github.com/DeepRoboticsLab/fast-livo2-deep-robotics) | 16 | C++ | FAST-LIVO2 SLAM |
| [Lite3_rl_training](https://github.com/DeepRoboticsLab/Lite3_rl_training) | 8 | Python | Lite3 RL 训练 |
| [gamepad](https://github.com/DeepRoboticsLab/gamepad) | — | — | UDP 遥控器监听 |
| [Deep_Motor_SDK](https://github.com/DeepRoboticsLab/Deep_Motor_SDK) | — | C++ | J60 电机 SDK |

---

## 五、开发语言

| 语言 | 用途 | 说明 |
|------|------|------|
| **C++** | 运动控制 SDK、RL 部署、ROS 桥接、底层通信 | 主力语言 |
| **Python** | 强化学习训练、数据处理、脚本 | IsaacLab RL 训练 |

> Lite3 开发以 **C++** 为主（SDK/部署/ROS），**Python** 用于 RL 训练。

---

## 六、开发软件与环境配置

### 6.1 推荐 IDE

- **VSCode**（通用推荐，C++/Python 均可）
- 任何支持 C++/CMake 的 IDE（CLion 等）

### 6.2 运动控制 SDK 开发环境

基于 `Lite3_MotionSDK` 进行开发：

| 组件 | 要求 |
|------|------|
| 操作系统 | Ubuntu 18.04 / 20.04 |
| 编译器 | GCC 7+ / 9+ |
| CMake | >= 3.10 |
| 通信协议 | UDP |

```bash
git clone https://github.com/DeepRoboticsLab/Lite3_MotionSDK
cd Lite3_MotionSDK
mkdir build && cd build
cmake .. && make -j$(nproc)
```

### 6.3 ROS 开发环境

#### ROS1 方案

| 组件 | 版本 |
|------|------|
| 操作系统 | Ubuntu 18.04 / 20.04 |
| ROS | Melodic / Noetic |

```bash
git clone https://github.com/DeepRoboticsLab/Lite3_ROS
# 选择分支: master(Ubuntu20), ubuntu18(Ubuntu18)
cd Lite3_ROS
catkin_make
```

#### ROS2 方案

| 组件 | 版本 |
|------|------|
| 操作系统 | Ubuntu 20.04 |
| ROS2 | Foxy |

```bash
git clone https://github.com/DeepRoboticsLab/Lite3_ROS -b ros2-foxy
cd Lite3_ROS
colcon build
```

### 6.4 RL 训练环境（需 GPU）

| 组件 | 要求 |
|------|------|
| NVIDIA GPU | RTX 3060 及以上 |
| Isaac Sim | 4.2+ |
| Isaac Lab | 1.0+ |
| Python | 3.10 |
| PyTorch | 2.x |
| CUDA | 11.x / 12.x |

```bash
# IsaacLab RL 训练
git clone https://github.com/DeepRoboticsLab/rl_training
cd rl_training
# 按照仓库 README 配置 Isaac Lab 扩展
```

### 6.5 RL 策略部署

```bash
# UDP 部署（Lite3 专用，124 stars）
git clone https://github.com/DeepRoboticsLab/Lite3_rl_deploy
cd Lite3_rl_deploy
mkdir build && cd build
cmake .. && make -j$(nproc)

# ROS2 部署（支持 Lite3/M20，25 stars）
git clone https://github.com/DeepRoboticsLab/sdk_deploy
cd sdk_deploy
colcon build
```

### 6.6 连接机器人

1. 通过 **Ethernet** 接口连接开发主机与 Lite3
2. 机器人使用 **UDP** 协议通信（非 DDS）
3. 可通过 `Lite3_ROS` 桥接到 ROS/ROS2 生态
4. 专业版支持 USB3.0 外接传感器、HDMI 显示输出

---

## 七、教育科研生态

Lite3 积极参与教育科研赛事：

| 赛事 | 说明 |
|------|------|
| 中国机器人大赛 | 官方合作赛项 |
| 睿抗机器人开发者大赛 | 官方指定平台 |
| 中国大学生计算机设计大赛 | 竞赛平台 |
| iCAN 大学生创新创业大赛 | 支持平台 |

另有 **ROS 暑期学校**系列课程（与官方合作），涵盖：
- 四足机器狗基础知识
- 强化学习基础
- 强化学习运动控制
- 全场景解决方案

---

## 八、总结

| 调研问题 | 结论 |
|----------|------|
| 是否支持二次开发 | **支持**（全系列四版本均提供 SDK 和 API） |
| 如何开发 | 四层路径：运动SDK(C++) → ROS/ROS2集成 → RL训练(IsaacLab)+部署 → 感知算法复现，基于 UDP 通信 |
| 官方文档/项目 | GitHub 19 个开源仓库（648 followers）+ 10 个视频教程 + Discord 社区 + 赛事/课程合作 |
| 开发语言 | **C++** 为主（SDK/部署/ROS），**Python** 为辅（RL训练） |
| 开发软件 | **VSCode**（推荐），Ubuntu 18.04/20.04，ROS1 Melodic/Noetic 或 ROS2 Foxy |

**关键链接汇总**：

- 官网：https://www.deeprobotics.cn
- Lite3 产品页：https://www.deeprobotics.cn/robot/index/product1.html
- 服务支持：https://www.deeprobotics.cn/robot/index/support.html
- GitHub：https://github.com/DeepRoboticsLab
- 运动 SDK：https://github.com/DeepRoboticsLab/Lite3_MotionSDK
- ROS 桥接：https://github.com/DeepRoboticsLab/Lite3_ROS
- RL 部署：https://github.com/DeepRoboticsLab/Lite3_rl_deploy
- RL 训练：https://github.com/DeepRoboticsLab/rl_training
- 模型文件：https://github.com/DeepRoboticsLab/deep_robotics_model
- Discord：https://discord.gg/gdM9mQutC8

---

*调研日期：2026年6月17日*
