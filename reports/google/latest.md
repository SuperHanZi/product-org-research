# Gemini 家族、Search AI Mode 与 Antigravity：Google 五大真实一级部门、双现金牛飞轮与 2026 智能体大分化

摘要：还原 Google 五大真实一级部门与搜索广告加云计算双现金牛飞轮，深挖 Search AI Mode 联通 Gemini Notebook 的跨部门逻辑与智能体演进。

> **版本号**：v0.4.0（正式发布日期：2026-12-20，北京时间）
> **历史版本**：[v0.1.0](editions/v0.1.0_2026-12-19.md) ｜ [v0.2.0](editions/v0.2.0_2026-12-19.md) ｜ [v0.3.0](editions/v0.3.0_2026-12-20.md)
> **研究方法**：组织感知的产品研究法（[product-org-analysis v0.4.1](../../skills/product-org-analysis/SKILL.md)）
> **核心命题**：产品是人做出来的，人归属到组织的某个真实部门/机构。功能是“果”，组织、汇报线与商业变现是“因”。
> **本版核心增量（v0.4.0）**：补齐 Alphabet 第一大现金牛一级部门 **Knowledge & Information（K&I：Search、Ads、Geo 与 Commerce，2025 广告营收 2,947 亿美元）**，将组织版图从四条柱子升级为**五大真实一级部门**；专项拆解 **Google Search 与 Google Ads 从关键词竞价到 `AI Mode`（月活破 10 亿）与多轮对话广告的演进**；从认知状态机、跨部门协同与损益表防火墙三层剖析 **`Search AI Mode` 联通 `Gemini Notebook`（原 `NotebookLM`）的底层逻辑**，并更新 2027–2028 演化预判。

---

## 0. 结论速览

| 核心问题 | 组织与商业视角的答案 | 证据强度 |
| :--- | :--- | :--- |
| Google AI 生态有哪几大真实一级部门？ | **五条柱子**：`Knowledge & Information (K&I)`、`Google DeepMind`、`Google Labs & Gemini App`、`Google Cloud`、`AI & Technical Infrastructure` | ✅ 一手/权威来源已核实 |
| 传统 Google Search 与 Google Ads 归谁管？ | 2024-10-17 Sundar Pichai 重组 `K&I`（将 `Gemini App` 剥离并入 DeepMind、将 `Assistant` 设备端划归 `Platforms & Devices`），任命 **Nick Fox** 为 `K&I` SVP（接棒转任 Chief Technologist 的 Prabhakar Raghavan）；旗下 **Liz Reid**（VP, Google Search）掌管搜索，**Vidhya Srinivasan**（VP/GM, Ads & Commerce）掌管广告、购物与支付产品，协同首席商务官 Philipp Schindler 领导的全球商务组织（GBO）守住 **2025 年 2,947 亿美元（占集团总营收 73.2%）** 广告现金牛 | ✅ 一手公告 + SEC 10-K |
| `Search AI Mode` 是什么？广告怎么变？ | 2025-03 上线的全能对话与并发扇出检索模式（入口含 `g.ai`），**2026-05 I/O 宣布月活破 10 亿**，2026-11 升级默认模型至 **`Gemini 4 Hydrogen`**；平均提问长度达传统搜索 **3 倍**，催生 **`AI Max`** 与 **`Ads in AI Mode`（含美国上线多轮追问广告 Multiturn Ads，赞助与自然商品列表点击率已基本持平）** | ✅ 一手官方博客 |
| 为什么 `Search AI Mode` 要与 `Gemini Notebook` 联通？ | `Gemini Notebook`（Google Labs 孵化，2026-07-16 由 `NotebookLM` 更名，超 3,000 万用户、60 万+ 机构，内置可原生跑代码的安全云端计算机）被定位为横跨 `K&I`（`Search AI Mode`）与 `Google Labs`（`Gemini App`）的**跨部门可携式上下文资产层**——前端靠 `AI Mode` 全网扇出探索并赚取多轮广告收入，后端沉淀入无广告私密 `Notebook` 驱动 `Google AI Pro / Ultra` 与 `Workspace` 付费订阅 | ✅ 一手公告 / ⚠️ 组织与损益推演 |
| 训练硬件（TPU）归谁？第二盈利引擎是谁？ | 由 `AI & Technical Infrastructure`（Amin Vahdat）统一建群与自研芯片，与 `Google Cloud` 共享底座；**Google Cloud 2025 营收 587 亿美元、营业利润 139 亿美元（23.7%）**，与 `K&I` 广告共同构成双现金牛飞轮 | ✅ SEC 10-K / Wikipedia |
| 为什么 iPhone Gemini App 里看不到 `Agent` 标签页？ | 2026-12-14 发布的 `Agent` 标签页首发**仅限美、加、澳、韩四国**且分批灰度，排除英国/欧洲经济区（EEA）及大中华区（预计 2027 年初扩围） | ✅ 官方博客脚注 |
| 为什么 Gemini CLI 消费线退场？ | 它是 **Google Cloud** 旗下的开发者工具，2026-06-18 把免费与个人订阅用户让渡给 DeepMind 的 `Antigravity CLI`，仅保留 Google Cloud 企业授权 | ✅ 一手迁移公告 |
| 2026 行业大分化趋势如何？ | 中美五大头部玩家全线分化为**消费级主动智能体**（Gemini Agent / Meta Muse / Claude Duet / ChatGPT / Grok）vs **开发者与重度创造者工作台**（Antigravity / Claude Code / Codex / Grok Build + Cursor） | ✅ 多源核实 |

> [!IMPORTANT]
> **从“产品线 A/B”→“四条柱子”→“五条柱子”的持续修正**：`v0.2.0` 曾用“产品线 A / B”作临时编号，`v0.3.0` 将其替换为四大真实一级部门（补充了 `Google Cloud` 与 `AI & Technical Infrastructure`）。本版 `v0.4.0` 进一步补齐此前遗漏的 Alphabet 第一大盈利支柱 **`Knowledge & Information (K&I)`**——只有把 **2,947 亿美元的搜索广告基本盘** 也画进同一张图里，才能看懂为什么 Google 在 2024 年 10 月要把 `Gemini App` 从 `K&I` 剥离，又为什么 `Search AI Mode` 在 2026 年反向同时挂载 DeepMind 的 `Antigravity` 与 Google Labs 的 `Gemini Notebook`。

---

## 1. Google 五大真实一级部门官方图纸

在 **Alphabet & Google CEO Sundar Pichai** 之下，支撑 Google AI 产品生态与现金流运转的是 **五大真实一级部门（Product Areas）**；其中 **Demis Hassabis** 自 2026 年 8 月 6 日起兼任 Google DeepMind Chairman 与 Alphabet 首席科学家：

