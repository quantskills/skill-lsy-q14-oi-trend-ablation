---
name: skill-lsy-q14-oi-trend-ablation
description: Run a pre-registered, reproducible one-variable ablation testing whether open-interest expansion confirms Chinese commodity and CFFEX futures price trends net of realistic transaction costs. Use when evaluating open-interest confirmation gates on CTA trends.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: skill-lsy-q14-oi-trend-ablation
  repository_url: https://github.com/quantskills/skill-lsy-q14-oi-trend-ablation
  project_type: skill
  license: GPL-3.0-only
  maintainer: LiangShuYuan / Xyy
  catalog:
    category: "03"
    subcategory: 03.futures-commodity
  workflow:
    primary_stage: evaluation
    workflow_stages:
    - factor-generation
    - backtesting
    - evaluation
  tags:
  - futures
  - open-interest
  - trend-following
  - ablation
  - negative-result
  requires: []
  summary_zh: 预注册单变量消融研究：在 36 个商品期货及中金所品种上检验持仓量变化能否为价格趋势带来扣费后增量。
  summary_en: Pre-registered ablation testing whether open-interest expansion adds net-of-cost value to Chinese commodity and CFFEX futures trends.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: natural-language
---

# 期货情绪与资金代理相对价格趋势有多少增量 (`skill-lsy-q14-oi-trend-ablation`)

> **量枢院（LiangShuYuan）社区共创项目** · 期次：`LSY-04` · 任务编号：`LSY04-Q14` · 成员作者：**Xyy**

## 定位与适用场景

- **中文简介**：预注册单变量消融研究：在 36 个商品期货及中金所品种上检验持仓量变化能否为价格趋势带来扣费后增量。
- **English Summary**: Pre-registered ablation testing whether open-interest expansion adds net-of-cost value to Chinese commodity and CFFEX futures trends.
- **触发与适用场景**：Run a pre-registered, reproducible one-variable ablation testing whether open-interest expansion confirms Chinese commodity and CFFEX futures price trends net of realistic transaction costs. Use when evaluating open-interest confirmation gates on CTA trends.

## 仓库入口与结构

本仓库包含以下子模块/执行说明，运行时请以本根目录声明为统一入口并按需加载对应子说明：

- [`开发产物/SKILL.md`](开发产物/SKILL.md)
- [`生产产物/SKILL.md`](生产产物/SKILL.md)

核心文档与证据入口：

- [`README.md`](README.md)
- [`README.en.md`](README.en.md)
- [`研究报告.md`](研究报告.md)
- [`成果说明.md`](成果说明.md)

主要目录：`references/`、`results/`、`开发产物/`、`生产产物/`

## 多端运行时兼容（5 Runtimes）

| 运行时 | 加载入口 | 说明 |
|---|---|---|
| Claude Code | 根目录 `SKILL.md` | 直接读取声明、仓库文档与脚本目录 |
| Codex | 根目录 `SKILL.md` | 作为规范入口指导任务执行与复现 |
| Cursor | 根目录 `SKILL.md` | 结合仓库规则与脚本运行研究流程 |
| Hermes | 根目录 `SKILL.md` | 便携加载并遵守下方风险边界约束 |
| OpenClaw | 根目录 `SKILL.md` | 按声明的分类与工作流阶段调用 |

## 风险边界、社区声明与开源协议

- **数据来源（Data Source）**：Chinese commodity futures (36 varieties, 2016–2025) and CFFEX financial futures sourced via PandaData; derived evidence archived in `results/`.
- **核心假设（Assumptions）**：Same-contract settlement-to-settlement returns remove roll jumps; uniform per-side basis-point costs approximate realistic futures friction.
- **关键参数（Parameters）**：60-day momentum baseline, 5-day OI change gate, 5-day rebalance frequency, 2bp/5bp/10bp cost grid, and 500-draw permutation tests.
- **适用限制（Limitations）**：Exchange-wide open interest is an aggregate figure that cannot sign net long vs. short capital flows; uniform bps cost ignores variety-specific tick granularity.
- **风险边界（Risk Boundary）**：Published as a transparent negative research result for education and methodology study; not investment advice.
- **研究与教育用途 / 非投资建议**：本项目仅用于量化研究与教育学习，**不构成任何投资建议**、交易推荐或收益承诺；历史回测与样本分析不代表未来表现。
- **社区项目声明**：本项目为量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **Xyy** 贡献的 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：[GNU GPL-3.0-only](LICENSE)
