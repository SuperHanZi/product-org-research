# Gemini 家族 vs Antigravity：Google 真实组织架构、云计算硬件飞轮与 2026 行业大分化

摘要：从四大真实一级部门与 Google Cloud 自研 TPU 营收飞轮切入，厘清 Gemini 与 Antigravity 的组织分工及 2026 消费与开发者智能体大分化。

> **版本号**：v0.3.0（正式发布日期：2026-12-20，北京时间）
> **研究方法**：组织感知的产品研究法（`product-org-analysis` skill）
> **核心命题**：产品是人做出来的，人归属到组织的某个真实部门/机构。功能是“果”，组织与商业变现是“因”。
> **版本更新（2026-12-20）**：取消上一版临时命名的“产品线 A / B”，还原 Alphabet / Google **四大真实一级部门（Product Areas）**并补充图纸；强化 **Google Cloud 营收引擎与 TPU 训练硬件底座**的飞轮分析；解答 **iPhone 端看不到 `Agent` 标签页**的疑问；纳入 **2026 Proactive Personal Agent（消费级主动智能体） vs 开发者/Builder 工作台大分化**跨巨头验证。

---

## 0. 结论速览

| 核心问题 | 组织与商业视角的答案 | 证据强度 |
|---|---|---|
| 上一版“产品线 A / B”是真的吗？ | **不是**——那是临时占位标签。对应真实部门分别是 **Google Labs & Gemini App** 与 **Google Cloud（开发者工具团队）** | ✅ 一手/权威 |
| Google AI 生态有哪几大真实一级部门？ | **四条柱子**：`Google DeepMind`、`Google Labs & Gemini App`、`Google Cloud`、`AI & Technical Infrastructure` | ✅ 一手/权威 |
| 训练硬件（TPU）归谁？谁在赚钱？ | 由 `AI & Technical Infrastructure`（Amin Vahdat）统一建群与自研芯片，与 `Google Cloud` 共享底座；**Google Cloud 2025 营收 587 亿美元、营业利润 139 亿美元**，为公司第二大高利润引擎 | ✅ SEC 10-K / Wikipedia |
| 为什么 iPhone Gemini App 里看不到 `Agent` 标签页？ | 2026-12-14 发布的 `Agent` 标签页首发**仅限美、加、澳、韩四国**且分批灰度，排除英国/EEA 与大中华区（2027 年初扩围） | ✅ 官方博客脚注 |
| 为什么 Gemini CLI 消费线退场？ | 它是 **Google Cloud** 旗下的工具，2026-06-18 把免费与个人订阅用户让渡给 DeepMind 的 `Antigravity CLI`，仅保留 Google Cloud 企业授权 | ✅ 一手公告 |
| 2026 行业大分化趋势如何？ | 五大巨头全线分化为**消费级常驻 VM 主动智能体**（Gemini Agent / Meta Muse / Claude Duet / ChatGPT / Grok）vs **开发者与重度创造者工作台**（Antigravity / Claude Code / Codex / Grok Build + Cursor） | ✅ 多源核实 |

> [!IMPORTANT]
> **关于上一版“产品线 A / 产品线 B”的坦诚修正**：上一版用“产品线 A（Google Labs）”和“产品线 B（开发者工具团队）”只是为了行文区分的临时编号，不是 Google 官方部门名。本版追踪每一位署名负责人与 SEC 年报披露后，已将其彻底替换为 **Google 真实的四大一级部门架构**——其中“产品线 B”实际上隶属 **Google Cloud（CEO Thomas Kurian）**，这直接解释了为什么 `Gemini CLI` 退守企业许可，以及为什么 `Antigravity` 在 2026 年中也要接入 `Gemini Enterprise` 完成商业闭环。

---

## 1. Google 四大真实一级部门官方图纸

在 **Alphabet & Google CEO Sundar Pichai** 之下，支撑整个 AI 版图运转的是四大真实一级部门（Product Areas），其中 **Demis Hassabis** 自 2026 年 8 月 6 日起兼任 Google DeepMind Chairman 与 Alphabet 首席科学家：

