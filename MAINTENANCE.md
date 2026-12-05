# 维护手册

本仓库的维护原则：**mod 层零维护**（全部引用官方源），只维护本仓库自有的增量内容。

## 需要维护的内容

| 内容 | 核对方法 | 频率 |
|---|---|---|
| `ranked/manifest.yaml` | 官方 mrpack 链接有效性、外部工具 Releases 是否有新版 | 规则变更时 + 每季度 |
| 外部工具 Releases | 对应 GitHub Releases 页面（稳定版存在即可，链接由 agent 现查） | 每季度 |
| 配置预设（config/） | 出处视频/仓库是否仍可得 | 低频 |
| 百科内容 | 见各模块文末来源链接 | 按需 |

## 合规性核对入口

- Ranked 合法 mod/外部工具名单：[mcsr-legal-mods/legal-mods](https://github.com/mcsr-legal-mods/legal-mods)
- Ranked 官方 wiki（整合包说明）：[MCSR-Ranked/Wiki](https://github.com/MCSR-Ranked/Wiki)
- 合法 mod 官方分发：[mods.tildejustin.dev](https://mods.tildejustin.dev)（元数据来自 tildejustin/mcsr-meta）

## 核对流程

1. 打开 legal-mods 与 Ranked wiki，确认合法名单有无变化。
2. 打开 manifest.yaml 中各工具 repo 的 Releases 页，确认存在最新稳定版。
3. 更新 `last_verified` 字段（sha256 校验待流程跑通后设计）。
4. 如有变化：改 manifest 一行即可，PROMPT.md 无需改动（它只引用 manifest）。

## 工具生态现状备忘（2026-12 调研结论）

- Ranked 官方 .mrpack 是 mod 层唯一事实源（Basic / Basic+w-SS / RSG 全量三档）。
- RedLime/MCSRMods 是社区 mrpack 生成器（备用参考，不作为本仓库依赖）。
- resetti / waywall 为 Linux-only，Windows 侧多实例层以 Jingle（DuncanRuns）为主。
- StandardSettings 作者为 KingContaria（contariaa），Ranked 合规 fork 为 tildejustin/standardsettings。
