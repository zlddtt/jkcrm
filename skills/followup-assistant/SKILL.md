---
name: followup-assistant
version: 1.0.0
description: Manage customer follow-up records in 简客 CRM — list today's and overdue follow-ups, view history, and log new follow-ups with next-action dates.
description_en: List and log customer follow-ups in Jianke CRM.
description_zh: 简客 CRM 跟进管理——今日/逾期跟进提醒、查历史跟进、记录新跟进并设定下次跟进日。
user-invocable: true
argument-hint: 例：今天有哪些跟进要做 / 给XX客户加一条电话跟进，下次月底 / 看XX的跟进记录
argument-hint-en: e.g. what follow-ups are due today, log a follow-up
argument-hint-zh: 例：今日待跟进 / 记录一次跟进 / 查某客户跟进历史
---

# 跟进助手

前置：读 [CRM 知识库](../crm-toolkit/SKILL.md)。

## 三大场景

### 1. 今日/逾期待办（最高频）
「今天有哪些跟进要做」「有哪些逾期了」→
`crm_list_follows(dueOnly=true, pageSize=50)`，返回下次跟进日 ≤ 今天的记录。
- 空列表时说明「今日无待跟进」，并可选调 `crm_search_customers(pageSize=1)` 判断是否因工作区无数据。
- 有记录时按客户分组，突出逾期项，提示可「记录跟进」闭环。

### 2. 记录一次跟进
「给 X 客户记一条 拜访 跟进」→
1. 需要 customerId：先 `crm_search_customers(keyword=X)` 拿 ID（找不到就问客户全名）。
2. 解析 type（电话/拜访/微信/邮件）、date（默认今天 YYYY-MM-DD）、content、可选 nextDate/nextNote。
3. 确认「将记录：客户X · 电话 · 2026-12-23 · 内容… · 下次 12-30」→ `crm_create_follow`。

### 3. 查历史
「看 X 客户跟进记录」→ search 拿 ID → `crm_list_follows(customerId=ID)`，按时间倒序呈现。

## 规则

- 日期一律 YYYY-MM-DD；「月底」「下周三」等相对表达先换算成具体日期并与用户确认。
- type 必须在四个枚举内，非标准说法（如「打个电话」）归一为「电话」。
- 记录跟进是写操作，执行前确认内容。

## If Connectors Available

If **沟通工具** connected: 可将今日待跟进清单推送给对应客户经理。
If **日历** connected: 可为 nextDate 自动创建跟进提醒日程。
If no connector: 直接在对话列出清单。