```mermaid
flowchart TD
    CEO["Alphabet / Google CEO: Sundar Pichai (Chief Scientist: Demis Hassabis)"]

    subgraph P1["1. Google DeepMind (前沿模型与原生智能体平台部)"]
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

    subgraph P2["2. Google Labs & Gemini App (消费级 AI 与新形态孵化部)"]
        LAB_LEAD["Josh Woodward (VP, Google Labs, Gemini app & AI Studio)"]
        LAB_PROD1["Gemini App (iOS / Android / Web / macOS / Windows)"]
        LAB_PROD2["Tasks (2026-11) / Agent 标签页 (2026-12) / Gemini Live"]
        LAB_PROD3["Google Labs (Gemini Notebook / Stitch) & AI Studio"]
        LAB_LEAD --> LAB_PROD1
        LAB_PROD1 --> LAB_PROD2
        LAB_LEAD --> LAB_PROD3
    end

    subgraph P3["3. Google Cloud (企业云商业化与营收引擎)"]
        GC_LEAD["Thomas Kurian (CEO, 2025 营收 587 亿美元 / 营业利润 139 亿美元)"]
        GC_PROD1["Vertex AI / Gemini Enterprise / Workspace with Gemini"]
        GC_PROD2["Cloud TPU 算力租赁 / Agent Compute Engine (隔离虚拟机)"]
        GC_DEV["开发者工具团队: Ryan J. Salva / Dmitry Lyalin / Taylor Mullen"]
        GC_PROD3["Gemini Code Assist & Gemini CLI (仅企业 Cloud 许可)"]
        GC_LEAD --> GC_PROD1
        GC_LEAD --> GC_PROD2
        GC_LEAD --> GC_DEV
        GC_DEV --> GC_PROD3
    end

    subgraph P4["4. AI & Technical Infrastructure (AI 基础设施与自研芯片部)"]
        INFRA_LEAD["Amin Vahdat (VP & GM, AI and Infrastructure)"]
        INFRA_CHIP["自研 TPU 家族 (v4 -> v5 -> v6 Trillium -> v7 Ironwood) & Axion CPU"]
        INFRA_NET["全球数据中心光互联 & SDN 网络 (与 Broadcom / TSMC 联合研发)"]
        INFRA_LEAD --> INFRA_CHIP
        INFRA_LEAD --> INFRA_NET
    end

    CEO --> P1
    CEO --> P2
    CEO --> P3
    CEO --> P4

    INFRA_CHIP -->|"训练与推理 100% 运行于 TPU"| DM_PROD1
    INFRA_CHIP -->|"同构基础设施对外出租"| GC_PROD2
    DM_PROD1 -->|"输出 Gemini 4 模型底座"| LAB_PROD2
    DM_PROD1 -->|"模型 API 上云变现"| GC_PROD1
    GC_PROD2 -->|"提供云端硬件隔离 VM 沙箱"| LAB_PROD2
    GC_PROD3 -->|"2026-06-18 消费与个人用户迁入"| AGY_PROD
    GC_PROD1 -->|"2026 年中打通企业账号"| AGY_PROD
```

### 真实部门核实明细

| 真实部门 | 核心高管与署名证据 | 核心产品 / 资产 | 组织职能定位 | 证据分级 |
|---|---|---|---|---|
| **1. Google DeepMind** | Demis Hassabis（Chairman）、Koray Kavukcuoglu（SVP, Google DeepMind & Chief AI Architect, Google）、Lila Ibrahim（COO）；Antigravity 署名：Varun Mohan（Director SWE）、Logan Kilpatrick（MTS） | Gemini 全系模型、Gemma/Veo/Imagen/Lyria；**Antigravity 全家桶**（2.0 App / CLI / IDE / SDK / 插件） | **大脑 + 原生开发者工作台**（从纯研究实验室进化为同时持有模型与 Antigravity 的产品组织） | ✅ 一手博客署名 + Axios |
| **2. Google Labs & Gemini App** | **Josh Woodward**（官方头衔：`VP, Google Labs, Gemini app & AI Studio`，接续早期 Bard/Gemini 负责人 Jack Krawczyk 与 Sissie Hsiao 的消费线演进） | Gemini App（iOS/Android/Web/macOS `Gemini.app`/Windows）、Tasks、Agent 标签页、Gemini Live、Gemini Notebook（原 NotebookLM）、AI Studio | **消费级个人助手入口**（将前沿模型打包为面向数亿大众的免费/订阅主动智能体） | ✅ `blog.google/authors/josh-woodward/` |
| **3. Google Cloud** | **Thomas Kurian**（CEO, since 2019）；开发者工具署名：Ryan J. Salva（Gemini CLI 发布博客：Senior Director, PM；公开资料归属 Google Cloud 主导 Gemini Code Assist）、Dmitry Lyalin（Group PM）、Taylor Mullen（Principal Engineer） | Vertex AI、Gemini Enterprise、Workspace with Gemini（原 Duet AI）、Agent Compute Engine、Cloud TPU 系统销售、Gemini Code Assist & Gemini CLI | **B2B 企业商业化与云营收主力**（承接消费端漏斗溢出、企业合规与对外算力租赁） | ✅ SEC 10-K / 官方博客 + 🟡 Google Cloud 内部具体 BU 层级 |
| **4. AI & Technical Infrastructure** | **Amin Vahdat**（VP & GM of AI and Infrastructure at Google；2013 年 Amir Salek 跨 Technical Infrastructure 与 Google Cloud 组建 Custom Silicon；Norman Jouppi 为 TPU v1 主架构师） | TPU v4 / v5 / **v6 Trillium**（2024）/ **v7 Ironwood**（2025）、**Axion** Arm CPU（2024）、B4/SDN 数据中心光网络 | **全公司统一硬件与算力底座**（同时供给 DeepMind 内部训练与 Google Cloud 对外租赁） | ✅ Wikipedia（引用论文与财报） |

