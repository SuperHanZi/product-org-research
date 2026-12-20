# Google 研究报告版本演进账本（CHANGELOG）

摘要：记录 Google（Gemini、Search AI Mode 与 Antigravity）组织研究报告自 v0.1.0 至 v0.4.0 的增新不删旧演进轨迹、修正要点与证据升级记录。

> **治理原则**：`Append-Only`（增新不删旧）。历史快照永久冻结于 `editions/` 目录，绝不覆盖或删除旧版原件。

## [v0.4.0] — 2026-12-20（北京时间）

- **快照文件**：[editions/v0.4.0_2026-12-20.md](editions/v0.4.0_2026-12-20.md)
- **类型**：`MINOR`（补齐第五大真实一级部门 `K&I`、深挖 `Search AI Mode` 与 `Gemini Notebook` 跨部门联通逻辑）
- **核心新增与修正**：
  - 将 Google 真实组织版图从四条柱子升级为**五大真实一级部门（Product Areas）**：补齐 **`Knowledge & Information（K&I）`**（SVP Nick Fox，2024-10-17 接棒 Prabhakar Raghavan；VP Liz Reid 掌管搜索；VP/GM Vidhya Srinivasan 掌管 Ads & Commerce，守住 2025 年 2,947 亿美元 / 73.2% 广告现金牛）。
  - 升级两张 Mermaid 图（`flowchart TD` 五大部门与跨部门边、`flowchart LR` 2,947 亿美元广告 + 587 亿美元云双现金牛加自研 TPU 飞轮）。
  - 新增第 3 章专项分析：2024-10-17 剥离 `Gemini App` 的创新者窘境解耦；`SGE` → `AI Overviews` → `AI Mode`（`g.ai`，2026-05 月活破 10 亿、嵌入 `Antigravity` 即时生成 UI、2026-11 升级 `Gemini 4 Hydrogen` 与 `Personal Intelligence`）；`Google Ads` 向 `AI Max` 与美国 `Multiturn Ads`（多轮对话广告，赞助与自然商品点击率基本持平）演进。
  - 从认知状态机互补、`K&I` × `Google Labs` 跨部门可携式上下文资产层、以及广告漏斗 vs 订阅漏斗损益表防火墙三层剖析 **`Search AI Mode` 联通 `Gemini Notebook`（原 `NotebookLM`，2026-07-16 更名并配备安全云端计算机）** 的底层逻辑。
  - 扩展 2027–2028 五项演进预判与待观察项收口。

## [v0.3.0] — 2026-12-20（北京时间）

- **快照文件**：[editions/v0.3.0_2026-12-20.md](editions/v0.3.0_2026-12-20.md)
- **类型**：`MINOR`（新增四大真实部门图纸、云计算营收与自研 TPU 硬件飞轮、跨巨头大分化分析）
- **核心新增与修正**：
  - 彻底取消 `v0.2.0` 中临时命名的“产品线 A / B”，还原 Alphabet / Google 四大真实一级部门（`Google DeepMind`、`Google Labs & Gemini App`、`Google Cloud`、`AI & Technical Infrastructure`）并补充 Mermaid `flowchart TD` 图纸。
  - 新增 **Google Cloud 营收引擎与 TPU 硬件飞轮**章节：依据 Alphabet 2025 Form 10-K（2026-02-05 提交）披露 Google Cloud FY2025 营收 587 亿美元、营业利润 139 亿美元（利润率 23.7%），梳理 Amin Vahdat 统领的 TPU v6 Trillium / v7 Ironwood 与 Anthropic 最高 100 万颗 TPU 合作及四重提升效应，并补入 Mermaid `flowchart LR` 飞轮图。
  - 专项解答读者批注：解释 iPhone Gemini App 看不到 `Agent` 标签页的原因（2026-12-14 首发仅限美、加、澳、韩四国且分批灰度，排除英国/EEA）。
  - 扩展 2026 五大巨头“消费级主动智能体 vs 开发者/创造者工作台”双轨大分化全景对照（Meta `Muse`、Anthropic `Claude Duet / Code`、OpenAI `Codex`、SpaceXSI `Grok / Cursor`）。
  - 统一术语规范：AI `Agent` 全文统一译为**“智能体”**，标题下新增 `summary-first` 百字摘要。

## [v0.2.0] — 2026-12-19（北京时间）

- **快照文件**：[editions/v0.2.0_2026-12-19.md](editions/v0.2.0_2026-12-19.md)
- **类型**：`MINOR`（一手信源核实与组织结构修正）
- **核心新增与修正**：
  - 通过 `curl` 抓取 Google 官方博客、Google Developers Blog、GitHub API、Axios 与 Wikipedia，将 `v0.1.0` 中大量待核实项升级为 `✅ 一手/权威来源已核实`。
  - **关键勘误**：指出 Antigravity 产品页并未自述“由 DeepMind 开发”，真正坐实归属的是 Google I/O 2026 官方文章署名（Varun Mohan + Logan Kilpatrick）。
  - 从“两套班底”修正为“三套班底”（彼时暂用“产品线 A/B”编号区分 Google Labs 与开发者工具团队）。
  - 补入 2026-08-06 Hassabis 卸任 DeepMind CEO 转任 Chairman、Koray Kavukcuoglu 以 SVP 直报 Pichai、Jeff Dean 离职创业等关键反向信号，以及 Windsurf 24 亿美元技术授权背景。

## [v0.1.0] — 2026-12-19（北京时间）

- **快照文件**：[editions/v0.1.0_2026-12-19.md](editions/v0.1.0_2026-12-19.md)
- **类型**：初始冻结版（`Initial Snapshot`）
- **核心内容**：
  - 基于 `google-gemini/gemini-cli` README、2026-05-19 迁移公告（Dmitry Lyalin + Taylor Mullen 署名）与 Antigravity CLI 产品页建立初版组织分析。
  - 提出“研究线（DeepMind）vs 产品线”双套班底初稿，并将待核实项单独列出（已保留历史原貌，未作事后篡改）。
