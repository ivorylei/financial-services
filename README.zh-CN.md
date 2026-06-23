# Claude for Financial Services(金融服务版 Claude)

[English](./README.md) | **简体中文**

为我们最常见的金融服务工作流——投资银行、股票研究、私募股权、财富管理——提供参考用的 Agent、技能(Skill)和数据连接器。

这里的一切都**源自同一套代码,提供两种用法**:既可作为 [Claude Cowork](https://claude.com/product/cowork) 插件安装,也可通过 [Claude Managed Agents API](https://docs.claude.com/en/api/managed-agents) 部署到你自己的工作流引擎背后。相同的 system prompt,相同的技能——运行在哪里由你决定。

> [!IMPORTANT]
> 本仓库中的任何内容都不构成投资、法律、税务或会计建议。这些 Agent 起草的是分析师的工作成果——模型、备忘录、研究笔记、对账——供有资质的专业人士审阅。它们不做投资推荐、不执行交易、不绑定风险、不向账簿过账、不审批开户;每一项输出都会暂存以待人工签字确认。你有责任核验输出,并确保符合适用于你所在机构的法律法规。

仓库包含什么:

- **[Agents(智能体)](#agents)** —— 有名字的、端到端的工作流 Agent(Pitch Agent、Market Researcher、GL Reconciler……)。每个都同时以 Cowork 插件**和** [Claude Managed Agent 模板](./managed-agent-cookbooks)的形式提供,后者通过 `/v1/agents` 部署。
- **[垂直插件(Vertical plugins)](#vertical-plugins)** —— 底层的技能、斜杠命令和数据连接器,按金融服务(FSI)垂直领域打包。如果你只想要 `/comps`、`/dcf`、`/earnings` 和连接器,而不需要完整 Agent,可以单独安装它们。

## Agents

每个 Agent 都以它所运行的工作流命名。它们是起点:安装与你工作匹配的那些,然后按你所在机构的做法调整 prompt、技能和连接器。

每个 Agent 插件都是**自包含的**——它打包了自己用到的技能,所以安装该 Agent 就够了。

| 职能 | Agent | 功能 |
|---|---|---|
| **覆盖与顾问** | **[Pitch Agent](./plugins/agent-plugins/pitch-agent)** | 可比公司、先例交易、LBO → 品牌路演 deck,端到端 |
| | **[Meeting Prep Agent](./plugins/agent-plugins/meeting-prep-agent)** | 每次客户会议前的简报包 |
| **研究与建模** | **[Market Researcher](./plugins/agent-plugins/market-researcher)** | 板块或主题 → 行业概览、竞争格局、同业可比、投资想法清单 |
| | **[Earnings Reviewer](./plugins/agent-plugins/earnings-reviewer)** | 财报电话会 + 文件 → 更新模型 → 笔记草稿 |
| | **[Model Builder](./plugins/agent-plugins/model-builder)** | DCF、LBO、三表、可比——直接在 Excel 中 |
| **基金管理与财务运营** | **[Valuation Reviewer](./plugins/agent-plugins/valuation-reviewer)** | 摄入 GP 报送包,运行估值模板,暂存 LP 报告 |
| | **[GL Reconciler](./plugins/agent-plugins/gl-reconciler)** | 发现差异(break)、追溯根因、路由签字 |
| | **[Month-End Closer](./plugins/agent-plugins/month-end-closer)** | 计提、滚动结转、差异说明 |
| | **[Statement Auditor](./plugins/agent-plugins/statement-auditor)** | 在分发前审计 LP 报表 |
| **运营与开户** | **[KYC Screener](./plugins/agent-plugins/kyc-screener)** | 解析开户文件、运行规则引擎、标记缺口 |

关于 Managed Agent 部署——`agent.yaml`、叶子工作者(leaf-worker)子 Agent、steering 事件示例,以及每个 Agent 的安全说明——参见 **[managed-agent-cookbooks/](./managed-agent-cookbooks)**。

## 仓库结构

```
plugins/
  agent-plugins/               # 有名字的 Agent —— 每个一个自包含插件
  vertical-plugins/            # 按 FSI 垂直领域打包的技能 + 命令,以及 MCP 连接器
  partner-built/               # 合作伙伴编写的插件(LSEG、S&P Global)
managed-agent-cookbooks/       # Claude Managed Agent cookbook —— 每个 Agent 一个目录
claude-for-msft-365-install/   # 用于部署 Claude Microsoft 365 加载项的管理工具
scripts/                       # deploy-managed-agent.sh · check.py · validate.py · orchestrate.py · sync-agent-skills.py
```

## 快速上手

### Cowork

在 Cowork 中,打开 **Settings → Plugins → Add plugin**,二选一:

- **粘贴本仓库 URL** —— `https://github.com/anthropics/financial-services` —— 然后从市场列表中挑选你想要的 Agent 和垂直插件;或者
- **上传 zip** —— 将 `plugins/` 下的任意目录打包(例如 `plugins/agent-plugins/pitch-agent/`)并拖入。

### Claude Code

```bash
# 添加市场(marketplace)
claude plugin marketplace add anthropics/financial-services

# 核心技能 + 连接器(先装这个)
claude plugin install financial-analysis@claude-for-financial-services

# 有名字的 Agent —— 按需挑选
claude plugin install pitch-agent@claude-for-financial-services
claude plugin install gl-reconciler@claude-for-financial-services
claude plugin install market-researcher@claude-for-financial-services

# 垂直技能包
claude plugin install investment-banking@claude-for-financial-services
claude plugin install equity-research@claude-for-financial-services
```

安装后,Agent 会出现在 Cowork 的调度(dispatch)中,技能会在相关时自动触发,斜杠命令在你的会话中可用(`/comps`、`/dcf`、`/earnings`、`/ic-memo`……)。

### Claude Managed Agents

```bash
export ANTHROPIC_API_KEY=sk-ant-...
scripts/deploy-managed-agent.sh gl-reconciler
```

[`managed-agent-cookbooks/`](./managed-agent-cookbooks) 下的每个模板,都引用与其插件对应版本相同的 system prompt 和技能。部署脚本会解析文件引用、上传技能、创建叶子工作者子 Agent,并将编排者(orchestrator)POST 到 `/v1/agents`。参见 [`scripts/orchestrate.py`](./scripts/orchestrate.py),那是一个参考用的事件循环,通过你自己的编排层在各 Agent 之间路由 `handoff_request` 事件。

> **研究预览(Research Preview):** 子 Agent 委派(`callable_agents`)是一项预览能力。安全与交接(handoff)指引见各 Agent 的 README。

## 各部分如何组合

| | 是什么 | 位于何处 |
|---|---|---|
| **Agents** | 端到端拥有一个工作流的自包含插件——system prompt 加上它所用的技能。Cowork 和 Managed Agent 封装层引用的是同一个目录。 | `plugins/agent-plugins/<slug>/` |
| **Skills(技能)** | 领域专长、惯例和分步方法,Claude 在相关时自动取用。在各垂直领域中编写一次;每个 Agent 打包它所需技能的同步副本。 | `plugins/vertical-plugins/<vertical>/skills/`(源) · `plugins/agent-plugins/<slug>/skills/`(打包副本) |
| **Commands(命令)** | 你显式触发的斜杠动作(`/comps`、`/earnings`、`/ic-memo`)。 | `plugins/vertical-plugins/<vertical>/commands/` |
| **Connectors(连接器)** | 把 Claude 接入你数据的 [MCP server](https://modelcontextprotocol.io/)——终端、研究平台、文档库。 | `plugins/vertical-plugins/financial-analysis/.mcp.json` |
| **Managed-agent 封装** | 用于无界面(headless)部署的 `agent.yaml` + 深度为 1 的子 Agent + steering 示例。 | `managed-agent-cookbooks/<slug>/` |

一切都是基于文件的——markdown 和 JSON,无需构建步骤。

## 垂直插件

从 **financial-analysis** 开始——它承载共享的建模技能和全部数据连接器。再根据你需要的工作流添加其他垂直领域。

| 插件 | 新增了什么 |
|---|---|
| **[financial-analysis](./plugins/vertical-plugins/financial-analysis)** *(核心)* | 可比、DCF、LBO、三表、deck 质检(QC)、Excel 审计。全部 11 个数据连接器。 |
| **[investment-banking](./plugins/vertical-plugins/investment-banking)** | CIM、teaser、流程函、买方名单、并购模型、交易跟踪。 |
| **[equity-research](./plugins/vertical-plugins/equity-research)** | 财报笔记、首次覆盖、模型更新、投资逻辑与催化剂跟踪。 |
| **[private-equity](./plugins/vertical-plugins/private-equity)** | 寻源、筛选、尽调清单、IC 备忘录、组合监控。 |
| **[wealth-management](./plugins/vertical-plugins/wealth-management)** | 客户回顾、理财规划、再平衡、报告、税损收割(TLH)。 |
| **[fund-admin](./plugins/vertical-plugins/fund-admin)** | 总账对账、差异追溯、计提、滚动结转、差异说明、NAV 勾稽。 |
| **[operations](./plugins/vertical-plugins/operations)** | KYC 文档解析与规则网格(rules-grid)评估。 |
| **[lseg](./plugins/partner-built/lseg)** *(合作伙伴)* | 基于 LSEG 数据的债券相对价值、掉期曲线、外汇套利、期权波动率、宏观利率监控。 |
| **[sp-global](./plugins/partner-built/spglobal)** *(合作伙伴)* | 基于 S&P Capital IQ 的公司速览(tear sheet)、财报前瞻、融资摘要。 |

## MCP 集成

所有连接器都集中在 **financial-analysis** 核心插件中,供其余插件共享。

| 提供方 | URL |
|---|---|
| [Daloopa](https://www.daloopa.com/) | `https://mcp.daloopa.com/server/mcp` |
| [Morningstar](https://www.morningstar.com/) | `https://mcp.morningstar.com/mcp` |
| [S&P Global](https://www.spglobal.com/) | `https://kfinance.kensho.com/integrations/mcp` |
| [FactSet](https://www.factset.com/) | `https://mcp.factset.com/mcp` |
| [Moody's](https://www.moodys.com/) | `https://api.moodys.com/genai-ready-data/m1/mcp` |
| [MT Newswires](https://www.mtnewswires.com/) | `https://vast-mcp.blueskyapi.com/mtnewswires` |
| [Aiera](https://www.aiera.com/) | `https://mcp-pub.aiera.com` |
| [LSEG](https://www.lseg.com/) | `https://api.analytics.lseg.com/lfa/mcp` |
| [PitchBook](https://pitchbook.com/) | `https://premium.mcp.pitchbook.com/mcp` |
| [Chronograph](https://www.chronograph.pe/) | `https://ai.chronograph.pe/mcp` |
| [Egnyte](https://www.egnyte.com/) | `https://mcp-server.egnyte.com/mcp` |
| [Box](https://www.box.com/home) | `https://mcp.box.com` |

> MCP 访问可能需要提供方的订阅或 API key。

## Claude for Microsoft 365 —— 安装工具

如果你所在机构通过 Microsoft 365 加载项在 Excel、PowerPoint、Word 和 Outlook 中运行 Claude,那么 [`claude-for-msft-365-install/`](./claude-for-msft-365-install) 就是用于针对**你自己的云**——Vertex AI、Bedrock 或内部 LLM 网关——而非 Anthropic API 来部署它的管理工具。

它是一个 Claude Code 插件(不是 Cowork 插件),引导 IT 管理员生成定制化的加载项清单(manifest)、授予 Azure 管理员同意(admin consent),并通过 Microsoft Graph 写入按用户的路由配置。安装方式:

```bash
claude plugin install claude-for-msft-365-install@claude-for-financial-services
/claude-for-msft-365-install:setup
```

这与上面的 Agent 和垂直插件是分开的——它是让加载项在租户(tenant)中部署起来的入口,部署完成后,这里的 Agent 和技能才是在其中运行的内容。

## 让它成为你自己的

这些是参考模板——当你把它们调整成你所在机构的工作方式时,效果会更好。

- **替换连接器** —— 把 `.mcp.json` 指向你的数据提供方和内部系统。
- **加入机构上下文** —— 把你的术语、流程和格式规范写进技能文件。
- **带上你的模板** —— `/ppt-template` 会教 Claude 你的品牌化 PowerPoint 版式。
- **调整 Agent 范围** —— 编辑 `agents/<slug>.md`,使其匹配你团队实际运行该工作流的方式。
- **添加你自己的** —— 对于我们未覆盖的工作流,复制这套结构即可。

## 技能与命令参考

<details>
<summary><b>financial-analysis</b> —— 核心建模、Excel、deck 质检</summary>

| 技能 | 命令 | 说明 |
|---|---|---|
| comps-analysis | `/comps` | 带交易倍数的可比公司分析 |
| dcf-model | `/dcf` | 含 WACC 与敏感性分析的 DCF 估值 |
| lbo-model | `/lbo` | 杠杆收购模型 |
| 3-statement-model | `/3-statement-model` | 填充三表财务模型模板 |
| audit-xls | `/debug-model` | Excel 模型审计——公式追溯、硬编码检测、平衡校验 |
| clean-data-xls | — | 规整与清洗 Excel 中的表格数据 |
| deck-refresh | — | 重新链接并刷新整个 deck 中嵌入的图表/表格 |
| competitive-analysis | `/competitive-analysis` | 竞争格局与市场定位 |
| ib-check-deck | — | 对演示文稿做错误与一致性质检 |
| pptx-author | — | 无界面(Managed Agent 模式)生成 `.pptx` 文件 |
| xlsx-author | — | 无界面(Managed Agent 模式)生成 `.xlsx` 文件 |
| ppt-template-creator | `/ppt-template` | 创建可复用的 PPT 模板技能 |
| skill-creator | — | 创建新技能的指南 |

</details>

<details>
<summary><b>investment-banking</b> —— 交易材料与执行</summary>

| 技能 | 命令 | 说明 |
|---|---|---|
| strip-profile | `/one-pager` | 用于路演册的一页公司概况 |
| pitch-deck | — | 用数据填充路演 deck 模板 |
| datapack-builder | — | 从 CIM 和文件构建数据包 |
| cim-builder | `/cim` | 起草保密信息备忘录(CIM) |
| teaser | `/teaser` | 匿名的一页公司 teaser |
| buyer-list | `/buyer-list` | 战略与财务买方全集 |
| merger-model | `/merger-model` | 增厚/摊薄的并购分析 |
| process-letter | `/process-letter` | 竞买说明与流程函 |
| deal-tracker | `/deal-tracker` | 跟踪在途交易、里程碑与待办事项 |

</details>

<details>
<summary><b>equity-research</b> —— 覆盖与发布</summary>

| 技能 | 命令 | 说明 |
|---|---|---|
| earnings-analysis | `/earnings` | 财报后季度更新报告 |
| earnings-preview | `/earnings-preview` | 财报前情景分析与关键指标 |
| initiating-coverage | `/initiate` | 机构级首次覆盖报告 |
| model-update | `/model-update` | 用新数据更新财务模型 |
| morning-note | `/morning-note` | 晨会笔记与交易想法 |
| sector-overview | `/sector` | 行业格局与主题报告 |
| thesis-tracker | `/thesis` | 维护与更新投资逻辑 |
| catalyst-calendar | `/catalysts` | 跟踪覆盖范围内即将到来的催化剂 |
| idea-generation | `/screen` | 选股与想法寻源 |

</details>

<details>
<summary><b>private-equity</b> —— 从寻源到组合运营</summary>

| 技能 | 命令 | 说明 |
|---|---|---|
| deal-sourcing | `/source` | 发现公司、核对 CRM、起草对创始人的触达 |
| deal-screening | `/screen-deal` | 对进来的 CIM 和 teaser 做快速通过/否决 |
| dd-checklist | `/dd-checklist` | 按工作流(workstream)分类的尽调清单 |
| dd-meeting-prep | `/dd-prep` | 为管理层演示与专家访谈做准备 |
| unit-economics | `/unit-economics` | ARR 队列、LTV/CAC、净留存、收入质量 |
| returns-analysis | `/returns` | IRR/MOIC 敏感性表 |
| ic-memo | `/ic-memo` | 投资委员会备忘录起草 |
| portfolio-monitoring | `/portfolio` | 跟踪组合公司的 KPI 与差异 |
| value-creation-plan | `/value-creation` | 投后 100 天计划与 EBITDA 桥 |
| ai-readiness | `/ai-readiness` | 评估组合公司的 AI 就绪度 |

</details>

<details>
<summary><b>wealth-management</b> —— 顾问工作流</summary>

| 技能 | 命令 | 说明 |
|---|---|---|
| client-review | `/client-review` | 用业绩与话术为客户会议做准备 |
| financial-plan | `/financial-plan` | 退休、教育、遗产与现金流预测 |
| portfolio-rebalance | `/rebalance` | 配置漂移分析与税务感知的再平衡 |
| client-report | `/client-report` | 面向客户的业绩报告 |
| investment-proposal | `/proposal` | 面向潜在客户的方案 |
| tax-loss-harvesting | `/tlh` | 识别 TLH 机会并管理洗售(wash sale) |

</details>

## 贡献

这里的一切都是 markdown 和 YAML。Fork、编辑、提 PR。对于新内容:

- 新技能 → 在 `plugins/vertical-plugins/<vertical>/skills/` 下添加,然后运行 `python3 scripts/sync-agent-skills.py` 传播到所有打包它的 Agent。
- 新 Agent → `plugins/agent-plugins/<slug>/`(含 `agents/<slug>.md` + `skills/`)以及一个对应的 `managed-agent-cookbooks/<slug>/`。
- 推送前运行 `python3 scripts/check.py`——它会 lint 每个 manifest、核验所有跨文件引用能解析,并在任何打包技能与其垂直领域源发生漂移时报错。

## 许可

[Apache License 2.0](./LICENSE)