> [!NOTE]
> **为什么“Gemini”这个品牌最容易让人困惑？** 因为它同时被上述三个面向外部用户的部门复用：DeepMind（**Gemini 模型**）、Google Labs（**Gemini App / Tasks / Agent / Live**）、Google Cloud（**Gemini Enterprise / Gemini Code Assist / Gemini CLI**）。反观 **Antigravity**，是唯一完全独立于“Gemini”消费品牌之外、由 DeepMind 直接持有并面向开发者/重度 Builder 的产品品牌。

---

## 2. 核心强化：Google Cloud 的营收引擎角色、训练硬件归属与四重提升效应

产品组织的权力最终由**现金流与资本开支（CapEx）效率**决定。在理解 Google 内部 AI 版图时，最不能漏掉的正是 **Google Cloud + AI 基础设施**这条“赚钱 + 造机器”的动脉。

### 2.1 营收与盈利硬数据（Alphabet 2025 Form 10-K，2026-02-05 提交 SEC）

| 指标 | 2025 全年数据 | 占比 / 利润率 | 来源 |
|---|---|---|---|
| **Alphabet 总营收** | **4,028 亿美元**（US\$402.8B） | 100% | Wikipedia 引 Alphabet 2025 10-K ✅ |
| **Alphabet 净利润** | **1,322 亿美元**（US\$132.2B） | 净利率约 32.8% | 同上 ✅ |
| **Google 广告营收** | **2,947 亿美元**（US\$294.7B） | 约占总营收 73.2% | 同上 ✅ |
| **Google Cloud 营收** | **587 亿美元**（US\$58.7B） | 约占总营收 14.6% | Wikipedia `Google Cloud Platform` 引 10-K（p.33, 36）✅ |
| **Google Cloud 营业利润** | **139 亿美元**（US\$13.9B） | **营业利润率约 23.7%** | 同上 ✅ |

> Wikipedia `Tensor Processing Unit` 条目更直接点明了硬件变现的权重：*“Currently, Google Cloud generates product revenues primarily from the sale of TPU systems.”*（目前 Google Cloud 的产品收入主要来自 TPU 系统的销售/服务）。

### 2.2 训练硬件到底归谁？“共享底座 + 云端外租”一体化架构

Google **并没有**把训练机器拆成 DeepMind 私有小机房和 Google Cloud 对外机房两套割裂的系统。真相是：

- **统一建设与管理**：由 **Amin Vahdat 领导的 AI & Technical Infrastructure** 统一设计自研芯片（联合 Broadcom 协同设计、台积电 TSMC 代工）和全球光互联数据中心网络。
- **同构基础设施共享**（Wikipedia `Google Cloud Platform`）：*“It runs on the same infrastructure that Google uses internally for its end-user products.”*
- **对内供电（免交“英伟达税”）**：Sundar Pichai 在 2024-12-11 的 Gemini 2.0 发布文中明确确认：**“TPUs powered 100% of Gemini 2.0 training and inference.”**（Gemini 2.0 训练与推理 100% 运行在第六代 TPU Trillium 上），2025 年又推进了第七代 TPU **Ironwood**。
- **对外印钞（连顶级竞品都在买单）**：
  - **2025 年 10 月**，Anthropic 与 Google Cloud 达成云合作，获准使用**最高达 100 万颗（up to 1 million）Google 自研 TPU**（Wikipedia `Anthropic` ✅）。
  - **2025 年 9 月起**，Google 与 Crusoe、CoreWeave 等新兴算力云（neoclouds）洽谈在其数据中心部署 TPU；**2025 年 11 月**，Google 与 Meta 洽谈在 Meta AI 数据中心部署 TPU（Wikipedia `Tensor Processing Unit` ✅）。

