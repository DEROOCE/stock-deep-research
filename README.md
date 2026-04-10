# Stock Deep Research 📊

**终极股票深度调研 AI Skill — 11 阶段 × 12 人格 × 5 维评分**

[English](#english) | [中文](#中文)

---

<a name="中文"></a>

## 简介

Stock Deep Research 是一个为 Claude Code / Cursor 设计的 AI Skill，融合了 6 大主流投资分析框架的精华，打造出一套机构级的股票尽职调查系统。

**一句话概括**：不做预测，只做取证。每个结论必须有数据支撑，每个风险必须被量化。

### 融合了哪些框架

| 来源框架 | 融入的精华 |
|----------|------------|
| [Claude-Code-Stock-Deep-Research-Agent](https://github.com/liangdabiao/Claude-Code-Stock-Deep-Research-Agent) | 8→11 阶段尽调框架、28 Agent 并行架构、交叉验证、信源分级 |
| [ConsensusAI](https://github.com/ancs21/ai-sub-invest) | 12 位大师人格独立分析、共识聚合算法、核心分歧点识别 |
| Druckenmiller Strategy Synthesizer | 5 维确信度评分、确信度分区、仓位映射、宏观环境分析 |
| A 股价值投资 Skill | 财务异常检测 10 项红旗、政策敏感度、股权质押/减持预警 |
| US Stock Analysis Skill | 基本面+技术面双轨、多模型估值 |
| [TradingAgents-CN](https://github.com/hsliuping/TradingAgents-CN) | 多角色辩论决策机制 |

## 核心特性

### 🔬 11 阶段全覆盖

```
Phase 0  调研校准 ─── 投资风格、周期、风险偏好
Phase 1  业务基础 ─── 商业模式画布、产品矩阵、价值链
Phase 2  行业与宏观 ── 行业周期、波特五力、宏观环境
Phase 3  业务拆解 ─── 利润引擎、单位经济、定价权
Phase 4  财务取证 ─── 10 项红旗检测、杜邦分析、同行对比
Phase 5  治理与股权 ── 股权结构、管理层、资本配置
Phase 6  技术与情绪 ── 技术指标、机构持仓、内部人交易
Phase 7  估值与护城河 ─ 7 种估值模型、护城河评级
Phase 8  多人格辩论 ── 6 位大师独立分析 + 共识聚合
Phase 9  风险压力测试 ─ 看空论证、黑天鹅、情景分析
Phase 10 最终裁定 ─── 5 维评分、确信度、操作计划
```

### 🧠 12 位投资大师人格

每次根据标的特征选取 6 位大师独立分析，暴露投资盲点：

Warren Buffett · Charlie Munger · Ben Graham · Peter Lynch · Phil Fisher · Michael Burry · Stanley Druckenmiller · Cathie Wood · Aswath Damodaran · Rakesh Jhunjhunwala · Bill Ackman · Mohnish Pabrai

### ⚡ 3 种执行模式

| 模式 | 时间 | 适用场景 |
|------|------|----------|
| **快速扫描** | ~15 分钟 | 初步筛选，值不值得深入 |
| **标准调研** | ~45 分钟 | 常规投资决策 |
| **深度尽调** | 2-4 小时 | 重大投资决策，24+ Agent 并行 |

### 🌏 三市场支持

- **A 股**：政策敏感度、北向资金、大股东减持、股权质押
- **美股**：13F 机构持仓、SEC Filing、空头数据、回购计划
- **港股**：AH 溢价率、南向资金、红筹/H 股架构差异

## 安装

### Claude Code

```bash
# 克隆到 skills 目录
git clone git@github.com:DEROOCE/stock-deep-research.git ~/.claude/skills/stock-deep-research
```

### Cursor

```bash
# 克隆到 skills 目录
git clone git@github.com:DEROOCE/stock-deep-research.git ~/.cursor/skills/stock-deep-research
```

### 手动安装

将 `SKILL.md` 和 `references/` 文件夹复制到你的 AI agent 的 skills 目录即可。

## 使用方式

安装后直接在对话中使用：

```
用户：深度研究一下贵州茅台 600519

系统：[Phase 0] 请确认以下参数：
      1. 投资风格？(价值/成长/GARP/红利/困境反转)
      2. 持有周期？(短期/中期/长期)
      3. 风险偏好？(保守/平衡/激进)
      4. 研究深度？(快速扫描/标准调研/深度尽调)

用户：价值投资，长期持有，保守，深度尽调

系统：[启动深度尽调模式]
      [部署 24 个并行 Agent 执行 Phase 1-6...]
      ...
      
输出：RESEARCH/STOCK_600519_贵州茅台/
      🟢🟢 高确信 | 确信度: 72/100
      合理价值: ¥2,150 | 当前: ¥1,680 | 安全边际: 22%
      护城河: ⭐⭐⭐⭐⭐ (5/5)
```

### 更多示例

```
# 美股分析
分析一下 NVDA 值不值得买

# 港股分析
帮我看看腾讯 00700.HK

# 股票对比
对比 AAPL 和 MSFT 哪个更值得投资

# 快速扫描
快速扫描一下 TSLA，看看值不值得深入研究
```

## 项目结构

```
stock-deep-research/
├── SKILL.md                    # 主 Skill 文件（核心）
├── references/
│   ├── analyst-personas.md     # 12 位大师人格分析框架
│   ├── financial-forensics.md  # 财务取证方法论（10 项红旗）
│   ├── valuation-models.md     # 7 种估值模型详解
│   └── report-template.md      # 报告模板集
├── README.md
└── LICENSE
```

## 输出报告结构

深度尽调模式会生成完整的报告目录：

```
RESEARCH/STOCK_[代码]_[公司名]/
├── 00_Executive_Summary.md       # 执行摘要（信号灯 + 核心结论）
├── 01_Business_Foundation.md     # 业务基础
├── 02_Industry_Macro.md          # 行业与宏观
├── 03_Business_Deep_Dive.md      # 业务拆解
├── 04_Financial_Forensics.md     # 财务取证
├── 05_Governance.md              # 治理与股权
├── 06_Technical_Sentiment.md     # 技术面与情绪
├── 07_Valuation_Moat.md          # 估值与护城河
├── 08_Multi_Persona_Debate.md    # 多人格辩论
├── 09_Risk_Analysis.md           # 风险压力测试
├── 10_Final_Verdict.md           # 最终裁定
├── Financial_Data/               # 财务数据表格
├── Valuation/                    # 估值计算明细
└── sources.md                    # 信源列表（A-D 分级）
```

## 免责声明

⚠️ **本项目不构成投资建议。** 所有投资存在风险，包括本金损失。本工具仅供教育和研究用途。投资决策前请自行进行尽职调查并咨询合格的财务顾问。过往业绩不代表未来表现。

---

<a name="english"></a>

## English

### Overview

Stock Deep Research is an AI Skill designed for Claude Code / Cursor that combines the best elements from 6 major investment analysis frameworks into an institutional-grade stock due diligence system.

**Core philosophy**: No predictions — only forensics. Every conclusion must be data-backed, every risk must be quantified.

### Key Features

- **11-Phase Framework**: Business foundation → Industry & macro → Business deep dive → Financial forensics → Governance → Technical & sentiment → Valuation & moat → Multi-persona debate → Risk war-gaming → Final verdict
- **12 Investment Master Personas**: Warren Buffett, Charlie Munger, Ben Graham, Peter Lynch, Phil Fisher, Michael Burry, Stanley Druckenmiller, Cathie Wood, Aswath Damodaran, Rakesh Jhunjhunwala, Bill Ackman, Mohnish Pabrai
- **3 Execution Modes**: Quick scan (~15min), Standard research (~45min), Deep due diligence (2-4hrs with 24+ parallel agents)
- **10-Point Financial Red Flag Detection**: Accounts receivable anomalies, cash flow divergence, inventory issues, margin manipulation, and more
- **7 Valuation Models**: DCF, Reverse DCF, DDM, Relative valuation, Historical range, Scenario analysis, SOTP
- **5-Dimension Conviction Score**: Business quality (25%), Financial quality (20%), Governance (15%), Valuation attractiveness (25%), Catalysts/Risks (15%)
- **Multi-Market Support**: A-shares (China), US stocks, HK stocks

### Installation

```bash
# Claude Code
git clone git@github.com:DEROOCE/stock-deep-research.git ~/.claude/skills/stock-deep-research

# Cursor
git clone git@github.com:DEROOCE/stock-deep-research.git ~/.cursor/skills/stock-deep-research
```

### Usage

Simply chat with your AI agent:

```
User: Deep research on AAPL

System: [Phase 0] Please confirm:
        1. Investment style? (Value/Growth/GARP/Dividend/Turnaround)
        2. Holding period? (Short/Medium/Long-term)
        3. Risk tolerance? (Conservative/Balanced/Aggressive)
        4. Research depth? (Quick scan/Standard/Deep due diligence)
```

### Disclaimer

⚠️ **This project does NOT constitute investment advice.** All investments involve risk, including loss of principal. This tool is for educational and research purposes only. Always conduct your own due diligence and consult qualified financial advisors before making investment decisions.

## Credits

This project synthesizes ideas and frameworks from:

- [Claude-Code-Stock-Deep-Research-Agent](https://github.com/liangdabiao/Claude-Code-Stock-Deep-Research-Agent) by liangdabiao
- [ConsensusAI / ai-sub-invest](https://github.com/ancs21/ai-sub-invest) by ancs21
- [TradingAgents-CN](https://github.com/hsliuping/TradingAgents-CN) by hsliuping
- [Stock-Analysis-Skill](https://github.com/liusai0820/Stock-Analysis-Skill) by liusai0820
- Druckenmiller investment philosophy and conviction framework
- Microsoft Research R&D-Agent-Quant concepts

## License

MIT License — see [LICENSE](LICENSE) for details.
