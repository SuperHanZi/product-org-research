# Google vs. 阿里巴巴 vs. 亚马逊：2026 智能体时代组织架构与算力飞轮横向对比

摘要：横向对照 Google、阿里巴巴与亚马逊的顶层重组、云利润引擎、自研芯片飞轮及消费与开发者智能体双轨分化，提炼组织演化规律与 2027 观察指标。

> **版本号**：v0.1.0（正式发布日期：2026-12-20，北京时间）
> **关联单公司基线**：[Google v0.3.0](../google/latest.md) ｜ [阿里巴巴 v0.1.0](../alibaba/latest.md) ｜ [亚马逊 v0.1.0](../amazon/latest.md)
> **研究方法**：[product-org-analysis v0.3.0](../../skills/product-org-analysis/SKILL.md)

> [!IMPORTANT]
> **证据分级沿用说明**：本横向对比汇总三份单公司报告的已核实事实与推演结论，继续严格区分 `✅ 一手/权威来源已核实`、`🟡 权威二手待进一步核实` 与 `⚠️ 推断/未获公开证实`。下一版 `v0.2.0` 将纳入并行研究中的**字节跳动（ByteDance）**与**腾讯（Tencent）**。

---

## 0. 核心结论速览

三家拥有全球顶级公共云与自研芯片能力的巨头，在 2025–2026 年走出了**高度同构的组织收敛路径**：

1. **顶层权力全面上收（Re-centralization）**：分散的实验室特区或“分拆独立”实验全部终止，由集团最高层直接把**基础模型 + 自研算力 + 智能体平台**捏合进同一张战略图纸。
2. **重资产“造算力 + 卖云”成为双轨智能体的共同底盘**：无论是 Google Cloud（营业利润率 23.7%）、AWS（35.4%）还是阿里云合并平头哥后的 AI 云与算力服务（14.5%），都在用**低成本自研芯片 + 企业云利润**托举上层高能耗的消费级免费智能体与开发者工作台。
3. **上层入口彻底分化为两种物理法则**：一边是面向大众的 **Proactive Personal Agent（消费级主动智能体）**——核心在云端隔离虚拟机、生活/交易连接器与主动提醒；另一边是面向开发者与知识工作者的 **Builder Agent Harness（创造者智能体运行工作台）**——核心在代码即通用行动原语、多智能体并发编排、本地/沙箱混合运行与企业治理。

---

## 1. 三巨头全景横向对照矩阵（截至 2026-12）

