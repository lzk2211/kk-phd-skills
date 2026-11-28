# 论文与研究

研究状态整理于 2026-11-28。论文题名按可获得的文献记录保留。若后来简历只写了目标刊名，以有明确状态的记录或最新用户更新为准。

## 已发表

### RF-STARNet

**RF-STARNet: A Multi-Modal Lightweight Fusion Framework of UAV RF Fingerprinting Identification for Public Low-Altitude Safety**，IEEE Transactions on Vehicular Technology，2026，刘振坤第一作者。作者依次为 Zhenkun Liu、Junsheng Mu、Panhe Hu、Xing Fan、Fenghua Xu、Yin Wang。作者仓库记录 2026-08-13 上线 Early Access。DOI 为 `10.1109/TVT.2026.3721825`。[IEEE Xplore](https://ieeexplore.ieee.org/document/11646477/) · [Crossref 登记](https://api.crossref.org/works/10.1109/TVT.2026.3721825) · [官方代码](https://github.com/lzk2211/RF-STARNet)

- 问题：低信噪比条件下的无人机射频指纹识别与轻量计算。频谱分支 SARNet 建模稀疏稳态频谱模式，SSTA 时间分支建模全局自相关等时间结构，结合自适应门控、深监督和正交约束支持特征互补。
- 报告结果：DroneRFa 数据集识别准确率 81.44%，约 3.8M FLOPs。指标适用于论文的任务和实验设置。比较提升与硬件时延应查原文实验表，板端实时性能需独立实测。

### 1D-LW-ResNet

**1D-LW-ResNet: High-Efficiency UAV Detector Based on RF Signals**，ICIPNP Fall 2024，Springer CCIS vol. 2595, pp. 260–271。线上出版于 2025-08-20，刘振坤第一作者。作者依次为 Zhenkun Liu、Zhiyue Zhang、Yifei Zhang、Junsheng Mu。DOI 为 `10.1007/978-981-95-1334-5_22`。[Springer 论文页](https://link.springer.com/chapter/10.1007/978-981-95-1334-5_22) · [项目代码](https://github.com/lzk2211/1D_lw_ResNet)

- 先将二维时频表征沿时间轴聚合，保留中心频率、带宽、频块间距等频谱结构，再用轻量残差模型识别。简历记录模型 0.51 MB、计算量 0.027 GFLOPs。
- 适合用于回顾从一维频率表征到频谱与时间双分支的研究演进。特定简历曾按用户要求省略此篇，完整论文档案保留。

## 在审稿件与在研课题

| 工作 | 角色与状态 | 主题 |
|---|---|---|
| Passive Wireless Detection of Non-cooperative UAV: Challenges and Possible Directions | 第一作者，IEEE Network 稿件，最近明确记录为大修／修改中 | 围绕检测、定位、识别和部署梳理低 SNR、单信息源及地面固定节点覆盖等瓶颈，讨论轻量 DoA 与分类、多模态被动感知、被动感知与 ISAC 协作、空地协同三维感知。 |
| Energy-efficient WiFi Sensing with Lightweight Model Architecture and Low Communication Overhead | 第三作者，IEEE TMC 合作稿件，最近明确记录为大修中 | 一维 CSI 轻量感知模型，使用梯度幅值与方向一致性引导稀疏聚合，结合分层联邦学习降低计算与通信成本。 |
| STF-SBL／STF-SBLNet | 博士课题，进行中 | 围绕多源射频信号联合测向与分类，将阵列空域稀疏性和源级时频结构纳入稀疏贝叶斯框架。已有 DoA 与基于时频掩码的单源分类阶段性验证，联合多源性能、基线与消融仍需证据，深度展开属于后续路线。 |

分析 STF-SBL 时，优先检查阵列观测模型、宽带阵列流形、同角或重叠时频源的可辨识性，以及源级时频占用先验的来源、可迁移性与训练测试泄漏风险。把纯空间基线、独立分类和联合模型放在一致的观测与数据口径下。需要精确版本时查最新实验材料。

## 探索方向

- 低空数字孪生、信道知识地图（CKM）、环境感知无线网络和移动接收端的观测决策，已有调研笔记与候选问题。可思考将固定接收端的识别扩展到被动 RF 观测随位置变化的闭环评估，当前材料记录为构想与调研。
- 适合检验的博士主线是“利用可解释的信号或传播结构提升低空被动感知”。从射频识别到多源定位，再到感知节点的位置或观测决策，每一步分别论证输入能否获取、共享假设与可比较指标。
- 分析合作信道估计与非合作被动感知的可迁移性时，分别列出本方可控测量、目标未知波形、环境先验以及实测或仿真证据。