### 2.3 Google Cloud + 自研硬件飞轮图

```mermaid
flowchart LR
    TPU["AI Infrastructure (Amin Vahdat): TPU v6 Trillium / v7 Ironwood / Axion"]
    DM["Google DeepMind: 低成本训练 Gemini 4 与多模态模型"]
    CONS["Google Labs (Gemini App): 数亿免费用户 Tasks / Agent / Live"]
    DEV["Antigravity (2.0 / CLI): 高并发多智能体工作台"]
    CLOUD["Google Cloud (Thomas Kurian): Vertex AI / Agent Compute Engine / Cloud TPU"]
    REV["2025 云营收 587 亿美元 / 营业利润 139 亿美元 (含 Anthropic 百万颗 TPU 合作)"]
    CAPEX["反哺下一代 TPU 研发与全球数据中心 CapEx"]

    TPU -->|"100% 自研底座支撑"| DM
    TPU -->|"同构算力对外销售/租赁"| CLOUD
    DM -->|"极致推理成本优势"| CONS
    DM -->|"模型与平台一体化"| DEV
    CLOUD -->|"隔离 VM 沙箱与企业安全"| CONS
    CLOUD -->|"Gemini Enterprise 与 Code Assist 收费"| DEV
    CLOUD -->|"企业云订阅 + 算力输出"| REV
    REV -->|"现金流支撑重资产循环"| CAPEX
    CAPEX --> TPU
```

### 2.4 对整个组织生态的“四重提升效应”

1. **成本护城河效应（撑起消费级免费倾销）**：自研 TPU 去掉了高额外部 GPU 溢价，这正是 Google 敢在 2026 年底把高算力消耗的 **Gemini Tasks（190+ 国）**、**Gemini Agent**、**Gemini Live 后台任务（70+ 语言）** 全部以**免费（at no cost）**形态推向大众的底气，同时让 Antigravity 能提供宽松的多智能体额度。
2. **安全运行时输出效应（云基建赋能 C 端）**：Google Labs 的消费级 `Gemini Tasks` 和 `Agent` 标签页并非在手机本地裸跑，而是运行在 **Google Cloud 的 `Agent Compute Engine`** 之中——每用户独立分配硬件隔离虚拟机与红队测试沙箱。企业级云基础设施直接缩短了消费级主动智能体的安全落地周期。
3. **漏斗收口与商业变现效应（避免“叫好不叫座”）**：DeepMind 负责用 Antigravity 和 Gemini 模型赢下开发者与个人心智；**Google Cloud 负责把流量变成企业合同与可预测的 ARR**——一面稳住 `Gemini Code Assist / Gemini CLI` 存量企业席位，一面在 2026 年中让 `Gemini Enterprise` 账号接入 `Antigravity 2.0 / CLI`。
4. **组织权力再平衡效应（为什么 DeepMind 独立性下降）**：把 Google Cloud 的 **587 亿美元营收、139 亿美元利润** 与 **2026-08-06 的 DeepMind 换帅**（Hassabis 卸任 CEO 转 Chairman、Koray Kavukcuoglu 以 SVP 直报 Pichai）放在一起看就豁然开朗——Google 已经不再允许 DeepMind 作为“脱离营收体系的独立学术特区”存在，而是让**研究（DeepMind）、硬件（AI Infra）与变现（Google Cloud）紧耦合为一台全栈印钞机**。

---

## 3. 组织时间线与关键拐点（2023–2026）