| 对比维度 | Google | Alibaba（阿里巴巴） | Amazon（亚马逊） | 证据级别 |
| :--- | :--- | :--- | :--- | :--- |
| **顶层组织收拢动作** | 2026-08-06 Demis Hassabis 卸任 DeepMind CEO 转任 Chairman 与 Alphabet 首席科学家；Koray Kavukcuoglu 以 SVP 直报 Sundar Pichai | 2026-03-16 吴泳铭（Eddie Wu）三重身份挂帅：集团 CEO + 阿里云董事长兼 CEO + 直管 **Alibaba Token Hub（ATH）**（五大单元） | 2025-12-17 双重重组：Peter DeSantis 直报 Andy Jassy 统合 **AGI/FMR + Annapurna 芯片 + 量子计算**；AWS 新设一级 `Agentic AI` 事业群（Swami Sivasubramanian） | `✅` |
| **真实一级部门分工** | 4 条柱子：`Google DeepMind`、`Google Labs & Gemini App`、`Google Cloud`、`AI & Technical Infrastructure` | 3 大实权集群：`ATH 事业群`、`AI 云与算力服务`（阿里云 + 平头哥）、`阿里电商事业群`（含跨境 B2B Alibaba.com） | 4 大官方一级组织：`统一模型/芯片/量子底座`、`AWS`、`Devices & Services`、`Worldwide Amazon Stores` | `✅` |
| **云业务营收与利润引擎** | **Google Cloud** FY2025 营收 **US\$58.7B**、营业利润 **US\$13.9B**（利润率 **23.7%**），Alphabet 总营收 US\$402.8B | **AI 云与算力服务** Q2 FY2027 单季营收 **609.73 亿元人民币**（+53%）、EBITA **88.38 亿元人民币**（利润率 **14.5%**）；叠加电商 EBITA **388.51 亿元**对冲 **AI 实验室与应用** 单季 **105.03 亿元**亏损 | **AWS** FY2025 营收 **US\$128.7B**（+20%）、营业利润 **US\$45.6B**（利润率 **35.4%**，以 **18.0%** 营收贡献集团 **57.0%** 营业利润） | `✅` |
| **自研芯片与 CapEx 飞轮** | Amin Vahdat 统领 **TPU v6 Trillium / v7 Ironwood** 与 **Axion CPU**；Gemini 2.0 训练推理 100% 跑 TPU；向 Anthropic 开放最高 **100 万颗 TPU** | **平头哥（T-Head）真武 PPU**（上云超 10 万片，M890 → V900）；三年 **3,800 亿元人民币** CapEx 承诺中 18 个月已投约 **2,401 亿元**（平头哥港股递表属 `🟡`） | **Annapurna Labs Trainium 2/3/4** 与 **Inferentia**；FY2026 集团 CapEx 指引约 **US\$200B**；与 FMR 合署产出 `Amazon Ergo`；锁定 Anthropic 与 OpenAI 各 **US\$100B+** 算力承诺 | `✅`（标注项除外） |
| **开源 vs 闭源策略** | 闭源旗舰 **Gemini 4** + 开放权重 **Gemma**（区分研究输出与产品垄断） | **分层开源**：中小尺寸 **Apache 2.0** 卡位生态（`Qwen4-35B-A3B`）+ 超大参数商业授权门槛 + 闭源旗舰 **`Qwen4-Max`** 变现 | 从闭源 Nova 转向**补强开放权重**：2026-12-01 发布 1.1T 开源权重 **`Amazon Ergo`** + 开源通用框架 **`Strands Harness`** | `✅` |
| **消费级主动智能体（Proactive Personal Agent）** | **`Gemini App`**（`Tasks` + `Agent` 标签页 + `Live`，Josh Woodward / Google Labs），跑在 Cloud `Agent Compute Engine` 隔离虚拟机 | **`千问 App`**（打通淘宝、淘宝闪购、支付宝原生支付、飞猪、高德 + AI 眼镜）与 **`夸克 Quark`** 双品牌（吴嘉，全平台 MAU 破 3 亿） | 防御性有限合流：`Alexa+`（Panos Panay）与 `Rufus`（Doug Herrington）合并为 **`Alexa for Shopping`**（2026-05），配 `Buy for Me` 跨站代购 | `✅` |
| **开发者与专业工作台（Builder Harness）** | 停服消费线 `Gemini CLI`（Google Cloud），收敛至 DeepMind **`Antigravity`**（2.0 App / CLI / SDK，含 `Knowledge Work` 布局） | 商业 **`Qoder`** 与开源 **`Qwen Code 1.0`** 合流底层运行底座 + **`通义灵码`**（中国境内政企）+ 企业 `Wukong / QwenWork` + 跨境 `Accio Work` | AWS **`Kiro`** + 开源 **`Strands Harness / Box`** + 收费治理原语 **`Bedrock AgentCore`**（`Q Developer` 受供应链事故拖累） | `✅` |
| **最核心的结构性张力** | DeepMind 研究独立性下降 vs 广告盘防守；原 VS Code 系 `Antigravity IDE` 不支持企业客户且更新放缓 | 工业化大兵团集权 vs 顶尖研究者留存（2026-03 林俊旸离职）；中国境外地缘合规阻碍企业大客户付费；千问/夸克品牌重叠 | 与头号云租户 **Anthropic（`Claude Code`）** 在运行框架层正面冲突；强 P&L 分裂（零售起诉 Perplexity，AWS 同季却签其为云客户）；巨额 CapEx 压低自由现金流 | `✅ / ⚠️` |

---

## 2. 跨巨头共同架构模式图

```mermaid
flowchart LR
    Infra["底座层: 自研 AI 芯片与全球数据中心 (TPU / 真武 PPU / Trainium)"]
    Cash["输血层: 公共云利润与核心现金牛 (Google Cloud / AWS / 阿里云 + 电商)"]
    Model["智能层: 前沿多模态与开源权重分层 (Gemini 4 / Qwen4 / Nova + Ergo)"]
    C_End["C 端主动智能体: 隔离 VM + 交易支付闭环 (Gemini Agent / 千问 / Alexa for Shopping)"]
    B_End["B 端与 Builder 工作台: 多智能体运行框架 (Antigravity / Qoder + Qwen Code / Kiro + Strands)"]
    CapEx["商业闭环: 云订阅 + 算力出租 + 广告与交易防守反哺下一轮 CapEx"]

    Infra -->|"压低推理成本 / 免除外部 GPU 溢价"| Model
    Infra -->|"同构算力对外变现"| Cash
    Cash -->|"交叉补贴高算力消耗入口"| Model
    Model -->|"输出基础能力"| C_End
    Model -->|"模型与运行框架协同"| B_End
    C_End -->|"保卫入口与交易抽成"| CapEx
    B_End -->|"锁定企业开发工作流与 API 消耗"| CapEx
    Cash -->|"云收入与营业利润"| CapEx
    CapEx --> Infra
```

---

## 3. 从组织规律看三家巨头的战略分化差异

### 3.1 “进攻型平台收编” vs “生态交易闭环” vs “基建解耦防守”

