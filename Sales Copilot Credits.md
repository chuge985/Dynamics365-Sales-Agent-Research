Ran terminal command: $q = [Math]::Pow(1.20, 1.0/12); $w = 0.0; foreach ($k in 0..22) { $w += [Math]::Pow($q, -$k) }; 'q={0:F10}; W={1:F8}; Lead={2:F8}; OpportunityBase={3:F8}; OpportunityStress={4:F8}' -f $q,$w,(1379/$w),(1724/23),(1724/$w)

# 生产环境 Lead 与 Opportunity 月度新增量估算

**建议按当前每个完整月新增约 71 条 Lead、75 条 Opportunity 做预算。** Lead 采用 **20% 年化增长率（约 1.53% 月增长率）**，Opportunity 采用 **0% 年化增长率（0% 月增长率）**。如果用于预留 Credits 容量，可另测算两类记录均按 **20% 年化增长**的情景，对应每月约 **71 条 Lead、88 条 Opportunity**。

## 1. 增长率设定依据

沿用前次报告的 **23 个月**口径，近期统计覆盖 **2025 年 1 月至 2026 年 12 月 2 日**。假设五年统计与近期统计的截止日期及筛选条件一致，则更早约 37 个月的记录数可用五年总量减去近期总量得到。

| 记录类型 | 五年总量 | 更早约 37 个月月均 | 近期 23 个月总量 | 近期 23 个月月均 | 规划年化增长率 | 对应月增长率 |
|---|---:|---:|---:|---:|---:|---:|
| Lead | 1,713 | (1,713 − 1,379) ÷ 37 = 9.03 | 1,379 | 59.96 | **20%** | **约 1.53%** |
| Opportunity | 4,551 | (4,551 − 1,724) ÷ 37 = 76.41 | 1,724 | 74.96 | **0%** | **0%** |

- **Lead：**近期月均明显高于更早期间，但两段汇总数据不能证明最近 23 个月的实际增长率。[Gartner](https://www.gartner.com/en/documents/7281230) 预计 2026 年全球公有云服务市场增长 **20.7%**。本报告以此作为行业参考，采用 **20% 年化增长**进行规划，不将其视为客户的实测增长率。
- **Opportunity：**两段月均分别为 **76.41** 和 **74.96**，总体接近。现有数据不支持将云市场增速直接套用到 Opportunity，因此基准采用 **0%**；**20%** 仅用于容量预留情景。

## 2. 当前月新增量的计算公式

**第一步：将年化增长率换算为月增长率。**

\[
r=(1+g)^{1/12}-1
\]

其中 \(g\) 为年化增长率，\(r\) 为月增长率。**20% 年化增长**对应 \(1.20^{1/12}-1\approx1.530947\%\)；**0% 年化增长**对应 **0% 月增长**。

**第二步：用 23 个月累计量反推第 23 个月的新增量。**

设第 23 个月的新增量为 \(M\)。如果每月按 \(r\) 增长，则上一个月为 \(M/(1+r)\)，再上一个月为 \(M/(1+r)^2\)。将 23 个月相加并令其等于实际累计记录数，可得：

\[
\boxed{M=\frac{\text{23 个月累计记录数}}
{1+(1+r)^{-1}+(1+r)^{-2}+\cdots+(1+r)^{-22}}}
\]

| 计算情景 | 年化增长率 | 月增长率 | 代入计算 | 当前完整月估算 |
|---|---:|---:|---|---:|
| **Lead：规划基准** | 20% | 约 1.53% | 1,379 ÷ 19.55908 = 70.50 | **约 71 条** |
| **Opportunity：规划基准** | 0% | 0% | 1,724 ÷ 23 = 74.96 | **约 75 条** |
| Opportunity：容量预留 | 20% | 约 1.53% | 1,724 ÷ 19.55908 = 88.14 | **约 88 条** |

当增长率为 **0%** 时，分母中的 23 项均为 1，公式自然简化为「累计记录数 ÷ 23」。因此，Opportunity 的基准结果与历史月均相同，是因为**没有足够证据对其上调**，而不是没有考虑增长率。

**使用说明：**这里的「当前月」指模型估算的**近期完整月新增水平**，不是截至 12 月 2 日的实际新增量。取得月度明细后，建议用最近 3 个完整月的新增量校准当前水平，再用过去 12 个月与前 12 个月的同比更新增长假设。

---

## English Executive Summary

**Use 71 new leads and 75 new opportunities per full month as the planning baseline.** The model applies **20% annual growth (1.53% monthly)** to leads and **0% annual and monthly growth** to opportunities. For credit capacity planning, applying 20% annual growth to both record types gives **71 leads and 88 opportunities per month**.

The model converts annual growth \(g\) to monthly growth using \(r=(1+g)^{1/12}-1\). It then divides the 23-month record count by the sum of the monthly weights, \(\sum_{k=0}^{22}(1+r)^{-k}\), to estimate the final month’s volume.

| Scenario | Annual growth | Monthly growth | Calculation | Estimated records per month |
|---|---:|---:|---|---:|
| Lead baseline | 20% | 1.53% | 1,379 ÷ 19.55908 = 70.50 | **71** |
| Opportunity baseline | 0% | 0% | 1,724 ÷ 23 = 74.96 | **75** |
| Opportunity capacity scenario | 20% | 1.53% | 1,724 ÷ 19.55908 = 88.14 | **88** |

These are full-month planning estimates, not actual December counts. The growth rates are assumptions, not measured CRM growth rates.