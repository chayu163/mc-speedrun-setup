# mc-speedrun-setup

**把一个网址粘给你的 AI agent，它就能在你的电脑上装出一套高水平的 Minecraft 速通环境。**

本项目同时是一部面向人和 AI 的中文速通百科（Minecraft Speedrun Encyclopedia）。

## 给用户的三行说明

1. 复制下面这个链接
2. 粘贴给你的任意 AI agent（Claude Code、Codex CLI 等），说"读取这个网址并按它执行"
3. 过程中只有一步需要你手动：登录微软账号

```
https://raw.githubusercontent.com/chayu163/mc-speedrun-setup/main/ranked/PROMPT.md
```

> 当前支持：**MCSR Ranked（1.16.1）/ Windows**，三档安装（rank-novice / rank-practice / rank-preset）。macOS/Linux 请参考 [shared/manual-setup.md](shared/manual-setup.md) 手动步骤。
> RSG 独立环境与其他版本：规划中，见 [ranked/](ranked/) 与仓库路线图。

## 它能装什么

| 内容 | 来源 | 维护方 |
|---|---|---|
| 全部合法 mod（Ranked 官方整合包） | [MCSR Ranked 官方 .mrpack](https://github.com/MCSR-Ranked/Wiki) | Ranked 官方 |
| 合法 mod 分发与元数据 | [mods.tildejustin.dev](https://mods.tildejustin.dev) / [legal-mods](https://github.com/mcsr-legal-mods/legal-mods) | 社区官方 |
| 外部工具（Ninjabrain Bot、Jingle 等） | 各工具官方仓库 Releases | 本仓库编排引用 |
| 高分玩家配置预设（键位 / StandardSettings 数值） | 高分玩家公开配置 | 本仓库 |

mod 安装层完全引用官方源、零维护；本仓库的增量价值在**安装编排、外部工具、个人配置层、中文百科**。

## 仓库结构

```
MAINTENANCE.md         # 维护者核对清单与合规性检查方法
shared/                # 跨模式通用内容（Java 安装、手动步骤等）
ranked/                # MCSR Ranked 模式（官方固定 1.16.1）
  PROMPT.md            # 安装指令：用户粘给 agent 的入口
  manifest.yaml        # 安装事实源：官方 mrpack、外部工具、配置模板
  modules/             # 技术百科：Overworld / Nether / Bastion / Fortress / Stronghold / End
  SUMMARY.md           # 机器索引：每项技术一行摘要，供 agent 检索
  config/              # 高分玩家配置预设（键位 / StandardSettings）
rsg/                   # RSG（规划中）
```

## 技术百科

`ranked/modules/` 下按游戏流程分模块成文，每项技术给出：原理、操作方法、配置要求、代表玩家、优势与局限、Ranked 适用性、证据链接。无法证实的说法一律标注**尚未验证**；有争议的技术明确标注争议点。

详见 [ranked/SUMMARY.md](ranked/SUMMARY.md)。

## 维护

mod 合法性由官方源消化，本仓库只需维护：外部工具链接有效性、个人配置层准确性。核对方法见 [MAINTENANCE.md](MAINTENANCE.md)。

## 贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md) — 核心原则：本仓库同时面向人和 AI agent 写作，内容宁可标注"尚未验证"，不可编造。

## License

百科内容 CC BY-SA 4.0；安装编排与脚本 MIT。
