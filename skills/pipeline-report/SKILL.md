---
name: pipeline-report
version: 1.0.0
description: Read-only CRM analytics — pull the 简客 CRM dashboard, break down customers by stage/level/owner, and export filtered customer lists.
description_en: Dashboard, pipeline breakdown and export for Jianke CRM.
description_zh: 简客 CRM 经营分析——看板汇总、按阶段/等级/负责人拆解客户、按条件导出客户清单。
user-invocable: true
argument-hint: 例：看下经营看板 / A级客户分布在哪些阶段 / 导出已签约客户
argument-hint-en: e.g. show dashboard, break down by stage, export customers
argument-hint-zh: 例：经营看板 / 阶段分布 / 导出客户
---

# 经营分析

前置：读 [CRM 知识库](../crm-toolkit/SKILL.md)。本技能只读，不写数据。

## 能力

- **经营看板**：`crm_get_dashboard` → 直接呈现总量、金额、阶段分布等汇总指标。
- **条件统计**：`crm_search_customers` 按 stage/level 组合筛选，本地聚合出分布（如「A级里各阶段各多少」）。注意 pageSize≤50，多页需翻页累计后再统计。
- **负责人维度**：`crm_list_owners` 拿经理列表，配合客户 owner 字段做人均/团队分布。
- **导出**：`crm_export_customers`（≤200，支持 keyword/stage/level/limit）→ 生成 CSV/表格交付。

## 呈现原则

- 数字来自接口实测，不估算、不编造。数据为空时如实说明。
- 分布类结果用简洁表格或列表，突出 Top/风险项（如「商务谈判阶段积压最多，值得优先推进」）。
- 导出时先说明命中条数，超过 200 提示加筛选或分批。

## If Connectors Available

If **数据表格** connected: 导出结果直接写入多维表/电子表格。
If **文档平台** connected: 看板分析生成周报文档。
If no connector: 在对话呈现，或落成本地 CSV/表格文件到输出目录。
