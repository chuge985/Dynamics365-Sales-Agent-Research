# Dynamics 365 Sales Agents 与 Copilot Cowork 月度 Credits 评估报告

## 1. 报告总览

**四项功能每月预计消耗 1,904,054.75–3,447,574.75 Credits，占月度采购量的 88.56%–160.35%。** 三项 Sales Agent 合计仅占 **7.03%**。是否超出配额，主要取决于 160 名用户实际使用 Cowork 的强度。低用量情景下，月度配额剩余 **245,945.25 Credits**；高用量情景下，缺口为 **1,297,574.75 Credits**。

下表为**按当前业务量估算的一个完整月**，不是最近一个月的实际账单。所有占比均以每月采购的 **2,150,000 Credits** 为分母。

| 功能 | 当前一个完整月预计消耗（Credits） | 占月度采购量 |
|---|---:|---:|
| Sales Qualification Agent | 17,199.75 | 0.80% |
| Sales Opportunity Agent：常规商机研究与刷新 | 57,095 | 2.66% |
| ↳ Sales Opportunity Agent：首次授权后分析历史邮件（一次性，另列） | 6,000，仅在发生时计入 | 0.28%，不计入常态月度合计 |
| Sales Research Agent | 76,800 | 3.57% |
| Copilot Cowork | 1,752,960–3,296,480 | 81.53%–153.32% |
| **常态月度合计** | **1,904,054.75–3,447,574.75** | **88.56%–160.35%** |

## 2. 当前已有的数据条件

| 项目 | 客户数据 |
|---|---:|
| 已采购的 Dynamics 365 Sales Premium 许可 | 160 个 |
| 每月采购的 Microsoft Copilot Studio Credit Capacity Pack | 86 个 |
| 每个容量包的月度 Credits | 25,000 |
| **月度采购总量** | **86 × 25,000 = 2,150,000 Credits** |

本报告仅使用**单独采购的容量包**计算占比，不把 Sales Premium 许可附带的容量加入分母。160 是许可数量；Cowork 和 Sales Research Agent 的估算另行假设这 160 人都会使用相应功能。

**生产环境历史记录：**

| 对象 | 2025 年 1 月至 2026 年 12 月 2 日 | 近 5 年总量 |
|---|---:|---:|
| Lead（潜在客户） | 1,379 条 | 1,713 条 |
| Opportunity（商机） | 1,724 条 | 4,551 条 |

## 3. 生产环境 Lead 与 Opportunity 月度新增量估算

**建议按当前每个完整月新增约 71 条 Lead、75 条 Opportunity 做预算。**

| 对象 | 近期历史月均 | 规划年增长率 | 对应月增长率 | 当前完整月新增量估算 |
|---|---:|---:|---:|---:|
| Lead | 59.96 条 | 20% | 约 1.53% | **71 条** |
| Opportunity | 74.96 条 | 0% | 0% | **75 条** |

Lead 估算考虑了近期新增规模上升的趋势。Opportunity 的历史月均相对稳定，因此不额外上调。**75 条指月度新增商机，不是全部在跟进的商机。** 如果 Agent 还会定期刷新往月创建、至今仍开放的商机，应按实际处理范围更新预算。

## 4. Dynamics 365 Sales Agents 与 Copilot Cowork 月度 Credits 用量评估

### 4.1 月度用量与配额占比

| 功能 | 估算器使用的业务配置 | 月度估算结果 |
|---|---|---:|
| Sales Qualification Agent | 每月研究 71 条 Lead，仅启用研究模式。低、中、高研究复杂度分别占 25%、45%、30%。 | **17,199.75 Credits（0.80%）** |
| Sales Opportunity Agent | 每月处理 75 条商机，每 14 天自动刷新一次，另有 15 次手动刷新。20 名销售授权使用 Microsoft 365 邮件。配置 8 个自定义研究提示词，每条商机平均研究 2 个竞争对手。 | **57,095 Credits（2.66%）** |
| Sales Research Agent | 160 名销售每人每月生成 10 个研究蓝图，合计 1,600 个。按报告结果折算，平均每个蓝图 48 Credits。 | **76,800 Credits（3.57%）** |
| **三项 Sales Agent 小计** | **仅含常态月度用量** | **151,094.75 Credits（7.03%）** |

