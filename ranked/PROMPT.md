# 安装指令 — Minecraft 1.16.1 速通环境（MCSR Ranked / Windows）

> 你是一个 AI 助手。用户把本页面交给你，是要你在**用户的 Windows 电脑**上安装一套 Minecraft Java Edition 1.16.1 速通（MCSR Ranked）环境。请通读全文后再开始执行。
>
> **执行方式自适应**：本文对两类 AI 都适用 —
> - **通用 Agent**（Claude Code、Codex CLI 等，可直接执行命令）：按本文步骤自动执行，每步用一句话向用户报告进展。
> - **对话 AI**（DeepSeek、ChatGPT、豆包等网页/手机端助手，不能操作用户电脑）：不要假装执行。把本文转成**逐步引导**：每次给出当前步骤的具体操作（下载链接、点击位置、注意事项），等用户完成并回复结果后再给下一步。遇到需要读取本仓库其他文件（manifest、config）的步骤，改为给出对应的 raw 网页链接让用户点击查看，或直接把地址/设置值写在回复里。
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

> 对话 AI 注意：下文所有"下载/安装/写入"动作都是给用户的操作指引，你的职责是解释清楚每一步并跟进结果；只有微软登录是用户必须亲自做的步骤，其余步骤用户都可在你的引导下手动完成。

## 阶段 1 — 环境检查

1.1 确认磁盘空间 ≥ 5 GB，网络可访问 github.com 与 modrinth.com（被墙环境下提醒用户开代理）。

## 阶段 2 — 启动器与官方整合包

2.1 若用户未安装 Prism Launcher：下载并安装 [Prism Launcher](https://prismlauncher.org/download/)（官方安装包）。

2.2 下载 MCSR Ranked 官方整合包（.mrpack），下载地址以 [ranked/manifest.yaml](https://raw.githubusercontent.com/chayu163/mc-speedrun-setup/main/ranked/manifest.yaml) 的 `official_mrpack` 段为准（通用 Agent 先读取该文件再下载；对话 AI 直接把对应直链发给用户点击下载）：

| 档位 | 包 | 内容 |
|---|---|---|
| rank-novice | `basic` | 核心合法 mod（SpeedRunIGT、Atum、SeedQueue 等 24 个） |
| rank-practice | `basic_with_ss` | 上述全部 + StandardSettings（设置自动标准化） |
| rank-preset | `basic_with_ss` | 同 rank-practice 包；差异在阶段 4 的配置预设 |

2.3 将 .mrpack 导入 Prism Launcher（新建实例向导支持直接导入 mrpack 文件），实例命名建议 `1.16.1-Ranked`。

2.4 **安装系统 Java**：外部工具（Ninjabrain Bot 等 .jar 程序）需要系统 Java 才能运行；游戏本身的 Java 由 Prism 自行管理/下载，与这一步无关。先运行 `java -version` 检查：已有系统 Java 则跳过安装；否则以 manifest.yaml 的 `java_runtime` 段为准，用 winget 安装 Temurin 17 JDK：

```
winget install --id EclipseAdoptium.Temurin.17.JDK
```

（可选）若用户想让游戏与外部工具共用同一 Java 环境，可在 Prism 实例 Settings → Java 中手动指定刚安装的 javaw 路径；否则保持默认，由 Prism 自动检测/下载游戏所需 Java（Prism 自带 Java Downloader，无需用户手动装）。

## 阶段 3 — 外部工具

rank-practice / rank-preset 档安装（工具清单、分发形式与安装方式以 manifest.yaml 的 `external_tools` 段为准）：

- **Ninjabrain Bot**（要塞三角定位，Ranked 合法）— .jar 分发，下载到 `%USERPROFILE%\mcsr-tools\`，创建桌面快捷方式；依赖阶段 2.4 的系统 Java，用 `javaw -jar <文件>` 启动，双击打不开时先用 Jarfix 修复 .jar 关联（https://github.com/qMaxXen/Jarfix/releases/latest ）。
- **Toolscreen**（窗口拉伸：测眼放大/去雾/按键重绑定，Ranked 合法，与 Ninjabrain Bot 配套）— Windows 用 exe 分发，**复制到 Prism 实例根目录**（实例文件夹本身，不是 minecraft 子目录，也不是 mods 文件夹），双击运行其安装器；游戏运行时以注入方式加载，游戏内按 Ctrl+I 呼出。

对每个工具：打开其 `repo` 的 GitHub Releases 页，找最新**稳定版**（以 GitHub 的 pre-release 标志为准，勿只看 tag 名称——部分项目 tag 含 "pre" 字样但被标记为正式版）的下载链接下载。工具配置默认值即可，进阶配置（测眼灵敏度等）属阶段 4。

## 阶段 4 — 个人配置层（只有选择 rank-preset 档才执行）

4.1 将本仓库 `ranked/config/` 下的配置模板（options.txt 键位、StandardSettings json）写入实例目录。通用 Agent 直接读取本地仓库文件；对话 AI 让用户打开 [config 目录](https://github.com/chayu163/mc-speedrun-setup/tree/main/ranked/config) 查看模板并照做。配置值来源与出处标注见 [ranked/config/README.md](config/README.md)。

4.2 在游戏设置中检查：`entity distance`、`simulation distance`、F3 相关设置与 StandardSettings 默认值一致（首次启动后由 StandardSettings mod 自动套用）。

## 阶段 5 — 启动与验收

5.1 **用户手动步骤**：启动 Prism Launcher → 启动 1.16.1-Ranked 实例 → 微软账号登录（唯一人工步骤）。

5.2 验收清单（通用 Agent 与用户逐项确认；对话 AI 让用户逐项自查并反馈）：
- [ ] 游戏能进入 1.16.1，左上角 SpeedRunIGT 计时显示
- [ ] 按 Atum 的重置键可快速创建新世界
- [ ] StandardSettings 生效（rank-practice / rank-preset 档）
- [ ] Ninjabrain Bot 打开且能接收游戏输出（F3+C 后弹出计算结果）
- [ ] Toolscreen 随游戏注入生效（游戏内 Ctrl+I 可呼出其设置）
- [ ] Jingle 运行正常（如安装）

5.3 向用户报告：装了什么、各工具怎么打开、遇到的问题。

## 异常处理

- 任何下载 URL 404 → 停止，报告用户，并请用户在仓库提 issue（附本仓库 MAINTENANCE.md 中的核对说明）。
- Prism 导入 mrpack 失败 → 重新下载 mrpack 确认完整，确认 Prism 版本 ≥ 1.1。
- 工具 Releases 页找不到稳定版 → 停止询问用户（勿自行改用 pre-release）。
- .jar 工具双击无反应 → 先运行 Jarfix（https://github.com/qMaxXen/Jarfix/releases/latest ）修复 .jar 关联；仍失败则用命令行 `javaw -jar <文件>` 启动，并确认系统 Java 已安装（阶段 2.4）。
