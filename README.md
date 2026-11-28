# KK 博士档案

一个面向刘振坤的 Codex Skill。把北邮信通院博士阶段的科研、工程和学习背景带到新聊天中，用于科研分析、项目复盘、职业讨论和跨领域学习。

## 使用

将本仓库克隆到 Codex 用户技能目录下的 `kk-phd-skills` 文件夹。在 Windows PowerShell 中可以运行：

```powershell
$codexSkillRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME 'skills' } else { Join-Path $HOME '.codex/skills' }
New-Item -ItemType Directory -Path $codexSkillRoot -Force | Out-Null
git clone https://github.com/lzk2211/kk-phd-skills.git (Join-Path $codexSkillRoot 'kk-phd-skills')
```

在新的 Codex 聊天中输入 `$kk-phd-skills`，再说明当前任务。克隆私有仓库时使用有权限的 GitHub 账号。

- `$kk-phd-skills 结合我做过的 RF-STARNet 和 STF-SBL，分析博士论文如何串成主线，给出能检验这条主线的最小实验。`
- `$kk-phd-skills 假设我想从无线感知入门 VLA，用我做过的 ROS/STM32 项目解释能迁移什么，再设计一个可验证的最小 demo。`
- `$kk-phd-skills 我在准备通信算法实习，帮我从两届华为杯、无线感知论文和 FPGA 平台里选最能证明匹配度的经历。`

## 内容与更新

[SKILL.md](SKILL.md) 定义调用方式。资料分为[教育与竞赛](references/profile-and-awards.md)、[论文与研究](references/research.md)、[工程与开源](references/projects.md)及[学习与分析方法](references/learning.md)。

更新时修改对应条目，保留事实来源和核对日期。论文按发表、在审或研究进行中的真实状态更新，比赛保留组别、级别和个人角色。仓库只保存整理后的档案。