```mermaid
flowchart TD
    CEO["Alphabet / Google CEO: Sundar Pichai (Chief Scientist: Demis Hassabis)"]

    subgraph P0["1. Knowledge and Information / K and I (搜索、广告、地图与商业现金牛部)"]
        KI_LEAD["Nick Fox (SVP, K and I, 2024-10 接棒 Prabhakar Raghavan)"]
        KI_SRCH["Liz Reid (VP, Google Search): Search / AI Overviews / AI Mode (g.ai, 月活破 10 亿)"]
        KI_ADS["Vidhya Srinivasan (VP and GM, Ads and Commerce): Google Ads / AI Max / 多轮广告 (集团广告 2947 亿美元)"]
        KI_GEO["Geo (Google Maps) / Google Shopping / Search Labs 实验桥"]
        KI_LEAD --> KI_SRCH
        KI_LEAD --> KI_ADS
        KI_LEAD --> KI_GEO
    end

    subgraph P1["2. Google DeepMind (前沿模型与原生智能体平台部)"]
        DM_LEAD["Koray Kavukcuoglu (SVP, 直报 Pichai) / Lila Ibrahim (COO)"]
        DM_PROD1["Gemini 模型家族 (1.0 -> 3.5 -> 4 Argon / Helium / Hydrogen / Neon / Live)"]
        DM_PROD2["多模态与科学模型 (Gemma / Veo / Imagen / Lyria / Genie)"]
        AGY_LEAD["Varun Mohan (Director SWE, 原 Windsurf CEO) / Logan Kilpatrick (MTS)"]
        AGY_PROD["Google Antigravity (2.0 App / CLI agy / IDE / SDK / 插件)"]
        DM_LEAD --> DM_PROD1
        DM_LEAD --> DM_PROD2
        DM_LEAD --> AGY_LEAD
        AGY_LEAD --> AGY_PROD
    end

    subgraph P2["3. Google Labs and Gemini App (消费级 AI 与跨端知识孵化部)"]
        LAB_LEAD["Josh Woodward (VP, Google Labs, Gemini app and AI Studio)"]
        LAB_PROD1["Gemini App (iOS / Android / Web / macOS / Windows)"]
        LAB_PROD2["Tasks (2026-11) / Agent 标签页 (2026-12) / Gemini Live"]
        LAB_PROD3["Gemini Notebook (原 NotebookLM, 含安全云端计算机) / Stitch / AI Studio"]
        LAB_LEAD --> LAB_PROD1
        LAB_PROD1 --> LAB_PROD2
        LAB_LEAD --> LAB_PROD3
    end

    subgraph P3["4. Google Cloud (企业云商业化与第二利润引擎)"]
        GC_LEAD["Thomas Kurian (CEO, 2025 营收 587 亿美元 / 营业利润 139 亿美元)"]
        GC_PROD1["Vertex AI / Gemini Enterprise / Workspace with Gemini"]
        GC_PROD2["Cloud TPU 算力租赁 / Agent Compute Engine (隔离虚拟机)"]
        GC_DEV["开发者工具团队: Ryan J. Salva / Dmitry Lyalin / Taylor Mullen"]
        GC_PROD3["Gemini Code Assist and Gemini CLI (仅企业 Cloud 许可)"]
        GC_LEAD --> GC_PROD1
        GC_LEAD --> GC_PROD2
        GC_LEAD --> GC_DEV
        GC_DEV --> GC_PROD3
    end

    subgraph P4["5. AI and Technical Infrastructure (AI 基础设施与自研芯片部)"]
        INFRA_LEAD["Amin Vahdat (VP and GM, AI and Infrastructure)"]
        INFRA_CHIP["自研 TPU 家族 (v4 -> v5 -> v6 Trillium -> v7 Ironwood) and Axion CPU"]
        INFRA_NET["全球数据中心光互联 and SDN 网络 (与 Broadcom / TSMC 联合研发)"]
        INFRA_LEAD --> INFRA_CHIP
        INFRA_LEAD --> INFRA_NET
    end

    CEO --> P0
    CEO --> P1
    CEO --> P2
    CEO --> P3
    CEO --> P4

    INFRA_CHIP -->|"训练与推理 100% 运行于 TPU"| DM_PROD1
    INFRA_CHIP -->|"压低十亿级 AI 搜索单次推理成本"| KI_SRCH
    INFRA_CHIP -->|"同构基础设施对外出租"| GC_PROD2
    DM_PROD1 -->|"输出 Gemini 3.5 Flash 与 4 Hydrogen"| KI_SRCH
    AGY_PROD -->|"I/O 2026 注入智能体编程即时生成 UI"| KI_SRCH
    LAB_PROD3 <-->|"跨应用双向同步 Notebook 与个人上下文"| KI_SRCH
    DM_PROD1 -->|"输出 Gemini 4 模型底座"| LAB_PROD2
    DM_PROD1 -->|"模型 API 上云变现"| GC_PROD1
    GC_PROD2 -->|"提供云端硬件隔离 VM 与笔记本云计算机"| LAB_PROD2
    GC_PROD3 -->|"2026-06-18 消费与个人用户迁入"| AGY_PROD
    GC_PROD1 -->|"2026 年中打通企业账号"| AGY_PROD
```

### 真实部门核实明细

| 真实部门 | 核心高管与署名证据 | 核心产品 / 资产 | 组织职能定位 | 证据分级 |
| :--- | :--- | :--- | :--- | :--- |
| **1. Knowledge & Information（K&I）** | **Nick Fox**（SVP, K&I，2024-10-17 接棒 Prabhakar Raghavan）；**Liz Reid**（VP, Google Search）；**Vidhya Srinivasan**（VP/GM, Ads & Commerce）；商业销售侧接口为首席商务官 Philipp Schindler 领导的全球商务组织（GBO） | Google Search、`AI Overviews`、`AI Mode`（`g.ai`）、`Google Ads`、`AI Max`、`Google Maps`（Geo）、`Google Shopping`、`Search Labs` | **第一大现金牛与开放网络流量总入口**（守住 2,947 亿美元广告盘，并把传统关键词检索重构为多轮对话与智能体搜索） | ✅ `blog.google` 全员信 / 作者页 + SEC 10-K |
| **2. Google DeepMind** | Demis Hassabis（Chairman）、Koray Kavukcuoglu（SVP, Google DeepMind & Chief AI Architect, Google）、Lila Ibrahim（COO）；Antigravity 署名：Varun Mohan（Director SWE）、Logan Kilpatrick（MTS） | Gemini 全系模型、Gemma / Veo / Imagen / Lyria；**Antigravity 全家桶**（2.0 App / CLI / IDE / SDK / 插件） | **大脑 + 原生创造者工作台**（从纯研究实验室进化为同时持有前沿模型与 Antigravity 的产品组织） | ✅ 一手博客署名 + Axios |
| **3. Google Labs & Gemini App** | **Josh Woodward**（官方头衔：`VP, Google Labs, Gemini app & AI Studio`，接续早期 Bard/Gemini 负责人 Jack Krawczyk 与 Sissie Hsiao 的消费线演进） | Gemini App（iOS / Android / Web / macOS `Gemini.app` / Windows）、`Tasks`、`Agent` 标签页、`Gemini Live`、**`Gemini Notebook`（原 `NotebookLM`）**、`Stitch`、`AI Studio` | **消费级个人助手与跨端知识工作台**（将前沿模型打包为面向大众的免费/订阅主动智能体，并提供跨生态可携式笔记本） | ✅ `blog.google/authors/josh-woodward/` |
| **4. Google Cloud** | **Thomas Kurian**（CEO, since 2019）；开发者工具署名：Ryan J. Salva（Senior Director, PM；公开资料归属 Google Cloud 主导 Gemini Code Assist）、Dmitry Lyalin（Group PM）、Taylor Mullen（Principal Engineer） | Vertex AI、Gemini Enterprise、Workspace with Gemini（原 Duet AI）、Agent Compute Engine、Cloud TPU 系统销售、Gemini Code Assist & Gemini CLI | **B2B 企业商业化与第二盈利引擎**（承接消费端漏斗溢出、企业合规、安全 VM 沙箱与对外算力租赁） | ✅ SEC 10-K / 官方博客 + 🟡 Google Cloud 内部具体 BU 层级 |
| **5. AI & Technical Infrastructure** | **Amin Vahdat**（VP & GM of AI and Infrastructure at Google；2013 年 Amir Salek 跨 Technical Infrastructure 与 Google Cloud 组建 Custom Silicon；Norman Jouppi 为 TPU v1 主架构师） | TPU v4 / v5 / **v6 Trillium**（2024）/ **v7 Ironwood**（2025）、**Axion** Arm CPU（2024）、B4/SDN 数据中心光网络 | **全公司统一硬件与算力底座**（同时供给 DeepMind 训练、`K&I` 十亿级 AI 搜索推理与 Google Cloud 对外租赁） | ✅ Wikipedia（引用论文与财报） |

