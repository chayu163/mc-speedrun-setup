# 安装指令 — Minecraft 1.16.1 速通环境（MCSR Ranked / Windows）

> 你是一个 AI 编码助手。用户把本页面交给你，是要你在**用户的 Windows 电脑**上安装一套 Minecraft Java Edition 1.16.1 速通（MCSR Ranked）环境。请通读全文后再开始执行。
>
> 本指令引用的全部 mod 均来自 MCSR Ranked 官方整合包与社区合法 mod 源（[legal-mods](https://github.com/mcsr-legal-mods/legal-mods)）；安装完成后请提醒用户：参加 Ranked 对局时使用官方客户端规则。

## 开始前：向用户确认两件事

1. **安装档位**（多选一，逐级叠加）：
   - `novice` — 最小可玩：官方整合包 Basic 档 + 计时 mod
   - `practice` — 标准练习环境：Basic+w-SS 档（含 StandardSettings）+ 外部工具
   - `competitive` — 贴近高水平玩家：RSG 全量包 + 外部工具 + 顶流配置值
2. **此机器上是否已有 Minecraft 正版账号并已安装过官方启动器？**（决定后面步骤是否跳过）

只有微软账号登录必须由用户手动完成，其余全部由你（agent）执行。执行中每完成一步，用一句话向用户报告进展；遇到与本文不符的情况，停下询问用户，不要自行猜测。

## 阶段 1 — 环境检查

1.1 检查 Java：运行 `java -version`。Minecraft 1.16.1 需要 Java 8+（启动器自带运行时，此检查仅为提前暴露问题）。若缺失，用 `winget install Microsoft.OpenJDK.21` 或引导用户安装，然后继续。

1.2 确认磁盘空间 ≥ 5 GB，网络可访问 github.com 与 modrinth.com（被墙环境下提醒用户开代理）。

## 阶段 2 — 启动器与官方整合包

2.1 若用户未装启动器：下载并安装 [Prism Launcher](https://prismlauncher.org/download/)（官方安装包）。

2.2 下载 MCSR Ranked 官方整合包（.mrpack）。档位对应：

| 档位 | 包 | 内容 |
|---|---|---|
| novice / practice | Basic（或 Basic+w-SS，practice 推荐） | 核心合法 mod（SpeedRunIGT、Atum、SeedQueue 等 24 个，practice 档含 StandardSettings） |
| competitive | RSG 全量包 | 上述全部 + 顶流常用 mod |

包的下载地址与文件清单以 [ranked/1.16.1/manifest.yaml](ranked/1.16.1/manifest.yaml) 为准（agent 应先读取该文件再下载；manifest 中每条含官方源 URL 与 sha256，下载后必须校验，校验失败即停止并报告用户）。

2.3 将 .mrpack 导入 Prism Launcher（新建实例向导支持直接导入 mrpack 文件），实例命名建议 `1.16.1-Ranked`。

## 阶段 3 — 外部工具

按档位安装（下载地址以 manifest.yaml 的 `external_tools` 段为准）：

- **Ninjabrain Bot**（要塞三角定位，Ranked 合法）：从其 GitHub Releases 下载 jar 或 exe。
- **Jingle**（DuncanRuns 版，重置/多实例管理，Ranked 合法）：从其 GitHub Releases 下载。Windows 上作为多实例/宏层的统一入口。
- practice / competitive 档还需要：Toolscreen 等练习辅助 mod（若 manifest 中列出）。

外部工具均为独立程序，安装 = 下载到固定目录（建议 `%USERPROFILE%\mcsr-tools\`）+ 创建桌面快捷方式。

## 阶段 4 — 个人配置层（competitive 档）

4.1 将本仓库 `ranked/1.16.1/config/` 下的配置模板（options.txt 键位、StandardSettings json）写入实例目录。配置值来源与出处标注见 [ranked/1.16.1/config/README.md](ranked/1.16.1/config/README.md)。

4.2 在游戏设置中检查：`entity distance`、`simulation distance`、F3 相关设置与 StandardSettings 默认值一致（首次启动后由 StandardSettings mod 自动套用）。

## 阶段 5 — 启动与验收

5.1 **用户手动步骤**：启动 Prism → 启动 1.16.1-Ranked 实例 → 微软账号登录（唯一人工步骤）。

5.2 验收清单（agent 与用户逐项确认）：
- [ ] 游戏能进入 1.16.1，左上角 SpeedRunIGT 计时显示
- [ ] 按 Atum 的重置键可快速创建新世界
- [ ] StandardSettings 生效（practice/competitive 档）
- [ ] Ninjabrain Bot 打开且能接收游戏输出
- [ ] Jingle 运行正常（如安装）

5.3 向用户报告：装了什么、各工具怎么打开、遇到的问题。

## 异常处理

- 任何下载校验失败 / URL 404 → 停止，报告用户，并请用户在仓库提 issue（附本仓库 MAINTENANCE.md 中的核对说明）。
- Prism 导入 mrpack 失败 → 确认 mrpack 文件完整（sha256），确认 Prism 版本 ≥ 1.1。
- Java 版本冲突 → 1.16.1 使用 Java 8，Prism 实例设置中可指定运行时。
