# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 这个仓库是什么

没有代码 — 这是一个**内容仓库**，两种产出共享一处：

1. **安装链路**：`ranked/PROMPT.md` 是用户粘给任意 AI 的安装指令，通过 GitHub raw 链接分发。目标是让 agent 在用户的 Windows 电脑上装出 Minecraft 1.16.1 MCSR Ranked 速通环境（Prism Launcher + 官方 mrpack + 外部工具）。
2. **中文速通百科**：`ranked/modules/` 按游戏流程分模块（Overworld / Nether / Bastion / Fortress / Stronghold / End），`ranked/SUMMARY.md` 是机器索引。

同时面向人和 AI 写作 — 对话 AI（DeepSeek/ChatGPT/豆包）只能逐步引导用户手动操作，因此文档里引用仓库文件必须给 raw/GitHub 绝对链接，不能只写相对路径。

## 核心约束：manifest 是唯一事实源

`ranked/manifest.yaml` 持有全部下载地址与工具清单；`PROMPT.md` 只引用它。改下载源/工具清单/档位映射只改 manifest；改档位名或包映射时 PROMPT.md 与 manifest 必须同步。工具下载链接不写死版本 — agent 安装时现查 repo 的 GitHub Releases 稳定版。

## 硬性写作规范（详见 CONTRIBUTING.md）

- **宁标"尚未验证"，不可编造**：不编造技术名、玩家成绩、成功率、伤害数值；代表玩家只在有公开证据时写。
- **写原理不只写名称**；重要结论附证据链接；技术带状态标注（主流/先进/过时/实验性）。
- **区分场景**：普通 RSG 与 MCSR Ranked 适用性分开写。
- 档位体系：`rank-novice` / `rank-practice` / `rank-preset`（垂直叠加），rank-preset 与 rank-practice 同包（basic_with_ss），差异仅在 config/ 配置预设。
- 中文为主，术语/工具名保留英文。

## 提交规范

Conventional Commits：`type(scope): 中文描述`。type：feat/fix/docs/refactor/chore；scope：ranked-prompt、ranked-manifest、ranked-modules、ranked-summary、ranked-config、readme、maintenance、contributing。

## 维护入口

mod 合法性由官方源（legal-mods、MCSR-Ranked/Wiki、mods.tildejustin.dev）消化；本仓库只维护外部工具链接有效性与配置预设准确性，核对流程见 `MAINTENANCE.md`。

## 待办状态（2026-12）

- M1 安装链路待用户手动实测迭代；sha256 校验/容错/增量设计暂缓，流程跑通后再做。
- 百科仅 End 模块成文（`ranked/modules/end.md`），其余模块与 SUMMARY 各节待灌装（调研在 workspace 会话进行）。
- `rsg/` 目录、英文版为远期规划。