> [!NOTE]
> **为什么“Gemini”这个品牌最容易让人困惑？** 因为它同时被上述四个面向外部用户的部门复用：DeepMind（**Gemini 模型**）、Google Labs（**Gemini App / Tasks / Agent / Live / Gemini Notebook**）、Google Cloud（**Gemini Enterprise / Gemini Code Assist / Gemini CLI**），而 `K&I` 的 `Search AI Mode` 则直接冠名搭载 `Gemini 3.5 Flash` 与 `Gemini 4 Hydrogen`。反观 **Antigravity**，是唯一完全独立于“Gemini”消费品牌之外、由 DeepMind 直接持有并面向开发者/重度 Builder 的产品品牌。

---

## 2. 双现金牛引擎与自研硬件飞轮：2,947 亿美元广告 + 587 亿美元云计算 + 自研 TPU

产品组织的权力最终由**现金流与资本开支（CapEx）效率**决定。在 Google 内部，支撑“数亿免费 `Tasks` / `Agent`”与“10 亿月活 `Search AI Mode`”同时高强度消耗推理算力的，是 **`K&I` 广告现金牛 + `Google Cloud` 第二增长极 + `AI Infra` 自研 TPU** 三者构成的联合飞轮。

### 2.1 营收与盈利硬数据（Alphabet 2025 Form 10-K，2026-02-05 提交 SEC）

| 指标 | 2025 全年数据 | 占比 / 利润率 | 对应真实一级部门 | 来源 |
| :--- | :--- | :--- | :--- | :--- |
| **Alphabet 总营收** | **4,028 亿美元**（US\$402.8B） | 100% | 全集团 | Wikipedia 引 Alphabet 2025 10-K ✅ |
| **Alphabet 净利润** | **1,322 亿美元**（US\$132.2B） | 净利率约 32.8% | 全集团 | 同上 ✅ |
| **Google 广告营收** | **2,947 亿美元**（US\$294.7B） | **约占总营收 73.2%** | **`K&I`（Search / Ads / YouTube 广告商业盘）** | 同上 ✅ |
| **Google Cloud 营收** | **587 亿美元**（US\$58.7B） | 约占总营收 14.6% | **`Google Cloud`** | Wikipedia `Google Cloud Platform` 引 10-K ✅ |
| **Google Cloud 营业利润** | **139 亿美元**（US\$13.9B） | **营业利润率约 23.7%** | **`Google Cloud`** | 同上 ✅ |

> Wikipedia `Tensor Processing Unit` 条目同时点明了硬件资产变现的分量：*“Currently, Google Cloud generates product revenues primarily from the sale of TPU systems.”*（目前 Google Cloud 的产品收入主要来自 TPU 系统的销售与服务）。

### 2.2 训练与推理硬件归谁？“同构共享底座 + 云端外租”一体化架构

- **统一建设与管理**：由 **Amin Vahdat 领导的 AI & Technical Infrastructure** 统一设计自研芯片（联合 Broadcom 协同设计、台积电 TSMC 代工）和全球光互联数据中心网络。
- **同构基础设施共享**（Wikipedia `Google Cloud Platform`）：*“It runs on the same infrastructure that Google uses internally for its end-user products.”*
- **对内供电（捍卫搜索毛利与消费级免费额度）**：Gemini 2.0 官方博客证实其训练与推理 **100% 运行在 Trillium TPU** 上；这使 `K&I` 能在 `AI Mode` 平均提问长度暴增至 3 倍、并发多轮子查询（Query Fan-Out）成倍放大算力消耗的情况下依然守住搜索营业利润率，也让 Google Labs 能以免费形态推出 `Gemini Tasks`。
- **对外印钞（连顶级竞品都在买单）**：
  - **2025 年 10 月**，Anthropic 与 Google Cloud 达成云合作，获准使用**最高达 100 万颗（up to 1 million）Google 自研 TPU**（Wikipedia `Anthropic` ✅）。
  - **2025 年 9 月起**，Google 与 Crusoe、CoreWeave 等新兴算力云（neoclouds）洽谈在其数据中心部署 TPU；**2025 年 11 月**，Google 与 Meta 洽谈在 Meta AI 数据中心部署 TPU（Wikipedia `Tensor Processing Unit` ✅）。

### 2.3 双现金牛 + 自研 TPU 硬件飞轮图

```mermaid
flowchart LR
    TPU["AI Infrastructure (Amin Vahdat): TPU v6 Trillium / v7 Ironwood / Axion"]
    DM["Google DeepMind: 低成本训练 Gemini 4 与多模态模型"]
    SEARCH["K and I (Nick Fox / Liz Reid / Vidhya Srinivasan): AI Mode 破 10 亿月活 + 多轮广告"]
    CONS["Google Labs: Gemini App 免费 Tasks / Agent + Gemini Notebook"]
    DEV["Antigravity (2.0 / CLI): 高并发多智能体工作台"]
    CLOUD["Google Cloud (Thomas Kurian): Vertex AI / Agent Compute Engine / Cloud TPU"]
    REV_ADS["第一现金牛: 2025 广告营收 2947 亿美元 (占总营收 73.2%)"]
    REV_CLD["第二现金牛: 2025 云营收 587 亿美元 / 营业利润 139 亿美元"]
    CAPEX["现金流反哺下一代 TPU 研发与全球数据中心 CapEx"]

    TPU -->|"100% 自研底座支撑"| DM
    TPU -->|"压低 3 倍长查询推理成本"| SEARCH
    TPU -->|"同构算力对外销售/租赁"| CLOUD
    DM -->|"Gemini 3.5 / 4 Hydrogen 驱动搜索"| SEARCH
    DM -->|"极致推理成本优势"| CONS
    DM -->|"模型与平台一体化"| DEV
    CLOUD -->|"隔离 VM 沙箱与云端计算机"| CONS
    CLOUD -->|"Gemini Enterprise 与 Code Assist 收费"| DEV
    SEARCH -->|"AI Max 与多轮对话广告变现"| REV_ADS
    CLOUD -->|"企业云订阅 + TPU 算力输出"| REV_CLD
    REV_ADS -->|"主利润池输血"| CAPEX
    REV_CLD -->|"高利润云现金流加速"| CAPEX
    CAPEX --> TPU
```

### 2.4 对整个组织生态的“四重提升效应”