**Opportunity Agent 的一次性费用：首次授权后的历史邮件分析。** 销售人员首次授权后，Agent 可分析其过去 30 天收到的相关邮件，为其负责的商机生成洞察。这不是将邮件复制进 CRM。估算器对 20 名首次授权人员另计 **20 × 300 = 6,000 Credits**。该项属于 Opportunity Agent，但**不并入 57,095 Credits 的常态月度用量，也不应逐月重复计提**。[微软功能说明](https://learn.microsoft.com/en-us/dynamics365/sales/use-sales-opportunity-agent)

### 4.2 Cowork 用量明细

采用估算器的**面向客户的知识工作者**用户类型。按 **160 名用户、每月 22 个工作日**计算。每组月用量＝人数 × 每人每日 Credits × 22。

| 使用强度 | 用户占比 | 人数 | 每人每工作日 Credits | 整组每月 Credits |
|---|---:|---:|---:|---:|
| 轻度 | 55% | 88 | 260–720 | 503,360–1,393,920 |
| 中度 | 35% | 56 | 720–1,030 | 887,040–1,268,960 |
| 重度 | 10% | 16 | 1,030–1,800 | 362,560–633,600 |
| **合计** | **100%** | **160** | — | **1,752,960–3,296,480** |

即使按低用量估算，Cowork 单项也会占用月度采购量的 **81.53%**；按高用量估算，仅 Cowork 就会超过全部月度采购量。

### 4.3 容量规划建议

1. **先给 Cowork 设预算。** 扣除三项 Sales Agent 的常态用量后，月度采购量还剩 **1,998,905.25 Credits**。这是未计其他功能和一次性费用前，理论上可供 Cowork 使用的金额度。
2. **按团队分批启用。** 首个完整账期重点跟踪 Cowork 的实际活跃人数、每人每日消耗，以及 Opportunity Agent 实际刷新的开放商机数。用实测值替换以上假设，再决定是否扩大范围。
3. **分别核对两个管理中心。** 在 Power Platform 管理中心检查销售环境的容量分配；在 Microsoft 365 管理中心检查 Cowork 支出策略和可用余额。租户采购总量不等于 Cowork 可直接使用的余额。

## 5. 生产环境 Lead 与 Opportunity 增长率设定

### 5.1 设定依据

按此前约定，将 2025 年 1 月至 2026 年 12 月 2 日近似按 **23 个月**计算。假设两组历史记录的截止日期及筛选条件一致，则近 5 年可拆为近期约 23 个月和更早约 37 个月。

| 对象 | 更早约 37 个月月均 | 近期 23 个月月均 | 规划判断 |
|---|---:|---:|---|
| Lead | (1,713 − 1,379) ÷ 37 = **9.03** | 1,379 ÷ 23 = **59.96** | 近期规模明显更高，但两个汇总值不足以得出实际年增长率。采用 **20%** 作为规划假设。 |
| Opportunity | (4,551 − 1,724) ÷ 37 = **76.41** | 1,724 ÷ 23 = **74.96** | 两段月均接近，没有足够依据上调。采用 **0%** 作为基准。 |

Lead 的 20% 参考了 [Gartner 对 2026 年全球公有云服务市场增长 20.7% 的预测](https://www.gartner.com/en/documents/7281230)。该预测衡量的是**市场支出**，不是客户 CRM 记录数。20% 是用于预算的情景参数，不是客户已实现的增长率。

### 5.2 计算公式

先把年增长率 \(g\) 换成月增长率 \(r\)，再用 23 个月的累计记录数 \(N\) 反推最近一个完整月的新增量 \(M\)：

\[
r=(1+g)^{1/12}-1,\qquad
M=\frac{N}{1+(1+r)^{-1}+(1+r)^{-2}+\cdots+(1+r)^{-22}}
\]

这个公式让近月的记录数随增长率逐月增加，同时保证 23 个月相加仍等于生产数据总量。

| 对象 | 代入计算 | 结果 |
|---|---|---:|
| Lead | 年增长率 20%，月增长率约 1.53%；1,379 ÷ 19.55908 = 70.50 | **约 71 条/月** |
| Opportunity | 年增长率 0%，月增长率 0%；1,724 ÷ 23 = 74.96 | **约 75 条/月** |

---

# Dynamics 365 Sales Agents and Copilot Cowork: Monthly Credit Assessment

## 1. Executive summary

**The four workloads are expected to use 1,904,054.75–3,447,574.75 credits per month. This equals 88.56%–160.35% of the 2,150,000 credits purchased each month.** The three Sales agents account for only **7.03%**. Cowork usage is the main factor that determines whether demand exceeds capacity. The low estimate leaves **245,945.25 credits** available. The high estimate exceeds capacity by **1,297,574.75 credits**.

The table shows an estimate for **one full month at current business volumes**. It does not show actual usage from the last billing period.

| Workload | Estimated credits for one full month | Share of monthly purchased capacity |
|---|---:|---:|
| Sales Qualification Agent | 17,199.75 | 0.80% |
| Sales Opportunity Agent: recurring research and refreshes | 57,095 | 2.66% |
| ↳ Sales Opportunity Agent: initial analysis of email history after consent | 6,000 once, when incurred | 0.28%; excluded from the recurring total |
| Sales Research Agent | 76,800 | 3.57% |
| Copilot Cowork | 1,752,960–3,296,480 | 81.53%–153.32% |
| **Recurring monthly total** | **1,904,054.75–3,447,574.75** | **88.56%–160.35%** |

## 2. Available data

| Item | Customer data |
|---|---:|
| Dynamics 365 Sales Premium licenses purchased | 160 |
| Microsoft Copilot Studio Credit Capacity Packs purchased per month | 86 |
| Monthly credits per pack | 25,000 |
| **Total monthly purchased capacity** | **86 × 25,000 = 2,150,000 credits** |

All percentages use the purchased capacity packs as the denominator. They exclude credits bundled with Sales Premium. The customer owns 160 licenses. The Cowork and Sales Research Agent estimates assume that all 160 people use the respective feature.

**Historical production records:**

| Record type | January 2025 through December 2, 2026 | Five-year total |
|---|---:|---:|
| Lead | 1,379 | 1,713 |
| Opportunity | 1,724 | 4,551 |

## 3. Estimated monthly lead and opportunity volumes

**Use 71 new leads and 75 new opportunities per full month for planning.**

| Record type | Recent monthly average | Assumed annual growth | Monthly growth | Estimated new records per month |
|---|---:|---:|---:|---:|
| Lead | 59.96 | 20% | 1.53% | **71** |
| Opportunity | 74.96 | 0% | 0% | **75** |

The lead estimate reflects the higher volume in the recent period. Opportunity volume was broadly stable. **The 75 opportunities are new records, not the entire open pipeline.** If the agent also refreshes deals created in earlier months, use the number of eligible open opportunities to update the budget.

## 4. Monthly credit usage by workload

### 4.1 Monthly usage and share of capacity

| Workload | Estimator inputs | Estimated monthly usage |
|---|---|---:|
| Sales Qualification Agent | 71 leads in research-only mode. Research complexity: 25% low, 45% medium, and 30% high. | **17,199.75 credits (0.80%)** |
| Sales Opportunity Agent | 75 opportunities. Automatic refresh every 14 days, plus 15 manual refreshes per month. Email access for 20 consenting sellers. Eight custom prompts and two competitors per opportunity. | **57,095 credits (2.66%)** |
| Sales Research Agent | 160 sellers generate 10 research blueprints each per month. This gives 1,600 blueprints at an estimated average of 48 credits each. | **76,800 credits (3.57%)** |
| **Three Sales agents combined** | **Recurring usage only** | **151,094.75 credits (7.03%)** |

**Sales Opportunity Agent: initial analysis of email history after consent.** When a seller first grants access, the agent can analyze relevant emails received in the previous 30 days. It uses them to generate insights for opportunities that the seller owns. It does not copy the emails into CRM. The estimator lists **20 sellers × 300 = 6,000 credits** separately. This is a one-time item. It is **not part of the 57,095 recurring monthly credits**. [Microsoft product documentation](https://learn.microsoft.com/en-us/dynamics365/sales/use-sales-opportunity-agent)

### 4.2 Cowork usage breakdown

The estimate uses the **Customer Facing Knowledge Workers** profile. It assumes **160 users and 22 working days per month**. Monthly credits for each group equal the number of users multiplied by daily credits per user and 22 working days.

| Usage level | User share | Users | Credits per user per working day | Monthly credits for the group |
|---|---:|---:|---:|---:|
| Light | 55% | 88 | 260–720 | 503,360–1,393,920 |
| Medium | 35% | 56 | 720–1,030 | 887,040–1,268,960 |
| Heavy | 10% | 16 | 1,030–1,800 | 362,560–633,600 |
| **Total** | **100%** | **160** | — | **1,752,960–3,296,480** |

At the low end, Cowork alone uses **81.53%** of purchased capacity. At the high end, Cowork alone exceeds the full monthly purchase.

### 4.3 Capacity planning recommendations

1. **Set a Cowork budget first.** After recurring Sales agent usage, **1,998,905.25 credits** remain from the monthly purchase. This amount excludes any one-time charges and other workloads.
2. **Roll out by team.** During the first full billing period, track active Cowork users, daily credits per user, and the number of open opportunities refreshed. Use these figures before expanding access.
3. **Check both admin centers.** Review the Sales environment allocation in the Power Platform admin center. Review the Cowork spending policy and available balance in the Microsoft 365 admin center. Total purchased capacity is not necessarily the balance available to Cowork.

## 5. Growth assumptions for leads and opportunities

### 5.1 Basis for the assumptions

The model treats January 2025 through December 2, 2026 as approximately **23 months**. It assumes both historical datasets use the same end date and filters. This leaves about **37 months** in the earlier period.

| Record type | Earlier monthly average | Recent monthly average | Planning decision |
|---|---:|---:|---|
| Lead | (1,713 − 1,379) ÷ 37 = **9.03** | 1,379 ÷ 23 = **59.96** | Recent volume is higher. The totals do not establish an actual annual growth rate. Use **20%** as a planning assumption. |
| Opportunity | (4,551 − 1,724) ÷ 37 = **76.41** | 1,724 ÷ 23 = **74.96** | The averages are close. Use **0%** growth as the baseline. |

[Gartner forecast 20.7% growth in the global public cloud services market in 2026](https://www.gartner.com/en/documents/7281230). This is a market spending forecast, not a forecast of the customer’s CRM records. It provides context for the 20% lead growth assumption.

### 5.2 Calculation

Let \(g\) be annual growth, \(r\) monthly growth, and \(N\) the total number of records over 23 months. The model estimates the latest full month’s volume, \(M\), as follows:

\[
r=(1+g)^{1/12}-1,\qquad
M=\frac{N}{1+(1+r)^{-1}+(1+r)^{-2}+\cdots+(1+r)^{-22}}
\]

The model gives more weight to recent months when growth is positive. The 23 monthly estimates still add up to the observed total.

| Record type | Calculation | Result |
|---|---|---:|
| Lead | 20% annual growth gives about 1.53% monthly growth. 1,379 ÷ 19.55908 = 70.50. | **About 71 per month** |
| Opportunity | At 0% growth, all months have equal weight. 1,724 ÷ 23 = 74.96. | **About 75 per month** |# Dynamics 365 Sales Agents 与 Copilot Cowork 月度 Credits 评估报告

## 1. 报告总览

**按当前使用计划，三项 Sales Agent 与 Copilot Cowork 每月预计消耗 1,904,054.75–3,447,574.75 Credits，占月度采购量的 88.56%–160.35%。** 三项 Sales Agent 合计仅占 **7.03%**。是否超出采购容量，主要取决于 160 名用户使用 Cowork 的频率和强度。

下表为**当前一个完整月的预算估算**，不是最近一个月的实际账单。百分比均以每月采购的 **2,150,000 Credits** 为分母。

| Agent / 功能 | 预计消耗（Credits） | 占月度采购量 | 计入方式 |
|---|---:|---:|---|
| Sales Qualification Agent | 17,199.75 | 0.80% | 每月 |
| Sales Opportunity Agent：商机研究与刷新 | 57,095 | 2.66% | 每月 |
| ↳ Sales Opportunity Agent：**销售人员首次授权后的历史邮件分析** | 6,000 | 0.28% | **一次性，单列** |
| Sales Research Agent | 76,800 | 3.57% | 每月 |
| Copilot Cowork | 1,752,960–3,296,480 | 81.53%–153.32% | 每月 |
| **常态月度合计** | **1,904,054.75–3,447,574.75** | **88.56%–160.35%** | **不含一次性项目** |

如果 20 名销售人员在同一月首次授权邮件访问，当月另计 **6,000 Credits**。该月四项功能总用量预计为 **1,910,054.75–3,453,574.75 Credits**，占月度采购量的 **88.84%–160.63%**。

## 2. 当前已有的数据条件

| 项目 | 数值 |
|---|---:|
| 已采购的 Dynamics 365 Sales Premium 许可 | 160 个 |
| 每月采购的 Microsoft Copilot Studio Credit Capacity Pack | 86 个 |
| 每个容量包的月度额度 | 25,000 Credits |
| **每月采购总量** | **86 × 25,000 = 2,150,000 Credits** |

Sales Premium 许可附带的 Credits 未计入上述分母。本报告只衡量用量相对于 **86 个单独采购的容量包**的比例。

**生产环境历史记录：**

| 对象 | 2025 年 1 月至 2026 年 12 月 2 日 | 近 5 年 |
|---|---:|---:|
| Lead（销售线索） | 1,379 条 | 1,713 条 |
| Opportunity（商机） | 1,724 条 | 4,551 条 |

## 3. 生产环境 Lead 与 Opportunity 月度新增量估算

**建议按当前每个完整月新增 71 条 Lead、75 条 Opportunity 做预算。**

| 对象 | 规划年增长率 | 对应月增长率 | 当前完整月预计新增 |
|---|---:|---:|---:|
| Lead | 20% | 约 1.53% | **71 条** |
| Opportunity | 0% | 0% | **75 条** |

这里估算的是**新增记录数**，不是 Agent 执行次数。一个商机可以研究多次。如果生产环境还会定期刷新往月未关闭的商机，实际处理的商机数也可能超过 75 条。增长率依据和计算公式见第 5 节。

## 4. Dynamics 365 Sales Agents 与 Copilot Cowork 月度 Credits 用量评估

### 4.1 月度用量与配额占比

| 功能 | 本次估算采用的配置 | 月度 Credits | 占月度采购量 |
|---|---|---:|---:|
| **Sales Qualification Agent** | 每月研究 71 条 Lead；仅研究模式；低、中、高复杂度占比为 25%、45%、30% | 17,199.75 | 0.80% |
| **Sales Opportunity Agent** | 每月处理 75 条商机；每 14 天自动刷新；全团队每月手动刷新 15 次；20 人授权邮件访问；8 个自定义研究提示词；每条商机平均 2 个竞争对手 | 57,095 | 2.66% |
| **Sales Research Agent** | 160 名销售人员，每人每月生成 10 个研究蓝图，共 1,600 个 | 76,800 | 3.57% |
| **三项 Sales Agent 小计** | 不含下述一次性项目 | **151,094.75** | **7.03%** |
| **Copilot Cowork** | 160 名面向客户的知识工作者；每月 22 个工作日 | **1,752,960–3,296,480** | **81.53%–153.32%** |

**Sales Opportunity Agent 的一次性项目：首次授权后的历史邮件分析。** 销售人员首次授权后，Agent 可分析其过去 30 天收到的相关邮件，为其负责的商机生成洞察。这不是将邮件复制到 CRM。估算器按 **20 人 × 300 = 6,000 Credits** 单列，占月度采购量的 **0.28%**。这笔用量不包含在 **57,095 Credits/月**中，也不应逐月重复计入。[微软功能说明](https://learn.microsoft.com/en-us/dynamics365/sales/use-sales-opportunity-agent)

### 4.2 Cowork 用量明细

采用估算器中的 **Customer Facing Knowledge Workers（面向客户的知识工作者）** 配置。每组月用量＝**人数 × 每人每日 Credits × 22 个工作日**。

| 使用强度 | 用户占比 | 人数 | 每人每工作日 Credits | 全组每月 Credits |
|---|---:|---:|---:|---:|
| 轻度 | 55% | 88 | 260–720 | 503,360–1,393,920 |
| 中度 | 35% | 56 | 720–1,030 | 887,040–1,268,960 |
| 重度 | 10% | 16 | 1,030–1,800 | 362,560–633,600 |
| **合计** | **100%** | **160** | — | **1,752,960–3,296,480** |

### 4.3 容量规划建议

- **以 1,998,905 Credits 作为 Cowork 的月度预算参考线。** 这是从采购量中扣除三项 Sales Agent 常态用量后的余额。它尚未扣除一次性项目和其他服务，也不等同于 Cowork 在管理中心的实际可用余额。
- **重点监控 Cowork。** 在低用量情景下，四项功能合计仍余约 **245,945 Credits/月**；在高用量情景下，预计超出约 **1,297,575 Credits/月**。建议分组启用，用首个完整月的活跃人数和实际用量校准预算。
- **分别核对容量与访问权限。** 在 Power Platform 管理中心核对销售环境的容量分配，在 Microsoft 365 管理中心核对 Cowork 的许可、支出策略和限额。160 个 Sales Premium 席位是估算人数的依据，不代表 160 人都已开通 Cowork。

## 5. 生产环境 Lead 与 Opportunity 增长率设定

### 5.1 设定依据

按本报告口径，近期统计期约为 **23 个月**，五年中更早的期间约为 **37 个月**。假设两组数据的截止日期和筛选条件相同，可得到以下对比：

| 对象 | 更早约 37 个月的月均新增量 | 近期约 23 个月的月均新增量 | 规划判断 |
|---|---:|---:|---|
| Lead | (1,713 − 1,379) ÷ 37 = **9.03** | 1,379 ÷ 23 = **59.96** | 近期明显高于早期。采用 20% 年增长作为规划假设，不直接外推两段均值的差异。 |
| Opportunity | (4,551 − 1,724) ÷ 37 = **76.41** | 1,724 ÷ 23 = **74.96** | 两段均值接近。采用 0% 年增长作为基准。 |

[Gartner 对 2026 年全球公有云服务市场的增长预测为 20.7%](https://www.gartner.com/en/documents/7281230)。这为 Lead 的 20% 规划假设提供了行业参考，但**云市场支出增长率不等于客户 CRM 记录增长率**。取得逐月新增记录后，应以客户实际同比数据更新假设。

### 5.2 计算公式

**第一步：将年增长率换算为月增长率。** 设年增长率为 \(g\)，月增长率为 \(r\)：

\[
r=(1+g)^{1/12}-1
\]

**第二步：从 23 个月的累计量反推当前月。** 设累计量为 \(T\)，第 23 个月的新增量为 \(M\)。上一个月为 \(M/(1+r)\)，再上一个月为 \(M/(1+r)^2\)。将 23 个月相加后，可得：

\[
M=\frac{T}{\displaystyle\sum_{k=0}^{22}(1+r)^{-k}}
\]

| 对象 | 代入计算 | 预算取值 |
|---|---|---:|
| Lead | 年增长率 20%，月增长率约 1.53%；1,379 ÷ 19.55908 = 70.50 | **71 条/月** |
| Opportunity | 年增长率 0%，月增长率 0%；1,724 ÷ 23 = 74.96 | **75 条/月** |

---

# Dynamics 365 Sales Agents and Copilot Cowork: Monthly Credit Assessment

## 1. Executive summary

**The three Sales agents and Copilot Cowork are estimated to use 1,904,054.75–3,447,574.75 credits per month. This equals 88.56%–160.35% of the 2,150,000 credits purchased each month.** The three Sales agents account for only **7.03%**. Cowork usage is the main factor that determines whether demand exceeds capacity.

The figures below are **estimates for a full month**, not actual charges for the last billing period.

| Agent or feature | Estimated credits | Share of monthly purchased capacity | Frequency |
|---|---:|---:|---|
| Sales Qualification Agent | 17,199.75 | 0.80% | Monthly |
| Sales Opportunity Agent: research and refreshes | 57,095 | 2.66% | Monthly |
| ↳ Sales Opportunity Agent: **initial analysis of past emails after seller consent** | 6,000 | 0.28% | **One-time; shown separately** |
| Sales Research Agent | 76,800 | 3.57% | Monthly |
| Copilot Cowork | 1,752,960–3,296,480 | 81.53%–153.32% | Monthly |
| **Recurring monthly total** | **1,904,054.75–3,447,574.75** | **88.56%–160.35%** | **Excludes the one-time item** |

If all 20 sellers first grant email access in the same month, add **6,000 credits** for that month only. Total usage for that month would be **1,910,054.75–3,453,574.75 credits**, or **88.84%–160.63%** of purchased capacity.

## 2. Licenses, capacity, and historical data

| Item | Amount |
|---|---:|
| Dynamics 365 Sales Premium licenses purchased | 160 |
| Microsoft Copilot Studio Credit Capacity Packs purchased per month | 86 |
| Monthly credits per pack | 25,000 |
| **Total monthly purchased capacity** | **86 × 25,000 = 2,150,000 credits** |

All percentages use the 86 purchased packs as the denominator. Credits included with Sales Premium licenses are not part of this denominator.

**Production record counts:**

| Record type | January 2025 to December 2, 2026 | Last five years |
|---|---:|---:|
| Lead | 1,379 | 1,713 |
| Opportunity | 1,724 | 4,551 |

## 3. Estimated monthly lead and opportunity volumes

**Use 71 new leads and 75 new opportunities per full month for budget planning.**

| Record type | Annual growth assumption | Equivalent monthly growth | Estimated new records per month |
|---|---:|---:|---:|
| Lead | 20% | About 1.53% | **71** |
| Opportunity | 0% | 0% | **75** |

These are **new records**, not agent runs. An opportunity can be researched more than once. If the agent also refreshes open opportunities from earlier months, it may process more than 75 opportunities. Section 5 explains the growth assumptions and calculation.

## 4. Monthly credit usage by the Sales agents and Cowork

### 4.1 Monthly usage and share of capacity

| Feature | Estimator inputs | Monthly credits | Share of purchased capacity |
|---|---|---:|---:|
| **Sales Qualification Agent** | 71 leads; research-only mode. Research complexity: 25% low, 45% medium, and 30% high. | 17,199.75 | 0.80% |
| **Sales Opportunity Agent** | 75 opportunities; automatic refresh every 14 days; 15 manual refreshes per month. Email access for 20 sellers; 8 custom prompts; 2 competitors per opportunity. | 57,095 | 2.66% |
| **Sales Research Agent** | 160 sellers generate 10 research blueprints each, or 1,600 blueprints per month. | 76,800 | 3.57% |
| **Three Sales agents combined** | Excludes the one-time item below. | **151,094.75** | **7.03%** |
| **Copilot Cowork** | 160 customer-facing knowledge workers; 22 working days per month. | **1,752,960–3,296,480** | **81.53%–153.32%** |

**Sales Opportunity Agent one-time item: initial analysis of past emails after seller consent.** After a seller grants access, the agent can analyze relevant emails received in the previous 30 days. It uses them to generate insights for opportunities the seller owns. It does not copy the emails into CRM. The estimate is **20 sellers × 300 = 6,000 credits**, or **0.28%** of monthly purchased capacity. It is separate from the **57,095 recurring monthly credits**. [Microsoft feature documentation](https://learn.microsoft.com/en-us/dynamics365/sales/use-sales-opportunity-agent)

### 4.2 Cowork usage breakdown

The estimate uses the **Customer Facing Knowledge Workers** profile. Monthly usage for each group equals **users × daily credits per user × 22 working days**.

| Usage level | Share of users | Users | Credits per user per working day | Monthly credits for the group |
|---|---:|---:|---:|---:|
| Light | 55% | 88 | 260–720 | 503,360–1,393,920 |
| Medium | 35% | 56 | 720–1,030 | 887,040–1,268,960 |
| Heavy | 10% | 16 | 1,030–1,800 | 362,560–633,600 |
| **Total** | **100%** | **160** | — | **1,752,960–3,296,480** |

### 4.3 Capacity planning recommendations

- **Use 1,998,905 credits as the monthly planning threshold for Cowork.** This is the approximate balance after recurring Sales agent usage. It excludes one-time items and other services. It is not the actual balance available to Cowork.
- **Monitor Cowork first.** The low-use scenario leaves about **245,945 credits** per month. The high-use scenario exceeds purchased capacity by about **1,297,575 credits** per month. Roll out Cowork in groups. Update the forecast after the first full month using actual usage and active user counts.
- **Check access and capacity separately.** Verify the Sales environment allocation in the Power Platform admin center. Check Cowork licenses, spending policies, and limits in the Microsoft 365 admin center. The 160 Sales Premium seats are a planning input. They do not establish that all 160 users have Cowork access.

## 5. Growth assumptions for leads and opportunities

### 5.1 Basis for the growth rates

The report treats the recent period as approximately **23 months**. The earlier part of the five-year period covers about **37 months**. The comparison assumes the same end date and record filters.

| Record type | Earlier monthly average | Recent monthly average | Planning decision |
|---|---:|---:|---|
| Lead | (1,713 − 1,379) ÷ 37 = **9.03** | 1,379 ÷ 23 = **59.96** | Recent lead volume is much higher. Use 20% annual growth as a planning assumption. |
| Opportunity | (4,551 − 1,724) ÷ 37 = **76.41** | 1,724 ÷ 23 = **74.96** | The averages are close. Use 0% annual growth as the baseline. |

[Gartner forecast 20.7% growth in the global public cloud services market for 2026](https://www.gartner.com/en/documents/7281230). This is an industry benchmark, **not a measured growth rate for the customer’s CRM records**. Replace the assumptions with actual year-over-year growth when monthly record counts are available.

### 5.2 Calculation

First, convert annual growth \(g\) into monthly growth \(r\). Then use the 23-month record count \(T\) to estimate the final month’s volume \(M\):

\[
r=(1+g)^{1/12}-1
\qquad
M=\frac{T}{\displaystyle\sum_{k=0}^{22}(1+r)^{-k}}
\]

The formula keeps the total equal to the observed 23-month count. When growth is positive, later months have more records. When growth is zero, all months have the same weight.

| Record type | Calculation | Monthly planning volume |
|---|---|---:|
| Lead | 20% annual growth gives about 1.53% monthly growth. 1,379 ÷ 19.55908 = 70.50. | **71** |
| Opportunity | 0% annual growth gives 0% monthly growth. 1,724 ÷ 23 = 74.96. | **75** |