---
name: customer-manager
version: 1.0.0
description: Create, search, view and update customers in 简客 CRM via natural language. Handles single and bulk operations with confirmation before writes.
description_en: Create, search, view and update customers in Jianke CRM.
description_zh: 用自然语言在简客 CRM 新建、检索、查看、更新客户，支持单条与批量，写入前确认。
user-invocable: true
argument-hint: 例：新建客户 华为 A级 通信行业 已签约 / 查所有A级已签约客户 / 把客户X阶段改为商务谈判
argument-hint-en: e.g. add customer, search customers, update a customer's stage
argument-hint-zh: 例：新建客户 / 查询客户 / 更新客户阶段
---

# 客户管理

前置：先读 [CRM 知识库](../crm-toolkit/SKILL.md) 了解工具、枚举与确认规则。

## 意图识别 → 工具映射

| 用户说 | 动作 | 工具 |
|--------|------|------|
| 查/找/列出 客户 | 检索列表 | `crm_search_customers`（keyword/stage/level） |
| 看某客户详情/联系人 | 详情 | 先 search 拿 ID → `crm_get_customer` |
| 新建/加一个客户 | 单条创建 | `crm_create_customer` |
| 改客户字段（阶段/等级/金额等） | PATCH 更新 | `crm_update_customer`（只传要改的） |
| 批量导入 | 导入 | `crm_import_customers` |

## 流程

1. **解析输入**：从用户话里抽取 name、industry、level(A/B/C)、stage、amount、联系人。缺关键字段（尤其 name）时追问，不要编造。
2. **校验枚举**：level 必须 A/B/C，stage 必须是五个标准值之一。用户说的不规范时，对照 `crm_get_meta` 纠正后再写。
3. **写入前确认**：复述「将新建/修改：客户 X，等级 A，阶段 已签约……」，确认后再调用。
4. **执行并回报**：返回结果含 ID 的关键字段；更新时展示前后 diff（接口已返回）。

## 批量导入细则

- 接受表格/CSV/粘贴文本，解析成 rows[]。
- 单次 ≤50 行；超过则分批，并先告知总批数。
- 先展示「共 N 条，示例前 3 条」，用户确认再 `crm_import_customers`。
- 同名客户接口会自动跳过，导入后说明跳过数量。

## 边界

- 删除客户 MCP 未提供工具 → 告知用户当前接口不支持删除，需在管理后台操作。
- 检索 pageSize 上限 50，结果多时提示翻页或加筛选条件。

## If Connectors Available

If **文档平台** connected: 可将检索/导出的客户清单自动发布为文档。
If no connector: 结果直接在对话中呈现，或写入本地表格文件交付。