1. **成本护城河效应（撑起十亿级 AI 搜索与消费级免费倾销）**：自研 TPU 去掉了高额外部 GPU 溢价，既扛住了 `AI Mode` 查询长度变 3 倍、Query Fan-Out 并发检索带来的搜索推理成本压力，也是 Google 敢把 **Gemini Tasks（190+ 国）**、**Gemini Agent**、**Gemini Live 后台任务（70+ 语言）** 全部以**免费（at no cost）**形态推向大众的底气。
2. **安全运行时输出效应（云基建赋能 C 端与研究工具）**：`Gemini Tasks` 与 `Agent` 标签页并非在手机本地裸跑，而是运行在 **Google Cloud 的 `Agent Compute Engine`** 硬件隔离虚拟机之中；`Gemini Notebook` 在 2026 年 7 月新增的“每个笔记本一台安全云端计算机（Secure Cloud Computer）”同样依托云端隔离沙箱底座。
3. **漏斗收口与双轨变现效应**：`K&I` 负责从开放网络商业意图里收取高毛利广告税；`Google Labs` 负责沉淀个人记忆与付费订阅（`Google AI Pro / Ultra`）；`Google Cloud` 负责把企业需求转化为云合同与可预测的 ARR（含 `Workspace` 与 `Antigravity` 企业账号打通）。
4. **组织权力再平衡效应**：把 **2,947 亿美元广告基本盘防守**、**587 亿美元云营收/139 亿美元云利润** 与 **2026-08-06 的 DeepMind 换帅**（Hassabis 卸任 CEO 转 Chairman、Koray Kavukcuoglu 以 SVP 直报 Pichai）放在一起看，就能理解 Google 绝不允许 DeepMind 继续作为脱离营收体系的“独立学术特区”，而必须紧耦合为服务全公司双现金牛的底座引擎。

---

## 3. 传统搜索与广告的智能体跃迁：K&I 独立分家、AI Mode 破十亿与联通 Gemini Notebook 的三层逻辑

### 3.1 为什么 2024 年 10 月要把 `Gemini App` 从 `K&I` 拆出去？

