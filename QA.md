qunlification agent 创建出来的数据，research 不见了

数据为什么不见了，什么原因，
有没有方式，查到agent背后的flow，查看log。

部分Leads 未正常生成Summary
![alt text](image-1.png)
![alt text](image-2.png)

可能的原因：
https://learn.microsoft.com/en-us/dynamics365/sales/sales-qualification-agent-faq#why-cant-i-access-the-research-pages-of-leads-that-were-previously-processed-by-the-agent
![alt text](image.png)

https://learn.microsoft.com/en-us/dynamics365/sales/sales-qualification-agent-faq#what-does-error-in-a-supporting-process-mean
![alt text](image-3.png)

**Summary数据来源**
**Lead Agent Result (msdyn_leadagentresult)**
官网说明的存储表
字段：
Lead Id
Qualification Result Details
ICP + BANT Summary
ICP Executive Summary

https://learn.microsoft.com/en-us/dynamics365/sales/sales-qualification-agent-faq#why-cant-i-access-the-research-pages-of-leads-that-were-previously-processed-by-the-agent

> The previous research data is stored in msdyn_leadagentresult (lead agent result) and msdyn_accountresearchresult (account research result).

没有summary 的lead 没有相关的记录

**Summary Synthesizer Output (msdyn_synthesizeroutput)**
summary 内容存储的表，包含detail（猜测，数据高度重合）
字段：
Component Result (msdyn_componentresult)
Reference Object Id (msdyn_referenceobjectid) 筛选需要查询的 lead Name.
https://learn.microsoft.com/en-us/dynamics365/developer/reference/entities/msdyn_synthesizeroutput

其中没有summary 的lead 有一条记录，但没有summary 具体内容，created on 与 modified on 一致。
没有找到创建记录的上游

**Sales agent run (msdyn_salesagentrun)**
所有 Agent 运行记录
字段：Regarding id，
> All agent runs are stored in the Sales Agent Runs table in Dataverse so that the IT department can review the steps the agent took for each lead.

https://learn.microsoft.com/en-us/dynamics365/guidance/reference-architectures/sales-qualification-agent#monitoring

