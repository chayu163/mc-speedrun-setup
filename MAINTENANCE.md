# 维护手册

本仓库的维护原则：**mod 层零维护**（全部引用官方源），只维护本仓库自有的增量内容。

## 需要维护的内容

| 内容 | 核对方法 | 频率 |
|---|---|---|
| `ranked/1.16.1/manifest.yaml` | 官方 mrpack 与外部工具的 Releases 是否有新版/失效 | 规则变更时 + 每季度 |
| 外部工具下载链接与 sha256 | 对应 GitHub Releases 页面 | 每季度 |
| 个人配置层（config/） | 出处视频/仓库是否仍可得 | 低频 |
| 百科内容 | 见各模块文末来源链接 | 按需 |

## 合规性核对入口

- Ranked 合法 mod/外部工具名单：[mcsr-legal-mods/legal-mods](https://github.com/mcsr-legal-mods/legal-mods)
- Ranked 官方 wiki（整合包说明）：[MCSR-Ranked/Wiki](https://github.com/MCSR-Ranked/Wiki)
- 合法 mod 官方分发：[mods.tildejustin.dev](https://mods.tildejustin.dev)（元数据来自 tildejustin/mcsr-meta）

## 核对流程

1. 打开 legal-mods 与 Ranked wiki，确认合法名单有无变化。
2. 逐一打开 manifest.yaml 中的下载 URL，确认可达、版本未失效。
3. 重新计算 sha256，更新 `last_verified` 字段。
4. 如有变化：改 manifest 一行即可，PROMPT.md 无需改动（它只引用 manifest）。

## 工具生态现状备忘（2026-12 调研结论）

- Ranked 官方 .mrpack 是 mod 层唯一事实源（Basic / Basic+w-SS / RSG 全量三档）。
- RedLime/MCSRMods 是社区 mrpack 生成器（备用参考，不作为本仓库依赖）。
- resetti / waywall 为 Linux-only，Windows 侧多实例层以 Jingle（DuncanRuns）为主。
- StandardSettings 作者为 KingContaria（contariaa），Ranked 合规 fork 为 tildejustin/standardsettings。