2024 年 10 月 17 日，Sundar Pichai 发布公开全员信 [`The AI opportunity: Updates to our Gemini and Knowledge & Information teams`](https://blog.google/company-news/inside-google/company-announcements/changes-knowledge-information-gemini-app-deepmind/)（`✅`），敲定了影响随后两年的三大组织切割：

1. **掌门人交接**：执掌 `K&I` 多年的 SVP **Prabhakar Raghavan** 转任 Google Chief Technologist（首席技术专家）；长期副手 **Nick Fox** 晋升为 **`K&I` SVP**，集中统管 **Search、Ads、Geo（地图）与 Commerce（购物与支付）** 四大业务。
2. **`Gemini App` 迁出 `K&I`**：原属 `K&I` 的 `Gemini App` 团队（彼时由 Sissie Hsiao 领导）正式划入 **Google DeepMind**（贴近模型后训练与快速发布反馈环；到 2025–2026 年演进为由 **Josh Woodward** 统管的 `Google Labs, Gemini app & AI Studio` 消费界面）。
3. **家庭与设备端 `Assistant` 剥离**：聚焦设备与智能家居的 Assistant 团队移至 **`Platforms & Devices`**，贴近 Pixel、Android 与智能家居硬件团队。

**组织因果解释（`⚠️ 推断/未获公开证实`）**：把纯对话机器人 `Gemini App` 留在 `K&I` 内部，会触发最典型的**创新者窘境**——`Gemini App` 每多回答一次直达问题，都在潜在侵蚀传统搜索结果页（SERP）的广告展示位；而搜索团队严苛的可靠性与商业营收红线，又会拖慢原生智能体形态的激进试错。**拆开后各跑各的损益表与 KPI**：`Google Labs / DeepMind` 毫无包袱地激进推进 `Gemini App`（`Tasks` / `Agent` 标签页），`K&I`（Nick Fox + Liz Reid + Vidhya Srinivasan）则在自家盘面上按自己的商业节奏完成搜索与广告的 AI 重构。

### 3.2 Google Search 与 Google Ads 的产品与变现重构（2023–2026）

#### （1）Search 形态演进：从“关键词检索”到“10 亿月活全模态智能体搜索”（`✅`）

| 关键节点 | 产品动作与官方数据 | 核心组织/技术意义 | 证据来源 |
| :--- | :--- | :--- | :--- |
| **2023-05** | `Search Generative Experience (SGE)` 在 `Search Labs` 开启实验 | 在不冲击核心广告盘前提下，用实验沙箱验证生成式摘要 | Wikipedia `AI Overviews` ✅ |
| **2024-05 → 2025-05** | **`AI Overviews`** 全面铺开，一年内覆盖超 **200 个国家与地区** | 把 AI 摘要嵌入传统搜索结果页顶部，守住默认搜索心智 | 同上 ✅ |
| **2025-03** | **`AI Mode`（入口含 `g.ai`）** 在 `Search Labs` 首发上线（基于 Gemini 2.0 定制版与 Query Fan-Out） | 正式推出与传统十条蓝色链接并列的多轮对话+并发扇出检索模式 | Wikipedia / [Google 博客](https://blog.google/products-and-platforms/products/search/ai-mode-search/) ✅ |
| **2026-05-19（I/O 2026）** | 上线仅一年，**`AI Mode` 月活突破 10 亿（one billion monthly users）**，查询量每季度翻倍以上；全球默认切换 **`Gemini 3.5 Flash`**；发布 **25 年来最大幅度的智能搜索框重构**（支持文本/图片/文件/视频/Chrome 标签页多模态输入）；**将 `Google Antigravity` 智能体编程能力直接嵌入 Search（`Agentic coding in Search`）** | 搜索从“返回静态网页列表”跃迁为“实时写代码生成定制交互 UI 与可视化工具的智能体入口”，首次把兄弟部门 DeepMind 的 `Antigravity` 装进 `K&I` 搜索框 | [Google 博客](https://blog.google/products-and-platforms/products/search/search-io-2026/) ✅ |
| **2026-11-12** | 全球全量升级默认模型至 **`Gemini 4 Hydrogen`**（官方称“迄今最大规模搜索模型升级”） | 大幅增强意图理解、并发子查询扇出（Query Fan-Out）与视觉化对比响应 | [Google 博客](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/) ✅ |
| **2026-11-23** | 扩展 `AI Mode` 中的 **`Personal Intelligence`（个人智能）**：显式授权接入 **Google Wallet**，随后数周内接入 **Google Drive 与 Gemini App**（叠加以有的 Gmail、Calendar、Photos），并上线 `Temporary Threads`（临时无痕对话） | `AI Mode` 开始突破公开网页索引边界，吸收个人财务、文档与 `Gemini App` 对话上下文 | [Google 博客](https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/) ✅ |
| **2026-12-09（年度复盘）** | VP **Liz Reid** 披露：上季度搜索总查询量同比增速创过去 **5 年最快纪录**；`AI Mode` 平均提问长度为传统搜索的 **3 倍**（15 词以上长查询增至 **3 倍**），单次提问后的追问次数**翻倍以上**；`"my usual"` / `"remember my"` 个性化搜索增长 **5 倍以上**；全球每 5 次搜索就有 1 次为多模态（Lens 月查询超 **500 亿次**） | 证实 AI 并没有缩减搜索总需求，反而把查询拉长、推向高意图多轮对话，为新广告形态创造了前提 | [Google 博客](https://blog.google/products-and-platforms/products/search/search-ai-transformation-2026/) ✅ |

#### （2）Google Ads 变现换血：从“关键词竞价”到“AI Max 与多轮对话广告”（`✅`）

在 `K&I` 旗下，**Vidhya Srinivasan**（官方头衔：`Vice President/General Manager, Ads & Commerce`，[`blog.google/authors/vidhya-srinivasan/`](https://blog.google/authors/vidhya-srinivasan/)）统一掌管广告、购物与支付产品。随着提问长度变成 3 倍、用户输入变成连贯自然语言，传统“按精确短关键词竞价（Keyword PPC）”迅速失效，Google Ads 完成了两次关键换血：

- **`AI Max for Search campaigns`（2025–2026）**：替代传统动态搜索广告（`dsa-upgrade-to-ai-max-2026`），直接基于广告主着陆页、创意资产与 AI 语义意图匹配长句与无关键词查询，配套发布测试规划工具与多语言报表。
- **`Ads in AI Mode` 全球扩围与多轮对话广告（2026-10-28）**：官方公告 [`Ads in AI Mode expand to new markets.`](https://blog.google/products/ads-commerce/ads-in-ai-mode-global/) 披露了最关键的商业验证——正因为 `AI Mode` 查询长度达传统搜索 3 倍、意图高度具体，**`AI Mode` 内赞助商品列表（Sponsored）与自然结果列表（Organic）的点击率（CTR）已基本持平**。基于这一验证，Google 将 `AI Mode` 广告扩围至澳大利亚、加拿大、印度、肯尼亚、马来西亚、新西兰、尼日利亚、巴基斯坦、菲律宾与新加坡（2026 Q4 扩至英国、巴西、墨西哥），并在美国上线面向追问轮次的 **多轮对话广告（Multiturn Ads）**。

### 3.3 深度剖析：为什么要把 Google Search `AI Mode` 与 `Gemini Notebook` 联通？

#### （1）一手演进时间线（`✅`）

- **2023-05**：在 **Google Labs**（Josh Woodward 管辖，Steven Johnson、Raiza Martin 等孵化）以 `Project Tailwind` 亮相，后定名 `NotebookLM`；2024 年秋凭借 `Audio Overviews`（播客式音频综述）病毒式破圈。
- **2026-04-08**：官方发布 [`Try notebooks in Gemini to easily keep track of projects`](https://blog.google/innovation-and-ai/products/gemini-app/notebooks-gemini-notebooklm/)，率先让 `Gemini App` 支持用笔记本归档跨轮次对话与项目文件。
- **2026-07-16**：Josh Woodward 亲自署名宣布 [`NotebookLM is now Gemini Notebook`](https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/)——当时用户已突破 **3,000 万**、覆盖超 **60 万家组织与机构**。此次更名明确保留其**独立产品形态（standalone product）**，并赋予两大质变：
  1. **内置安全云端计算机（Secure Cloud Computer）**：允许每个笔记本原生编写并运行代码，基于用户可信源做复杂定量数据分析（首发面向 `Google AI Ultra` 与 `Workspace AI Ultra / Expanded Access`，随后向全部网页端 `Pro` 用户铺开），并持续衍生出交互式网站（`interactive-sites`）、漫画与沉浸式音视频综述。
  2. **跨 Google 生态随身同步**：除已完成 `Gemini App` 与独立 `Gemini Notebook` 双向全量同步外，Josh Woodward 明确宣布将把笔记本直接带入 Google Search 的 `AI Mode`（原文：*“Soon, we’ll also bring notebooks directly into AI Mode in Search.”* / *“syncing them across the Gemini app and Search”*），并在 2026-11-23 通过 `Personal Intelligence` 打通 Google Drive 与 `Gemini App` 上下文（注：Search `AI Mode` 界面原生直挂笔记本的全量地区铺开节奏，截至 2026-12 仍属渐进交付期，`⚠️`）。

#### （2）三层组织与商业因果逻辑（`✅` 事实锚定 + `⚠️` 组织推演）

1. **产品与认知状态机互补——打通“瞬时全网扇出”到“持久化云计算机工作台”**：
   - `Search AI Mode` 的强项是面向开放互联网的 **Query Fan-Out（高广度、瞬时探索、多源发散、实时商品/信息抓取）**，但天然缺少长期项目沉淀与严密的可信源边界。
   - `Gemini Notebook` 的强项是面向精选资料集的 **Source-Grounded RAG + Secure Cloud Computer（高可信边界、长期记忆、原生跑代码做计算与交付物生成）**。
   - 两者联通后，用户旅程不再止步于“搜完即走”，而是闭环为：**`AI Mode` 全网广撒网探索 → 一键沉淀优质信源至 `Gemini Notebook` 跑代码精读/生成交互网站或音频综述 → 沉淀后的知识库通过 `Personal Intelligence` 反哺下一次 `AI Mode` 个性化搜索**。

2. **跨一级部门架构解耦——`K&I` × `Google Labs` 共用“可携式上下文资产层”，终结重复造轮子**：
   - `AI Mode` 归 Nick Fox 的 **`K&I`**，`Gemini App` 与 `Gemini Notebook` 归 Josh Woodward 的 **`Google Labs`**。如果两边各自开发“搜索收藏夹/项目空间”与“聊天项目库”，用户记忆将被一级部门墙割裂成两座孤岛。
   - 把 `Gemini Notebook` 抽象为**横跨一级部门挂载的可携式上下文资产层（Cross-PA Portable Context Layer）**，既保住了 `K&I` 在 10 亿月活开放搜索入口的主导权，又让 `Search` 化身串联全集团 AI 能力的**超级分发中枢**：需要定制交互可视化时调用 DeepMind 的 **`Antigravity`**，需要长周期研究沉淀与代码分析时挂载 Google Labs 的 **`Gemini Notebook`**，需要个人交易与文档记忆时调用 **`Personal Intelligence`**。

3. **损益表（P&L）与商业模式防火墙——“开放漏斗赚广告钱” vs “私密笔记赚订阅钱”**：
   - 科研文献综述、医疗报告解读、法务条款比对、学术备考与企业案头分析属于典型的**高推理算力消耗、低广告点击率（非商业意图）查询**；且 `Gemini Notebook` 服务的 60 万+ 机构客户高度敏感，绝不允许商业广告污染私密信源。
   - 两者联通构建了一条优雅的跨部门商业分账防火墙：**高商业/交易意图的查询留在 `K&I` 的 `AI Mode` 内，由 `AI Max`、`Multiturn Ads` 与购物智能体收税（捍卫 2,947 亿美元广告现金牛）**；**非商业深度研究流量顺势导流进 `Gemini Notebook`，靠“安全云端计算机代码执行额度、高阶多模态生成与弹性用量限制（`new-flexible-usage-limits`）”转化为 `Google AI Pro / Ultra` 个人订阅与 `Google Workspace` 企业增购收入**——同时在生态侧正面对标封锁 `ChatGPT Projects`、`Claude Projects / Cowork` 与 `Perplexity Spaces` 的用户迁移路径。

---

## 4. 组织时间线与关键拐点（2023–2026）

| 时间 | 组织 / 战略事件 | 产品结果与因果 | 证据来源 |
| :--- | :--- | :--- | :--- |
| **2013–2016** | Amir Salek 跨 Technical Infrastructure 与 Google Cloud 建 Custom Silicon；2016 I/O 公布 TPU | 埋下十年后自研算力飞轮的种子 | Wikipedia `TPU` ✅ |
| **2023-04** | Google Brain + DeepMind 合并 → **Google DeepMind**；Jeff Dean 任首席科学家 | 研究线统一，消除内部赛马 | Wikipedia ✅ |
| **2023-05** | `Search Labs` 推出 `SGE`；`Google Labs` 推出 `Project Tailwind`（后定名 `NotebookLM`） | 同步埋下 AI 搜索与源锚定研究笔记本两条种子 | Wikipedia / 官方博客 ✅ |
| **2023-12-06** | Gemini 1.0 发布（Hassabis 署名） | 统一研究线首次产出 | [Google 博客](https://blog.google/innovation-and-ai/technology/ai/google-gemini-ai/) ✅ |
| **2024-02** | Bard 更名 Gemini；Google Cloud / Workspace 的 Duet AI 品牌并入 Gemini | 跨部门品牌强行统一，埋下认知混淆 | Wikipedia `Google Gemini` ✅ |
| **2024-05** | **`AI Overviews`** 在美国全面上线（一年后扩至 200+ 国家与地区） | 传统搜索开始转向生成式摘要 | Wikipedia `AI Overviews` ✅ |
| **2024-10-17** | **Sundar Pichai 重组 `K&I`**：Nick Fox 接棒 Prabhakar Raghavan 任 SVP；`Gemini App` 划归 DeepMind；设备端 `Assistant` 划归 `Platforms & Devices` | 解除“聊天机器人侵蚀搜索广告”的组织捆绑，各方按独立 P&L 冲刺 | [Google 博客](https://blog.google/company-news/inside-google/company-announcements/changes-knowledge-information-gemini-app-deepmind/) ✅ |
| **2024-12-11** | Gemini 2.0 发布（Hassabis + Koray 署名），确认 **100% 跑在 Trillium TPU** | 首次确立硬件底座闭环与“agentic era” | [Google 博客](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/google-gemini-ai-update-december-2024/) ✅ |
| **2025-03** | **`AI Mode`** 在 `Search Labs` 上线 | 正式开启多轮对话+并发扇出搜索模式 | [Google 博客](https://blog.google/products-and-platforms/products/search/ai-mode-search/) ✅ |
| **2025-06-25** | Google Cloud 开发者团队发布开源 **Gemini CLI**（Taylor Mullen + Ryan J. Salva 署名） | 迎击 Claude Code / Codex CLI，先用免费高配额度抢占终端心智 | [Google 博客](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-cli-open-source-ai-agent/) ✅ |
| **2025-07** | Google 付 **24 亿美元**授权 **Windsurf** 技术，挖角 CEO **Varun Mohan** 等加入 **Google DeepMind** 任 Director of SWE | **Antigravity 的组织与工程基因诞生** | Reuters / TechCrunch / Wikipedia ✅ |
| **2025-10** | **Anthropic 与 Google Cloud 达成最高 100 万颗 TPU 合作** | Google Cloud 硬件资产对外变现爆发 | Wikipedia `Anthropic` ✅ |
| **2025-11-18** | **Antigravity** 与 Gemini 3 同日发布 | DeepMind 首次直接下场掌控开发者产品平台 | [Antigravity 博客](https://antigravity.google/blog/introducing-google-antigravity/) ✅ |
| **2026-04-08** | **`Gemini App` 上线 `Notebooks`** | `Google Labs` 率先打通聊天与 `NotebookLM` 项目归档 | [Google 博客](https://blog.google/innovation-and-ai/products/gemini-app/notebooks-gemini-notebooklm/) ✅ |
| **2026-05-19** | Google I/O：**`AI Mode` 月活破 10 亿**并嵌入 **`Antigravity`** 即时生成 UI；**Antigravity 2.0 + CLI (`agy`) + SDK** 发布；同日宣布 **`Gemini CLI` 消费线迁移** | 搜索化身跨部门能力中枢；DeepMind 接管全部个人/新一代开发者平台 | [Search 博客](https://blog.google/products-and-platforms/products/search/search-io-2026/) / [迁移公告](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) ✅ |
| **2026-06-18** | `Gemini CLI` 停止服务免费与 Google AI Pro/Ultra 个人用户 | 消费级开发者线正式收编至 Antigravity | 同上 ✅ |
| **2026-07-16** | **`NotebookLM` 更名 `Gemini Notebook`**（Josh Woodward 署名，超 3,000 万用户 / 60 万+ 机构），内置**安全云端计算机**并宣布即将联通 Search `AI Mode` | 确立跨 `Google Labs` 与 `K&I` 的可携式上下文资产层与订阅变现锚点 | [Google 博客](https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/) ✅ |
| **2026-08-06** | **Hassabis 卸任 DeepMind CEO** 转 Chairman + Alphabet 首席科学家；Jeff Dean 离职创业；**Koray Kavukcuoglu 任 SVP 直报 Pichai** | DeepMind 独立性下降，更深融入公司级广告、云与产品盈利体系 | [Axios](https://www.axios.com/2026/08/06/googles-ai-leadership-shuffle) ✅ |
| **2026-10-28** | **`Ads in AI Mode` 全球扩围**并在美国推出 **Multiturn Ads**（多轮追问广告） | 验证 3 倍长查询的广告转化效率（赞助与自然商品点击率基本持平） | [Google 博客](https://blog.google/products/ads-commerce/ads-in-ai-mode-global/) ✅ |
| **2026-11-12 / 11-23** | **`Gemini 4 Hydrogen`** 全面升级 Google Search；`AI Mode` **`Personal Intelligence`** 接入 Wallet，随后接入 Drive 与 Gemini App | 搜索进入深度个性上下文与全集团模型底座合一阶段 | [模型升级](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/) / [个人智能](https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/) ✅ |
| **2026-11-17** | **Gemini Tasks** 免费开放至 190+ 国家/地区（Josh Woodward 署名） | Google Labs 推进消费级主动智能体（打电话/付账单/跑隔离 VM） | [Google 博客](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/) ✅ |
| **2026-12-09 / 12-14** | Liz Reid 发布 2026 AI 搜索转型年度数据（总查询量创 5 年最快同比增速）；**新 Gemini Agent 标签页**首发美/加/澳/韩 + **Gemini Live 后台代办** | 消费级“连续对话主动智能体”与“智能体搜索”双入口并驾齐驱 | [搜索年度复盘](https://blog.google/products-and-platforms/products/search/search-ai-transformation-2026/) / [Agent 公告](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/) ✅ |

---

## 5. 用五大真实部门解释核心产品现象

### 5.1 为什么在我的 iPhone Gemini App 中看不到 `Agent` 标签页？

> [!NOTE]
> 根据 Josh Woodward 于 **2026-12-14** 发布的官方公告 [`Meet the new Gemini agent`](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/) 及文末脚注，当前开放边界如下：
>
> 1. **严格的首发地区白名单**：新版 **`Agent` 标签页**首发**仅限美国、加拿大、澳大利亚、韩国**四个国家（官方脚注 1 排除了英国与欧洲经济区 EEA；中国大陆/港澳台及其他地区均不在首发名单中），预计 **2027 年初**才会向更多国家扩围。
> 2. **服务端分批灰度与账号限制**：即便身处上述四国，也按账号归属地（非仅当前 IP/VPN）、年龄限制及 Workspace 管理员开关分批放量。子能力限制更窄：Google Pay 代购仅限美国（脚注 2）、AI 代打电话仅限美/加/澳/新（脚注 3）、短信连接仅限美国 Android 订阅用户 Beta（脚注 4）。
> 3. **iPhone 全球已可用部分**：同日发布的升级版 **Gemini Live 后台任务**（Gemini 4 Live 驱动）已覆盖**全球 70+ 语言**的 Android / iOS；**`Tasks` 模式切换**已覆盖 **190+ 国家/地区**。

### 5.2 为什么 `Gemini CLI` 主动把消费线让给 `Antigravity CLI`？

`Gemini CLI` 隶属 **Google Cloud** 开发者工具团队，KPI 指向企业云安全合规与 `Code Assist` 付费席位；`Antigravity` 隶属 **Google DeepMind**（Varun Mohan 团队），紧贴前沿模型做新一代多智能体工作台。2026-06-18 的迁移本质上是**把免费/个人开发者心智从云事业部收拢给研究产品一体化的 DeepMind**，同时保留 Google Cloud 对企业合规席位的存量收款。

### 5.3 为什么 `Search AI Mode` 同时装进了 DeepMind 的 `Antigravity` 和 Google Labs 的 `Gemini Notebook`？

因为 **`K&I` 坐拥 2,947 亿美元广告盘和 10 亿月活流量漏斗，却不可能自己再造一套前沿编程框架和一套云端研究笔记本**：
- **即时生成交互 UI（短时执行）**：直接复用 DeepMind `Antigravity` + `Gemini 3.5 Flash / 4 Hydrogen` 的智能体编程能力；
- **长周期资料沉淀（持久记忆与订阅收口）**：直接挂载 Google Labs 的 `Gemini Notebook` 与 `Personal Intelligence`；
- 最终，`K&I` 既避免了“关起门来重复造轮子”，也把竞争边界锁死在“广告漏斗（开放意图）+ 订阅漏斗（私密研究）”的双层变现结构里。

### 5.4 为什么 DeepMind 负责人层级反而下调（Hassabis 转 Chairman，Koray 任 SVP）？

当 **Google 广告（2,947 亿美元）** 与 **Google Cloud（587 亿美元营收 / 139 亿美元营业利润）** 同时承担起巨额 TPU 与数据中心 CapEx 时，集团不再允许基础模型研究团队保持脱离商业考核的独立自治。Koray Kavukcuoglu 以 SVP 直报 Sundar Pichai，标志着前沿研究正式与 `K&I`、`Google Cloud`、`Google Labs` 处于同一条集团级资源调度链条上。

---

## 6. 2026 行业大分化：消费级主动智能体 vs 开发者/重度创造者工作台

在 2026 年下半年，全球头部 AI 公司集体沿着同一道裂缝分叉为两条完全不同的赛道（与阿里巴巴、字节跳动、腾讯的中国境内/全球对比详见 [五巨头横向对比 v0.2.1](../comparative/latest.md)）：

### 6.1 五大美欧系先锋“双轨大分化”全景对照（截至 2026-12）

| 巨头 | 消费级主动智能体端（Personal / Proactive Agent） | 开发者与重度创造者端（Developer / Builder Harness） | 消费端变现 / 生态锚点 | 证据级别 |
| :--- | :--- | :--- | :--- | :--- |
| **Google** | **`Gemini App`**（`Tasks` + `Agent` 标签页 + `Live`）+ **`Search AI Mode`**（`g.ai`，10 亿月活），中间由 **`Gemini Notebook` + `Personal Intelligence`** 串联 | **Google Antigravity**（2.0 App / CLI / IDE / SDK），多智能体并发、Git worktree、沙箱；`v2.30.0+` 内置 **Knowledge Work 界面布局** | **双轮变现**：开放搜索走 `AI Max` 与多轮广告（2,947 亿美元盘）+ 私密笔记本走 Google AI Pro/Ultra 与 Workspace + Cloud 算力 | ✅ 官方博客 + SEC 10-K |
| **Meta** | **`Muse`**（2026-09-08 美区发布，12-07 登陆欧盟；Alexandr Wang 领导的 **Meta Superintelligence Labs** 基于 Muse Spark 打造）：云端独立 VM、可围观浏览器、Sentinel 读写权限、Realtime Avatar、联动智能眼镜与 **Muse Charm** | 暂未主打独立旗舰 Coding Harness（聚焦消费级智能体与商业交易网络；开放部分 API/OpenRouter） | **不卖广告！** 免费 + \$20/月 + \$100/月，**Zuckerberg 明确靠交易抽成盈利**（Stripe / Shopify / Walmart / Instacart / Expedia / GitHub / Notion） | ✅ Wikipedia `Muse (AI agent)` |
| **Anthropic** | **`Claude Duet`**（2026-10-21 预览，**12-10 扩至 153 国**，暂不含 EU/UK/瑞士）：云端虚拟机主动推送提醒；另加 **`Claude Cowork`**（并入主聊天界面） | **`Claude Code`**（Boris Cherny 领衔，GA 后上线 Security 与 Dreaming 记忆整合）→ 裂变出 **`Claude Design`** 与 **`Claude Science`** | Pro / Max / Ultra 订阅 + API / AWS & Google Cloud 托管分发（2026-11 IPO 估值约 1.5 万亿美元） | ✅ Wikipedia `Claude (AI)` / `Anthropic` |
| **OpenAI** | **ChatGPT**（及整合中的桌面“superapp”：计划将 ChatGPT 桌面端、Codex 与 **ChatGPT Atlas** 合并） | **`OpenAI Codex`**（CLI → Cloud → **2026-02 独立多智能体桌面客户端 + Cerebras 超低延迟 Spark** → GPT-5.4 + 收购 **Astral**；周活超 200 万） | ChatGPT 订阅 + 企业平台授权（官方定位为**超越软件开发的广义企业智能体平台**） | ✅ Wikipedia `OpenAI Codex` |
| **SpaceXSI（原 xAI）** | **`Grok`**（iOS/Android、深度绑定 X 社交网络、Tesla 车机与 Grokipedia） | **`Grok Build`** + **`Grok Bot`** + 子公司 **`Cursor`**（自 **Grok 4.5** 起联合开发模型） | X 订阅生态 + 车机/星链/开发工具垂直协同 | ✅ Wikipedia `Grok (chatbot)` |

### 6.2 为什么必须“分家”？两条赛道的底层物理法则完全不同

| 维度 | 消费级主动智能体（Gemini / Muse / Duet / Grok） | 开发者 / Builder 工作台（Antigravity / Claude Code / Codex / Cursor） |
| :--- | :--- | :--- |
| **交互范式** | **单线程连续对话 + 主动推送（Proactive Push）**——后台盯账单、邮件、行程，有事才提醒 | **多工作区/多线程编排（Orchestration）**——并发派发子智能体、Swarm、Git worktree、Diff 审阅、长时任务 DAG |
| **核心运行环境** | **云端常驻硬件隔离虚拟机**（Agent Compute Engine / Meta VM / Duet VM）+ 移动端/眼镜/车机 | **本地机器 + 终端 + 沙箱 + 远程 SSH/云端 Harness**，直接操作文件树、浏览器、MCP 与 API |
| **授权与信任边界** | 个人隐私与资金（邮件、短信、密码库、钱包、代打电话、Sentinel 读写隔离） | 代码库与生产基础设施（权限预设、Hooks 拦截、代码审核、企业合规与审计） |
| **核心行动原语** | **自然语言 + 生态连接器（Connected Apps / UCP / AP2 支付协议）** | **代码即通用行动原语（Code-as-Universal-Action）**——扩展到数据分析、原型设计、科学计算与知识工作 |
| **演化方向** | **个人操作系统 / 生活管家** | **超级创造者工作台（For Every Builder）** |

---

## 7. 演化预判与待观察变量（2027–2028 展望）

1. **`Search AI Mode` 与 `Gemini App` 将长期保持“双入口 + 共享记忆底座”格局**：`K&I` 不会放弃 10 亿+ 月活的搜索入口与 2,947 亿美元广告现金牛，`Google Labs` 也不会把主动智能体退回搜索框；两者最现实的终局是通过 **`Personal Intelligence` + `Gemini Notebook`** 共享同一张个人知识图谱，前端分别承接“开放信息/商业比价”与“个人主动代办”。
2. **`Google Ads` 加速从“关键词竞价”迈向“多轮意图与智能体行动竞价”**：随着 `AI Max`、`Multiturn Ads`、`Google Wallet` 与 `AP2/UCP` 交易协议打通，广告主购买的不再是静态关键词点击，而是多轮对话中的高意图推荐权与代购转化；但同时将面临**开放网络出版商流量分流诉讼与全球反垄断监管**的持续博弈。
3. **`Gemini Notebook` 有望升格为横跨五大部门的 `Context OS`（可携式上下文操作系统）**：继打通 `Gemini App`、宣布接入 `Search AI Mode` 并内置安全云端计算机后，下一步极可能与 DeepMind **`Antigravity` 的 `Knowledge Work` 布局**打通信源读写接口，成为个人与企业知识工作者的统一项目内存层。
4. **`Gemini App` 的 `Chat` 与 `Tasks` 合并为统一智能体入口**：Josh Woodward 已明言 *“Over time, Chat and Tasks will come together”*；预计 2027 年初 `Agent` 标签页向美/加/澳/韩四国以外扩围。
5. **`Antigravity` 企业化与 `IDE` 形态取舍**：Wikipedia 指出原 VS Code 系 `Antigravity IDE` 截至 2026-10 不支持企业客户且更新放缓，主推重心已明显转向 `Antigravity 2.0 App` 与 `CLI (agy)`；随着 2026-08 DeepMind 组织整合深化，Antigravity 与 `Google Cloud` 企业合同体系的绑紧度将持续上升。（跨公司对比详见 [阿里巴巴](../alibaba/latest.md)、[亚马逊](../amazon/latest.md)、[字节跳动](../bytedance/latest.md)、[腾讯](../tencent/latest.md) 与 [五巨头横向对比](../comparative/latest.md)）。

---

## 8. 事实分级与残留不确定项

### ✅ 一手/权威来源已核实
- **Alphabet 2025 Form 10-K**（2026-02-05）：总营收 4,028 亿美元、净利润 1,322 亿美元、**Google 广告 2,947 亿美元（73.2%）**、**Google Cloud 营收 587 亿美元 / 营业利润 139 亿美元（23.7%）**（Wikipedia 引 SEC 10-K）。
- **2024-10-17 `K&I` 重组全员信**：Sundar Pichai 宣布 Nick Fox 接棒 Prabhakar Raghavan 任 `K&I` SVP（统管 Search、Ads、Geo、Commerce），`Gemini App` 迁入 DeepMind、设备端 `Assistant` 迁入 `Platforms & Devices`（`blog.google`）。
- **官方高管署名**：`Liz Reid`（VP, Google Search）、`Vidhya Srinivasan`（VP/GM, Ads & Commerce，`blog.google/authors/vidhya-srinivasan/`）、`Josh Woodward`（VP, Google Labs, Gemini app & AI Studio）、`Varun Mohan` & `Logan Kilpatrick`（Google DeepMind）、`Amin Vahdat`（VP & GM, AI and Infrastructure）。
- **`Search AI Mode` 与广告关键数据**：2026-05-19 月活破 10 亿并注入 `Antigravity` 即时生成 UI；2026-10-28 `Ads in AI Mode` 全球扩围与美国 `Multiturn Ads`（赞助与自然商品列表点击率基本持平）；2026-11-12 升级 `Gemini 4 Hydrogen`；2026-11-23 `Personal Intelligence` 接入 Wallet（随后 Drive / Gemini App）；2026-12-09 查询长度 3 倍、追问翻倍以上、个性化查询 5 倍+、Lens 月查超 500 亿次（`blog.google`）。
- **`Gemini Notebook` 更名与联通声明**：2026-04-08 上线 `Gemini App` `Notebooks`；2026-07-16 由 `NotebookLM` 更名为 `Gemini Notebook`（超 3,000 万用户 / 60 万+ 机构），内置安全云端计算机，官方宣布即将接入 Search `AI Mode`（`blog.google`）。
- **2026-08-06 DeepMind 换帅**：Hassabis 转 Chairman、Koray 任 SVP 直报 Pichai、Jeff Dean 离职创业（Axios）。
- **2026 全球双轨大分化**：Meta `Muse`、Anthropic `Claude Duet / Cowork / Code`、OpenAI `Codex`、SpaceXSI `Grok / Grok Build / Cursor`（Wikipedia 对应条目）。

### 🟡 权威二手，仍可进一步加固
- Ryan J. Salva 与 `Gemini Code Assist / Gemini CLI` 在 Google Cloud 内部的精确 BU 层级。
- Antigravity 是否直接源自 Windsurf 代码（开发者反编译发现 Cascade 引用，Google 未官方确认）。
- Google Cloud 与 CoreWeave / Crusoe / Meta 的 TPU 部署洽谈最终是否签署正式合同。

### ⚠️ 尚未公开核实 / 持续跟踪项
- **Search `AI Mode` 原生直挂 `Gemini Notebook` 的全量地区交付进度**：2026-07-16 公告表述为 *“Soon, we’ll also bring notebooks directly into AI Mode in Search”*，配合 2026-11-23 `Personal Intelligence` 接入 Drive 与 Gemini App（*"following in the coming weeks"*），截至 2026-12 尚未见单篇面向全量地区的独立 GA 公告。
- **`K&I`、`Google Labs / Google One` 与 `Google Cloud Workspace` 之间的内部损益分账口径**：三方对 `Gemini Notebook` 云端计算机算力成本与订阅收入的内部结算比例未公开披露。
- **Antigravity 在 Google DeepMind 内部的精确团队名称与直属汇报层**（直报 Koray 还是其他 VP），以及 `Gemini CLI` 企业线是否有中长期并入 `Antigravity` 的时间表。

---

## 9. 方法论出处

本研究遵循可复用技能 [product-org-analysis / SKILL.md](../../skills/product-org-analysis/SKILL.md) 的五步组织研究法。本版再次验证了一条关键法则：**分析消费级 AI 巨头时，除了画“造算力的部门（Infra）”与“企业云利润池（Cloud）”，还必须把真正的“第一现金牛部门（如 Google 的 `K&I` 搜索广告）”完整画入同一张图——否则既看不懂为什么产品线要分家，也看不懂两个跨部门产品为何会以“可携式上下文资产层”的方式重新合拢。**
