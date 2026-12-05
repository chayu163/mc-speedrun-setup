# 安装指令 — Minecraft 1.16.1 速通环境（MCSR Ranked / Windows）

> 你是一个 AI 助手。用户把本页面交给你，是要你在**用户的 Windows 电脑**上安装一套 Minecraft Java Edition 1.16.1 速通（MCSR Ranked）环境。请通读全文后再开始执行。
>
> 本指令引用的全部 mod 均来自 MCSR Ranked 官方整合包与社区合法 mod 源（[legal-mods](https://github.com/mcsr-legal-mods/legal-mods)）；安装完成后请提醒用户：参加 Ranked 对局时使用官方客户端规则。

## 开始前：向用户确认

1. **安装档位**（给出简单选择建议，多选一，逐级叠加）：
   - `rank-novice` — 最小可玩：官方整合包 Basic 档
   - `rank-practice` — 标准练习环境：Basic+w-SS 档（含 StandardSettings）+ 外部工具
   - `rank-preset` — 贴近高水平玩家：标准练习环境 + 高分玩家配置预设
2. **是否排除某些工具？** 根据工具用途给出简单选择建议，让用户决定安装哪些组件（决定阶段 3 哪些步骤跳过）。
3. **获得最终许可**：介绍本档位将会安装哪些组件，询问用户确认后才开始执行。

执行中每完成一步，用一句话向用户报告进展；遇到与本文不符的情况，停下询问用户，不要自行猜测。

## 阶段 1 — 环境检查

1.1 确认磁盘空间 ≥ 5 GB，网络可访问 github.com 与 modrinth.com（被墙环境下提醒用户开代理）。

## 阶段 2 — 启动器与官方整合包

2.1 若用户未安装 Prism Launcher：下载并安装 [Prism Launcher](https://prismlauncher.org/download/)（官方安装包）。

2.2 下载 MCSR Ranked 官方整合包（.mrpack），下载地址以 [ranked/manifest.yaml](manifest.yaml) 的 `official_mrpack` 段为准（先读取该文件再下载）：

| 档位 | 包 | 内容 |
|---|---|---|
| rank-novice | `basic` | 核心合法 mod（SpeedRunIGT、Atum、SeedQueue 等 24 个） |
| rank-practice | `basic_with_ss` | 上述全部 + StandardSettings（设置自动标准化） |
| rank-preset | `basic_with_ss` | 同 rank-practice 包；差异在阶段 4 的配置预设 |

2.3 将 .mrpack 导入 Prism Launcher（新建实例向导支持直接导入 mrpack 文件），实例命名建议 `1.16.1-Ranked`。

## 阶段 3 — 外部工具

rank-practice / rank-preset 档安装（工具清单以 manifest.yaml 的 `external_tools` 段为准）：

对每个工具：打开其 `repo` 的 GitHub Releases 页，找最新**稳定版**（不要 pre-release）的下载链接，下载到 `%USERPROFILE%\mcsr-tools\`，创建桌面快捷方式。

- **Ninjabrain Bot**（要塞三角定位，Ranked 合法）
- **Jingle**（DuncanRuns 版，重置/多实例管理，Ranked 合法）— Windows 上作为多实例/宏层的统一入口

## 阶段 4 — 个人配置层（只有选择 rank-preset 档才执行）

4.1 将本仓库 `ranked/config/` 下的配置模板（options.txt 键位、StandardSettings json）写入实例目录。配置值来源与出处标注见 [ranked/config/README.md](config/README.md)。

4.2 在游戏设置中检查：`entity distance`、`simulation distance`、F3 相关设置与 StandardSettings 默认值一致（首次启动后由 StandardSettings mod 自动套用）。

## 阶段 5 — 启动与验收

5.1 **用户手动步骤**：启动 Prism Launcher → 启动 1.16.1-Ranked 实例 → 微软账号登录（唯一人工步骤）。

5.2 验收清单（agent 与用户逐项确认）：
- [ ] 游戏能进入 1.16.1，左上角 SpeedRunIGT 计时显示
- [ ] 按 Atum 的重置键可快速创建新世界
- [ ] StandardSettings 生效（rank-practice / rank-preset 档）
- [ ] Ninjabrain Bot 打开且能接收游戏输出
- [ ] Jingle 运行正常（如安装）

5.3 向用户报告：装了什么、各工具怎么打开、遇到的问题。

## 异常处理

- 任何下载 URL 404 → 停止，报告用户，并请用户在仓库提 issue（附本仓库 MAINTENANCE.md 中的核对说明）。
- Prism 导入 mrpack 失败 → 重新下载 mrpack 确认完整，确认 Prism 版本 ≥ 1.1。
- 工具 Releases 页找不到稳定版 → 停止询问用户（勿自行改用 pre-release）。