| 时间 | 组织 / 战略事件 | 产品结果与因果 | 证据来源 |
|---|---|---|---|
| **2013–2016** | Amir Salek 跨 Technical Infrastructure 与 Google Cloud 建 Custom Silicon；2016 I/O 公布 TPU | 埋下十年后自研算力飞轮的种子 | Wikipedia `TPU` ✅ |
| **2023-04** | Google Brain + DeepMind 合并 → **Google DeepMind**；Jeff Dean 任首席科学家 | 研究线统一，消除内部赛马 | Wikipedia ✅ |
| **2023-12-06** | Gemini 1.0 发布（Hassabis 署名） | 统一研究线首次产出 | [Google 博客](https://blog.google/innovation-and-ai/technology/ai/google-gemini-ai/) ✅ |
| **2024-02** | Bard 更名 Gemini；Google Cloud / Workspace 的 Duet AI 品牌并入 Gemini | 跨部门品牌强行统一，埋下认知混淆 | Wikipedia `Google Gemini` ✅ |
| **2024-12-11** | Gemini 2.0 发布（Hassabis + Koray 署名），确认 **100% 跑在 Trillium TPU**；同日上线 Deep Research | 首次提出“agentic era”与硬件底座闭环 | [Google 博客](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/google-gemini-ai-update-december-2024/) ✅ |
| **2025-06-25** | Google Cloud 开发者团队发布开源 **Gemini CLI**（Taylor Mullen + Ryan J. Salva 署名） | 迎击 Claude Code / Codex CLI，先用免费高配额度抢占终端心智 | [Google 博客](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-cli-open-source-ai-agent/) ✅ |
| **2025-07** | Google 付 **24 亿美元**授权 **Windsurf** 技术，挖角 CEO **Varun Mohan** 等加入 **Google DeepMind** 任 Director of SWE | **Antigravity 的组织与工程基因诞生** | Reuters / TechCrunch / Wikipedia ✅ |
| **2025-10** | **Anthropic 与 Google Cloud 达成最高 100 万颗 TPU 合作** | Google Cloud 硬件资产对外变现进入爆发期 | Wikipedia `Anthropic` ✅ |
| **2025-11-18** | **Antigravity** 与 Gemini 3 同日发布（署名 “The Antigravity Team”） | DeepMind 首次直接下场掌控开发者产品平台 | [Antigravity 博客](https://antigravity.google/blog/introducing-google-antigravity/) ✅ |
| **2026-05-19** | Google I/O：**Antigravity 2.0 + CLI (`agy`) + SDK** 发布（Varun Mohan + Logan Kilpatrick 署名，均属 **Google DeepMind**）；同日宣布 **Gemini CLI 消费线迁移**（Dmitry Lyalin + Taylor Mullen） | **双线彻底分工**：DeepMind 接管全部个人/新一代开发者平台，Google Cloud `Gemini CLI` 退守企业 | [I/O 博客](https://blog.google/innovation-and-ai/technology/developers-tools/google-io-2026-developer-highlights/) / [迁移公告](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) ✅ |
| **2026-06-18** | `Gemini CLI` 停止服务免费与 Google AI Pro/Ultra 个人用户 | 消费级开发者线正式收编至 Antigravity | 同上 ✅ |
| **2026-08-06** | **Hassabis 卸任 DeepMind CEO** 转 Chairman + Alphabet 首席科学家；Jeff Dean 离职创业；**Koray Kavukcuoglu 任 SVP 直报 Pichai** | DeepMind 独立性下降，更深融入公司级产品与商业体系 | [Axios](https://www.axios.com/2026/08/06/googles-ai-leadership-shuffle) ✅ |
| **2026-11-17** | **Gemini Tasks** 免费开放至 190+ 国家/地区（基于 Gemini 4 Hydrogen，**Josh Woodward 署名**） | Google Labs 将消费级 Gemini 推进到“可打电话/付账单/跑隔离 VM” | [Google 博客](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/) ✅ |
| **2026-12-14** | **新 Gemini Agent 标签页**（首发美/加/澳/韩）+ **Gemini Live 后台代办**（全球 70+ 语言，Gemini 4 Live，**Josh Woodward 署名**） | 消费级“连续对话主动智能体”正式上线 | [Google 博客](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/) ✅ |

---

## 4. 针对读者评论的专项解答：为什么在我的 iPhone Gemini App 中看不到 `Agent` 标签页？

> [!NOTE]
> **问题回应（针对文档中 “Agent 标签页 2026-12” 的批注）**：你在自己的 iPhone Gemini App 上暂时看不到新的 `Agent` 标签页是完全正常的。根据 Josh Woodward 于 **2026-12-14** 发布的官方公告 [`Meet the new Gemini agent`](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/) 及文末脚注，当前开放边界如下：
>
> 1. **严格的首发地区白名单**：新版 **`Agent` 标签页**（将日常问答、主动提醒与后台代办整合为一条连续对话）首发**仅限美国、加拿大、澳大利亚、韩国**四个国家（官方脚注 1 还明确排除了英国与欧洲经济区 EEA；中国大陆/港澳台及其他地区均不在首发名单中）。官方原话为：*“starting today ... in the U.S., Canada, Australia, and South Korea ... expanding to more countries early next year.”*（预计 **2027 年初**才会向更多国家扩围）。
> 2. **服务端分批灰度与账号限制**：即便身处上述四国，官方也明确注明 *“ramping up over the coming days to eligible users”*，且受 Google 账号归属地（非仅当前 IP/VPN）、年龄限制以及 Workspace 企业/教育版管理员开关影响。此外，部分子能力有更窄限制：Google Pay 代购仅限美国（脚注 2）、AI 代打电话仅限美/加/澳/新（脚注 3）、短信连接仅限美国 Android 订阅用户 Beta（脚注 4）。
> 3. **你现在在 iPhone 上全球已可用的部分**：
>    - **升级版 Gemini Live 后台任务能力**：同日（2026-12-14）发布，由 Gemini 4 Live 驱动，已面向**全球 70+ 种语言**的 Android / iOS 免费开放（支持开摄像头/共享屏幕交代多件事，锁屏挂断后后台继续生成 Docs/Sheets/草稿）。
>    - **独立 `Tasks` 模式切换**：2026-11-17 发布的首页 Chat / Task 切换功能已覆盖 **190+ 国家/地区**（具体取决于所在区 App 版本与账号资格）。

---

## 5. 深度研究：2026 行业大分化——消费级主动智能体 vs 开发者/重度创造者工作台

你的核心判断——**Gemini 正在向消费级主动智能体（对标 Meta Muse、Grok、Claude Duet）收敛，而 Antigravity / Claude Code / Codex 正向更宏大的开发者与创造者工作台演进**——在 2026 年下半年已经从“趋势猜想”变成了五大 AI 巨头用真金白银与组织重组写下的**既成事实**。

### 5.1 五大巨头“双轨大分化”全景对照（截至 2026-12）

| 巨头 | 消费级主动智能体端（Personal / Proactive Agent） | 开发者与重度创造者端（Developer / Builder Harness） | 消费端变现 / 生态锚点 | 证据级别 |
|---|---|---|---|---|
| **Google** | **Gemini App**（Tasks + `Agent` 标签页 + Gemini Live 后台代办），跑在 Google Cloud Agent Compute Engine 隔离 VM；接管 Gmail / Calendar / Password Manager / Google Pay / 电话 | **Google Antigravity**（2.0 App / CLI / IDE / SDK），多智能体并发、Git worktree、沙箱；`v2.30.0+` 已推出 **Knowledge Work 界面布局**，向非编程重度知识工作扩张 | 免费获客 + Google One 订阅 + Google Cloud / TPU / 广告生态防卫 | ✅ 官方博客 + 官方文档 |
| **Meta** | **`Muse`**（2026-09-08 美区发布，12-07 登陆欧盟；Alexandr Wang 领导的 **Meta Superintelligence Labs** 基于 Muse Spark 打造）：云端独立 VM、可围观浏览器、Sentinel 读写权限、Realtime Avatar 视频化身、专属邮箱、macOS 控制、联动智能眼镜与掌上硬件 **Muse Charm** | 暂未主打独立旗舰 Coding Harness（聚焦消费级智能体与商业交易网络；开放部分 API/OpenRouter） | **不卖广告！** 免费 + \$20/月 + \$100/月，**Zuckerberg 明确靠交易抽成盈利**（接入 Stripe / Shopify / Walmart / Instacart / Expedia / GitHub / Notion） | ✅ Wikipedia `Muse (AI agent)` |
| **Anthropic** | **`Claude Duet`**（注：即口语常说的 “Cloud DUT”；2026-10-21 发布预览，**12-10 扩展至 153 国**，暂不含 EU/UK/瑞士）：**运行在云端虚拟机中，无需用户输入即可主动推送重要提醒**；另加 **`Claude Cowork`**（2026-01 预览桌面本地智能体，09 月直接并入主聊天界面） | **`Claude Code`**（Boris Cherny 领衔，2025-05 GA，2026-02 上线 Security，05 月上线 Dreaming 记忆整合）→ 并裂变出 **`Claude Design`**（2026-04）与 **`Claude Science`**（2026-06）等专业 Harness | Pro / Max / Ultra 订阅 + API / AWS & Google Cloud 托管分发（2026-11 IPO 估值约 1.5 万亿美元） | ✅ Wikipedia `Claude (AI)` / `Anthropic` |
| **OpenAI** | **ChatGPT**（及整合中的桌面“superapp”：计划将 ChatGPT 桌面端、Codex 与 **ChatGPT Atlas** 合并） | **`OpenAI Codex`**（2025-04 CLI → 05 月 Cloud → **2026-02 独立多智能体桌面客户端 + Cerebras 硬件超低延迟 Spark** → 03 月 GPT-5.4 + 收购 Python 工具商 **Astral**；周活超 200 万） | ChatGPT 订阅 + 企业平台授权（官方已将 Codex 定位为**超越软件开发的广义企业智能体平台**） | ✅ Wikipedia `OpenAI Codex` |
| **SpaceXSI（原 xAI）** | **`Grok`**（iOS/Android、深度绑定 X 社交网络、Tesla 车机与 Grokipedia） | **`Grok Build`**（智能体编程工具）+ **`Grok Bot`**（AI 队友）+ 旗下子公司 **`Cursor`**（自 **Grok 4.5** 起与 SpaceXSI 联合开发模型） | X 订阅生态 + 车机/星链/开发工具垂直协同 | ✅ Wikipedia `Grok (chatbot)` |

### 5.2 为什么必须“分家”？两条赛道的底层物理法则完全不同

把产品摆回“组织与工程约束”看，消费端和开发者端之所以在 2026 年集体分叉，是因为它们优化的**核心原语、风险模型与商业模式截然相反**：

| 维度 | 消费级主动智能体（Gemini / Muse / Duet / Grok） | 开发者 / Builder 工作台（Antigravity / Claude Code / Codex / Cursor） |
|---|---|---|
| **交互范式** | **单线程连续对话 + 主动打断/推送（Proactive Push）**——你不用每次开新窗口，智能体在后台盯账单、邮件、行程，有事才提醒你 | **多工作区/多线程编排（Orchestration）**——并发派发子智能体、Swarm、Git worktree、Diff 审阅、长时任务 DAG |
| **核心运行环境** | **云端每人一台常驻硬件隔离虚拟机**（Agent Compute Engine / Meta VM / Duet VM）+ 移动端/眼镜/车机随时唤起 | **本地机器 + 终端 + 沙箱 + 远程 SSH/云端 Harness**，直接操作文件树、浏览器、MCP 与 API |
| **授权与信任边界** | 个人隐私与资金（邮件、短信、密码库、信用卡、代打电话、Sentinel 读写隔离） | 代码库与生产基础设施（权限预设、Hooks 拦截、代码审核、企业合规与审计） |
| **核心行动原语** | **自然语言 + 生态连接器（Connected Apps / UCP / AP2 支付协议）** | **代码即通用行动原语（Code-as-Universal-Action）**——不仅写软件，还能做数据分析、设计原型、科学计算、运营自动化 |
| **演化方向** | **个人操作系统 / 生活管家**（越来越像无界面或语音/随身硬件驱动的“副驾驶生活智能体”） | **超级创造者工作台（For Every Builder）**——从程序员专属 IDE 扩散到 PM、设计师、财务、科学家与知识工作者 |

### 5.3 一个关键预判：为什么“开发者端”的盘子会比“程序员市场”大得多？

从 2026 年三大领先产品的动向，已经能清楚看到“开发者 Harness 泛化为超级工作台”的证据：
- **Antigravity**：官方在 `v2.30.0+` 内置了 **Knowledge Work（知识工作）** 与 **Software Engineering（软件工程）** 双界面布局，官网导航更直接列出 PM、TPM、Sales、Finance、Design、Science、Marketer 等非工程角色。
- **Anthropic**：从 `Claude Code` 出发，直接横向孵化了 `Claude Cowork`（官方承认其大部分代码由 Claude Code 自己写出来）、`Claude Design`（原型/PPT/营销物料）与 `Claude Science`（生物与药物研发）。
- **OpenAI Codex**：2026 年 3 月周活破 200 万后，官方已明确将其定位为**“超越纯软件开发的广义企业级智能体平台”**。

**一句话总结这场大分化**：**消费端智能体解决的是“把琐事交给后台去替我办”（Delegated Life），而 Builder Harness 解决的是“给我一支会写代码、能调工具、可编排的 AI 工程兵团，放大我的创造上限”（Amplified Work）。** 两者的产品基因与组织指标完全不同——这正是 Google 宁愿砍掉 Gemini CLI 消费线、把产品明确切给 **Google Labs（Gemini App）** 与 **Google DeepMind（Antigravity）**，再用 **Google Cloud（营收与基础设施）** 托底的终极原因。

---

## 6. 演化预判与待观察变量（2027 展望）

1. **Google 内部三层协同深化**：`AI Infra`（TPU v7 Ironwood 及后续芯片）继续压缩单位推理成本 → `Google DeepMind`（Gemini 模型 + Antigravity 平台）保住前沿智能与 Builder 入口 → `Google Labs`（Gemini App Agent）抢占个人生活入口与生态交易协议（AP2 / UCP） → `Google Cloud`（Vertex AI / Agent Compute Engine / Enterprise）完成 B2B 与算力变现收口。
2. **Gemini App 的 Chat 与 Tasks 将合并为统一 Agent 入口**：Josh Woodward 已明言 *“Over time, Chat and Tasks will come together”*；预计 2027 年初 `Agent` 标签页向美国/加拿大/澳大利亚/韩国以外市场扩围。
3. **Antigravity 面临的关键考验**：
   - **IDE 表面是否被弱化**：Wikipedia 指出截至 2026-10，原 VS Code 系 `Antigravity IDE` 不支持企业客户且更新放缓，主推重心已明显转向 `Antigravity 2.0 App` 与 `CLI (agy)`。
   - **组织独立性 vs 商业化压力**：2026-08 Hassabis 退居 Chairman、Koray 以 SVP 直报 Pichai 后，DeepMind 的资源调度将更受 Alphabet 整体盈利与云业务指标（以及 Google 广告盘面防守）影响。
4. **行业悬念**：在消费端主动智能体（Gemini Agent、Muse、Duet）接管购物与比价之后，**依赖电商货架与搜索广告的巨头**（如亚马逊、Google 搜索广告本身）将如何与“交易抽成模式”（如 Meta Muse）博弈？（跨公司对照详见同步研究：[alibaba-ai-org-analysis.md](../alibaba/latest.md) 与 [amazon-ai-org-analysis.md](../amazon/latest.md)）。

---

## 7. 事实分级与残留不确定项

### ✅ 已用一手/权威来源核实
- Alphabet 2025 总营收 4,028 亿美元、净利润 1,322 亿美元、广告 2,947 亿美元、**Google Cloud 营收 587 亿美元 / 营业利润 139 亿美元**（Wikipedia 引 SEC Form 10-K，2026-02-05）。
- Amin Vahdat（VP & GM of AI and Infrastructure）主导 Axion 与 TPU v7 Ironwood；Gemini 2.0 100% 跑在 Trillium TPU（官方博客）；Anthropic 与 Google Cloud 达成最高 100 万颗 TPU 合作（Wikipedia）。
- Josh Woodward 官方头衔为 `VP, Google Labs, Gemini app & AI Studio`，署名 2026-11-17 Tasks 与 2026-12-14 Agent 公告（含首发美/加/澳/韩四国与排除英/EEA 脚注）。
- Antigravity 2.0 的 DeepMind 归属（Varun Mohan + Logan Kilpatrick 官方 I/O 2026 署名）与 `Knowledge Work` 布局（`antigravity.google/docs/features.md`）。
- 2026-08-06 Hassabis 卸任 DeepMind CEO 转 Chairman、Koray 任 SVP 直报 Pichai、Jeff Dean 离职创业（Axios）。
- Meta `Muse`（2026-09-08/12-07，Alexandr Wang）、Anthropic `Claude Duet`（2026-10-21/12-10）& `Cowork` & `Code`（Boris Cherny）、OpenAI `Codex`、SpaceXSI `Grok / Grok Build / Cursor`（英文 Wikipedia 对应条目）。

### 🟡 权威二手，仍可进一步加固
- Ryan J. Salva 与 `Gemini Code Assist / Gemini CLI` 归属 Google Cloud（发布博客证实 Ryan J. Salva 为 Senior Director, PM；公开资料指向 Google Cloud，但缺乏 Google 内部 org chart）。
- Antigravity 是否直接源自 Windsurf 代码（开发者反编译发现 Cascade 引用，Google 未官方确认）。
- Google Cloud 与 CoreWeave / Crusoe / Meta 的 TPU 部署洽谈最终是否签署正式合同。

### ⚠️ 尚未公开核实
- Antigravity 在 Google DeepMind 内部的精确团队名称与直属汇报层（Koray 还是其他 VP）。
- Google Labs 与 Google DeepMind 之间针对消费级 Gemini Agent 的精确权责边界与 KPI 分工。
- Gemini CLI 企业线（Code Assist）是否有中长期合并进 Antigravity 的时间表。

---

## 8. 方法论出处

本研究遵循可复用技能 [product-org-analysis / SKILL.md](../../skills/product-org-analysis/SKILL.md) 的五步组织研究法。本轮升级额外沉淀了一个关键判断维度：**永远把“花钱造算力的部门（Infra）”与“把能力变成现金流的部门（Cloud）”画进同一张组织图里**，否则就看不懂为什么研发实验室会向公司级商业意志妥协，也看不懂消费级免费智能体的成本底气从何而来。
