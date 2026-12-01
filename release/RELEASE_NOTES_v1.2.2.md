# TradeLoom · 织脉 `v1.2.2` 正式版发布说明（DeepSeek Harness CLI 直连 & 全平台按年份分段拉取）

> **Local-First 投研复盘双链知识库 × A 股实盘投资账本 × Agent 原生交易方法论演化引擎**

- **Windows 免安装绿色便携包**：`TradeLoom-v1.2.2-win-x64.zip`（**63.17 MB**，内置独立 `Node.js` 运行时、原生无黑框 `TradeLoom.exe` 启动器、零依赖 Local MCP Stdio 桥接与标准 `SKILL.md`）
- **隐私门禁校验**：`workspace=0 files`、`symlinks=0`（严格排除一切个人笔记、实盘交割单与 API Key）
- **SHA-256 校验值**：`544f83461fb0a7d30f89946c5e4ab675e25535b6c667bba0d5ec8dfec9e2f4f0`

---

## `v1.2.2` 核心更新

### 1. 新增 DeepSeek Harness (`dsh`) 本机 CLI Agent 免 Key 直连
- 内置 CLI Agent 引擎扩充至 **17+ 款**：自动探测本机 `dsh`（`@deepseek-ai/dsh`），通过 `--profile headless --json --approval-policy never -` 与 `stdin` 无损传递超长复盘，并支持 `--patch` 自动读取 `~/.dsh/profiles/headless/cordis.patch.yml` 的 `provider` 覆写指定模型，免额外 API Key 完成凝练。

### 2. 9 大云端平台全面支持「按年份分段拉取历史」与容量扩容
- **统一按年份选择器（`syncYear`）**：所有 9 个云端同步页统一新增**「按年份拉取历史复盘」**快捷条（`全部年份` · `2026` ~ `2021` + 自定义 `YYYY` 年份），支持从近到远逐年同步，按内容哈希自动去重累加，不会覆盖往年笔记。
- **滴答清单历史拉取专项修复**：解除原本 120 篇硬编码截断，开放 `maxItems` 配置（默认 **300**，最高 **1,000** 篇），并将已完成任务改为**时间窗口分段循环**（指定年份按 **45 天/段**、全部年份按 **90 天/段**倒序追溯 **5 年**），彻底解决以往只拉到最新一年且卡在 120 篇的问题。
- **其余 8 大平台同步升级**：
  - **印象笔记**：选定年份时自动拼接官方服务端检索语法 `created:YYYY0101 -created:YYYY+10101`，避开最近 100 条挤压往年记录。
  - **Notion / 语雀 / 有道 / 飞书 / 腾讯文档 / 腾讯 ima / OneNote**：补全 `syncYear` 按年过滤、Notion/语雀分页翻页，并将单次上限统一放宽至 **300~500 篇**。

---

## Windows 便携版 30 秒上手 / 无损升级

1. 下载 `TradeLoom-v1.2.2-win-x64.zip` 并**完整解压到普通目录**（如桌面或 `D:\TradeLoom`）。
2. 双击 **`TradeLoom.exe`**，2~5 秒后自动拉起本地引擎并打开独立桌面窗口。
3. **从 `v1.0.0` / `v1.2.0` / `v1.2.1` 无损升级**：将旧版本目录下的 `workspace\` 文件夹整体复制到新版解压目录即可无损继承全部复盘、双链、实盘账本、连接器授权与交易手册。
