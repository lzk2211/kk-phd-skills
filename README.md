![刘振坤 Zhenkun Liu · 无线感知研究与软硬件全栈研发 · 北京邮电大学信息与通信工程学院](assets/kk-portfolio.png)

我是**刘振坤（KK）**，北邮信通院博士研究生，研究**非合作无人机射频信号的被动感知**。我的工程实践覆盖**数学建模、信号处理与机器学习、FPGA 实时数据链路、嵌入式控制和机器人系统联调**。

**2 篇已发表第一作者论文** · **2 次作为队长获华为杯团队奖** · **2 项已公开发明专利申请**

[科研论文](#科研深度) · [全栈工程](#全栈工程) · [竞赛与专利](#竞赛与专利) · [在新聊天中调用](#在新聊天中调用) · [GitHub](https://github.com/lzk2211) · [B 站](https://space.bilibili.com/489946576)

## 六维能力雷达

![六维能力雷达。无线感知与信号处理 4，信道建模与定位 2，轻量 AI 与图像感知 4，FPGA 与实时处理 2，嵌入式与机器人 5，系统集成与验证 4。](assets/kk-capability-radar.png)

每个数值对应下面列出的**代表成果数**，便于看到不同能力落在哪些项目上。同一成果可以支撑多个方向，轴间计数各自独立。

<details>
<summary>展开雷达图的逐项依据</summary>

| 能力方向 | 数量 | 代表成果 |
|---|:---:|---|
| 无线感知与信号处理 | 4 | RF-STARNet、1D-LW-ResNet、Zynq／AD9361 雷达、2024 华为杯 SRS／CSI 定位 |
| 信道建模与定位 | 2 | 2024 华为杯少锚点 SRS／CSI 定位、2026 华为杯三维无线信道重建 |
| 轻量 AI 与图像感知 | 4 | RF-STARNet、1D-LW-ResNet、SAR／可见光配准、ROS 移动机器人视觉模块 |
| FPGA 与实时处理 | 2 | Zynq／AD9361 实时雷达原型、Altera／Quartus II FPGA 开源实验 |
| 嵌入式与机器人 | 5 | ROS／STM32 移动机器人、国创 4G 视觉遥控车、光伏仿蜘蛛机器人、救援查探机器人、OpenMV 送药小车 |
| 系统集成与验证 | 4 | Zynq／AD9361 雷达、ROS／STM32 移动机器人、国创 4G 视觉遥控车、STM32／OpenMV 送药小车 |

</details>

## 科研深度

我的研究从**低信噪比下的射频指纹识别**出发，目前延伸到**多源阵列测向与信号分类**。核心问题是接收端能提取哪些频谱、时间与空间结构，以及这些结构如何在有限算力下支撑识别和测向。

| 研究工作 | 我的贡献与证据 |
|---|---|
| **RF-STARNet** · IEEE Transactions on Vehicular Technology · 2026 · 第一作者 | 设计频谱与时间双分支，分别建模稳态频谱结构和时域自相关特征，再用自适应门控融合。在 DroneRFa 论文设置下达到 **81.44% 识别准确率、约 3.8M FLOPs**。[论文](https://doi.org/10.1109/TVT.2026.3721825) · [代码](https://github.com/lzk2211/RF-STARNet) |
| **1D-LW-ResNet** · ICIPNP / Springer CCIS · 2025 线上出版 · 第一作者 | 将二维时频表征沿时间聚合，保留中心频率、带宽和频块间距等结构，用轻量残差网络进行射频识别。[论文](https://link.springer.com/chapter/10.1007/978-981-95-1334-5_22) · [代码](https://github.com/lzk2211/1D_lw_ResNet) |
| **STF-SBL** · 博士在研 | 用空–时频稀疏贝叶斯学习研究联合测向与分类。已对到达角估计和基于时频掩码的单源分类完成阶段性验证，正在推进多源联合验证。[课题与稿件档案](references/research.md) |

## 全栈工程

**从射频采集和阵列建模，到模型训练、FPGA 处理、嵌入式 Linux、设备控制和整机验证。** 以下项目展示了我在哪些层做过研发，以及最终验证了什么。

| 代表项目 | 我做了什么 | 交付与验证 |
|---|---|---|
| **Zynq + AD9361 实时雷达** | 作为第一研发者，搭建 Chirp 收发链路，完成 Verilog 混频和 FFT、AXI DMA、FIFO／CDC、PetaLinux 配置，以及 C/C++ 和 Python 上位机联调。 | 验证距离–多普勒处理和多节点定位。1024 点 Radix-4 FFT 单核延迟记录为 **13.672 μs**。[开源工程](https://github.com/lzk2211/Zedboard_AD9361_radar) |
| **跨场景 SRS／CSI 定位** | 带队研发少锚点定位方案，以阵列空间 FFT 提取特征，用仿真预训练与真实锚点微调适配目标场景。 | 2024 华为杯团队二等奖。[代码](https://github.com/lzk2211/HUAWEI_CSI_estimation) |
| **三维无线信道重建** | 带队用 3DGS 表征几何，以 GRaF 和物理结构约束预测多径时延、角度及复增益。 | 2026 华为杯团队三等奖。[项目档案](references/projects.md#无线与信号处理) |
| **ROS + STM32 移动机器人** | 集成编码器反馈、PID 电机调速、串口通信、激光雷达、深度相机和轻量视觉模块。 | 完成树莓派 ROS 系统集成，验证建图、避障、目标点导航和视频回传。[项目档案](references/projects.md#图像机器人与嵌入式) |
| **SAR／可见光配准** | 完成真值标定，改进 D2-Net 特征学习，结合 RANSAC 做几何验证。 | 建立从异源配准到变化区域分析的处理流程。[项目档案](references/projects.md#图像机器人与嵌入式) |

## 竞赛与专利

- **无线算法** · 两届“华为杯”北京高校无线算法大赛，均任队长并参与主要研发，2024 年团队二等奖、2026 年团队三等奖。[比赛记录](references/profile-and-awards.md#竞赛与创新实践)
- **光电与机器人** · 全国大学生光电设计竞赛创意组一等奖、全国大学生机械创新设计大赛三等奖、中国国际大学生创新大赛全国铜奖。[比赛记录](references/profile-and-awards.md#竞赛与创新实践) · [教育部获奖名单](https://hudong.moe.gov.cn/srcsite/A08/s5672/202404/W020240429313050982117.pdf)
- **发明专利申请** · 一种轮腿双驱光伏六足机器人（第三发明人）、一种多功能救援侦察机器人（第四发明人），两项均已公开。[CN115571240A](https://patents.google.com/patent/CN115571240A/zh) · [CN116852390A](https://patents.google.com/patent/CN116852390A/zh)

## 在新聊天中调用

在 Codex 中输入 **`$kk-phd-skills`**，再给出要研究的问题、工程任务或学习目标。例如：

> `$kk-phd-skills` 结合 RF-STARNet 和 STF-SBL，梳理我的博士论文主线，给出能检验这条主线的最小实验。

> `$kk-phd-skills` 用我的 ROS／STM32 经验解释 VLA 的观测与动作接口，再设计一个可验证的最小 demo。

<details>
<summary>在另一台设备安装</summary>

使用有仓库访问权限的 GitHub 账号，在 Windows PowerShell 中运行：

```powershell
$codexSkillRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME 'skills' } else { Join-Path $HOME '.codex/skills' }
New-Item -ItemType Directory -Path $codexSkillRoot -Force | Out-Null
git clone https://github.com/lzk2211/kk-phd-skills.git (Join-Path $codexSkillRoot 'kk-phd-skills')
```

</details>

[技能入口](SKILL.md) · [教育与竞赛](references/profile-and-awards.md) · [论文与研究](references/research.md) · [工程与开源](references/projects.md) · [学习与分析](references/learning.md)