| 战略母题 | Google（进攻型全栈收编） | 阿里巴巴（交易生态与 Token 电网集权） | 亚马逊（基础设施解耦与现金牛防守） |
| :--- | :--- | :--- | :--- |
| **第一核心护城河** | 全栈自研闭环（TPU → Gemini 4 → 隔离 VM → Android/Workspace/Search 分发） | “通云哥”成本体系 + **中国境内最完整的支付与电商履约闭环**（淘宝/支付宝/飞猪/高德） | 全球最大云基础设施与企业客户黏性（AWS 35.4% 营业利润率）+ 零售履约网络 |
| **面对消费端去中介化的姿态** | 主动自我革命：让 `Gemini Agent` 整合邮箱、日历、密码库与支付协议（AP2 / UCP） | 主动进攻：用千问 App 直接把自然语言诉求导入淘宝闪购与支付宝原生交易 | **强硬法律与协议防守**：起诉 Perplexity Comet 自动化代购，只推自控的 `Alexa for Shopping` 与 `Buy for Me` |
| **面对开发者 Harness 竞争的姿态** | 果断砍掉产品侧冗余（`Gemini CLI` 消费线退场），把未来押在 DeepMind 原生平台 `Antigravity` | 务实合流：把研究线开源 `Qwen Code` 与云商业线 `Qoder` 的底座合并，并用开源换全球开发者漏斗 | **三层解耦**：开源框架（`Strands`）+ 开源权重（`Ergo`）+ 闭源收费治理层（`AgentCore`），既防 Anthropic 绑架又吃双边算力红利 |

### 3.2 关键方法论启示

1. **云利润率决定消费端免费倾销的耐力**：三巨头之所以敢投入巨额 CapEx 并长期补贴免费智能体，根本原因是背后有高利润率现金牛（AWS 营业利润占集团 57.0%、Google 广告与云双引擎、阿里电商 EBITA 叠加云算力利润）与自研芯片成本护城河。
2. **组织合流速度决定开发者工具成败**：无论是 Google 把消费线从 `Gemini CLI` 收拢进 `Antigravity`，还是阿里把 `Qoder` 与 `Qwen Code` 运行底座合并，还是亚马逊在 2025-12 把 FMR 模型与 Annapurna 芯片拉到同一位 SVP 底下每周合署办公——2026 年胜出的组织都在**消除“做模型的、做芯片的、做智能体工作台的”三者之间的汇报线隔墙**。
3. **品牌名越混杂，往往说明内部赛马越剧烈**：`Gemini` 横跨 Google 三大部门，`Qwen / 通义` 涉及 ATH 与阿里云及跨境团队，`Alexa` 则被用来缝合硬件与零售双头。研究时必须穿透品牌名、回到官方署名和财报分部。

---

## 4. 2027 年核心观察指标（Watchlist）

| 观察对象 | 关键触发信号 | 对应预判验证点 |
| :--- | :--- | :--- |
| **Google** | `Agent` 标签页在美/加/澳/韩之外扩围节奏；`Antigravity IDE` 是否重启更新或彻底让位于 2.0 App 与 CLI | DeepMind 在 SVP 直报架构下能否平衡前沿研究速度与 Cloud 商业化KPI |
| **阿里巴巴** | `平头哥 V900` 2027 Q1 量产与独立融资进展；`千问 / 夸克` 后台合体与 `Wukong / QwenWork` 品牌收敛 | 大兵团治理下开源生态优势能否在中国境外突破地缘合规封锁 |
| **亚马逊** | `Amazon Ergo` 与 `Nova` 是否收敛为 Trainium4 原生开放权重家族；`Alexa for Shopping` 是否开放受控外部协议 | AWS 在 Anthropic 上市后能否稳住 `Bedrock` 与 `AgentCore` 中台收费能力 |
| **跨行业悬念** | 无独立超级公有云高利润引擎的公司（如字节跳动）与中国境内掌握最强社交关系链的巨头（如腾讯）如何走出不同飞轮 | 将在 `v0.2.0` 中结合两份并行研究报告完成五巨头对比 |

---

## 5. 待核实边界与局限性说明

- **数据口径差异**：三家公司的财年截止日与披露粒度不同（Alphabet 与 Amazon 为自然年 FY2025；阿里巴巴为财年制，最新引用至 2026 年 9 月季度即 Q2 FY2027），跨公司利润率对比仅用于观察结构性交叉补贴逻辑，不作严格会计科目等同。
- **单公司报告中的 `🟡` / `⚠️` 项**：平头哥 2026-11 港股递表细节、林俊旸离职内部摩擦细节、亚马逊拟约 US\$7.5B 收购 Decart 及 Covariant 报价报道、`Gemini CLI` 精确内部 BU 层级、Antigravity 与 Windsurf 代码直接继承关系等仍以各单公司报告末尾分级为准。
