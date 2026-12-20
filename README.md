# product-org-research · 组织感知的产品研究公开仓

摘要：用“组织感知产品研究法”持续追踪科技巨头 AI 真实部门、汇报线、云芯片飞轮与智能体产品演进；严格增新不删旧、按语义化版本归档全部公开研究快照。

> **当前仓库版本**：`v0.3.0`（正式发布日期：2026-12-20，北京时间）
> **仓库定位**：Single Public Monorepo（单一公开仓库），托管方法论技能与多巨头组织研究报告，所有资料均源自公开权威信息。

## 为什么做这个仓库

产品功能是“果”，**人、真实一级部门、汇报线、损益表（P&L）归属与自研算力飞轮**才是“因”。本仓库拒绝用“产品线 A/B”等临时占位标签掩盖组织边界，而是通过官方博客署名、财报分部、全员信与开源仓库信号，还原科技巨头 AI 产品的真实组织图谱，并持续按版本跟进演化。

## 报告与技能版本总索引

| 模块 / 研究对象 | 当前版本 | 正式发布日期（北京时间） | 最新正式版 | 历史冻结快照（增新不删旧） | 演进账本 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Google**（Gemini / Search AI Mode / Antigravity） | `v0.4.0` | 2026-12-20 | [latest.md](reports/google/latest.md) | [v0.1.0](reports/google/editions/v0.1.0_2026-12-19.md) · [v0.2.0](reports/google/editions/v0.2.0_2026-12-19.md) · [v0.3.0](reports/google/editions/v0.3.0_2026-12-20.md) · [v0.4.0](reports/google/editions/v0.4.0_2026-12-20.md) | [CHANGELOG](reports/google/CHANGELOG.md) |
| **阿里巴巴**（Alibaba / 通云哥 / ATH） | `v0.1.0` | 2026-12-20 | [latest.md](reports/alibaba/latest.md) | [v0.1.0](reports/alibaba/editions/v0.1.0_2026-12-20.md) | [CHANGELOG](reports/alibaba/CHANGELOG.md) |
| **亚马逊**（Amazon / AWS / Ergo） | `v0.1.0` | 2026-12-20 | [latest.md](reports/amazon/latest.md) | [v0.1.0](reports/amazon/editions/v0.1.0_2026-12-20.md) | [CHANGELOG](reports/amazon/CHANGELOG.md) |
| **字节跳动**（ByteDance / Seed / Flow / 火山） | `v0.1.0` | 2026-12-20 | [latest.md](reports/bytedance/latest.md) | [v0.1.0](reports/bytedance/editions/v0.1.0_2026-12-20.md) | [CHANGELOG](reports/bytedance/CHANGELOG.md) |
| **腾讯**（Tencent / 混元 / WXG / CSIG） | `v0.1.0` | 2026-12-20 | [latest.md](reports/tencent/latest.md) | [v0.1.0](reports/tencent/editions/v0.1.0_2026-12-20.md) | [CHANGELOG](reports/tencent/CHANGELOG.md) |
| **跨公司横向对比**（五巨头全景对照） | `v0.2.1` | 2026-12-20 | [latest.md](reports/comparative/latest.md) | [v0.1.0](reports/comparative/editions/v0.1.0_2026-12-20.md) · [v0.2.0](reports/comparative/editions/v0.2.0_2026-12-20.md) · [v0.2.1](reports/comparative/editions/v0.2.1_2026-12-20.md) | [CHANGELOG](reports/comparative/CHANGELOG.md) |
| **方法论技能** `product-org-analysis` | `v0.4.1` | 2026-12-20 | [SKILL.md](skills/product-org-analysis/SKILL.md) | Git Tag 历史追踪 | [根账本](CHANGELOG.md) |
| **协作技能** `intent-alignment` | `v0.2.0` | 2026-12-20 | [SKILL.md](skills/intent-alignment/SKILL.md) | Git Tag 历史追踪 | [根账本](CHANGELOG.md) |

## 目录结构

```text
product-org-research/
├── README.md                         # 总览与实时版本索引表
├── AGENTS.md                         # 仓库治理契约（意图对齐、术语、快照不可变、自主发布与请示边界）
├── CHANGELOG.md                      # 仓库级增量演进账本（只增不删）
├── LICENSE                           # Apache-2.0
├── skills/
│   ├── product-org-analysis/SKILL.md # 组织感知产品研究法（五步法 + 三级证据分级）
│   └── intent-alignment/SKILL.md     # ASR 口述意图对齐与软件工程化表达重构技能
└── reports/
    ├── google/                       # latest.md + CHANGELOG.md + editions/ (v0.1.0–v0.4.0)
    ├── alibaba/                      # latest.md + CHANGELOG.md + editions/ (v0.1.0)
    ├── amazon/                       # latest.md + CHANGELOG.md + editions/ (v0.1.0)
    ├── bytedance/                    # latest.md + CHANGELOG.md + editions/ (v0.1.0)
    ├── tencent/                      # latest.md + CHANGELOG.md + editions/ (v0.1.0)
    └── comparative/                  # latest.md + CHANGELOG.md + editions/ (v0.1.0–v0.2.1)
```

## 版本管理与“增新不删旧”原则

1. **Append-Only（增新不删旧）**：`reports/<company>/editions/vX.Y.Z_YYYY-MM-DD.md` 一旦落盘即视为冻结历史原件，**严禁删除、覆盖或事后篡改**。每次修订必须新建更高版本快照，再同步更新对应 `latest.md`、`CHANGELOG.md` 与本页索引表。
2. **SemVer（Semantic Versioning，语义化版本控制）**：
   - `MAJOR`：目标公司发生重大组织重组或报告核心预判翻转；
   - `MINOR`：新增研究维度（如算力芯片飞轮、新季财报）、新增覆盖公司或重大事实核验升级；
   - `PATCH`：勘误、补充一手来源链接、图表或排版修复。
3. **证据分级**：全仓报告统一标注 `✅ 一手/权威来源已核实`、`🟡 权威二手待进一步核实`、`⚠️ 推断/未获公开证实`。
4. **公开资料边界**：本仓仅收录公开可查的一手/权威资料及分析推断，不含任何私有业务数据、本机路径或凭证。

## 许可证

本仓库采用 [Apache License 2.0](LICENSE)。
