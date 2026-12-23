---
name: crm-toolkit
version: 1.0.0
description: Internal knowledge base for the 简客 CRM (Jianke CRM) MCP service — tool catalog, enums, three tracks, error handling and call patterns. Referenced by other skills; not shown in the user menu.
description_en: Internal knowledge base for the 简客 CRM MCP service.
description_zh: 简客 CRM MCP 服务的内部知识库：工具清单、枚举、三轨、错误处理与调用范式，供其它技能引用，不在用户菜单显示。
user-invocable: false
---

# 简客 CRM MCP 知识库

本插件所有 CRM 操作都通过 **简客 CRM** MCP 服务完成。其它技能在运行前引用本文件，确保用对工具、用对参数、用对枚举。

## 连接与调用方式

- MCP 服务器名：`jianke-crm`（租户端）。若用户尚未配置，引导到「设置 → 连接器 → 自定义 MCP」添加，端点 `https://crm.tokentran.com/mcp`，鉴权 `Authorization: Bearer jk_live_xxx`。
- 平台端 `jianke-crm-platform`：`https://crm.tokentran.com/mcp/platform`，需 `jk_platform_xxx`。
- 引导端 `jianke-crm-onboarding`：`https://crm.tokentran.com/mcp/onboarding`，无需 token，用邮箱验证码/邀请码。
- 调用范式：`mcp_tool_list`（按 `crm` / `platform` / `onboarding` 过滤）→ `mcp_tool_get`（取 schema，调用前必做）→ `mcp_tool_call`。

## 三轨路由

| 场景 | 轨道 | 连接器 |
|------|------|--------|
| 查/写客户、跟进、看板、导入导出 | 租户端 | jianke-crm |
| 新建租户、邀请成员、平台管理 | 平台端 | jianke-crm-platform |
| 新用户自助注册、兑换邀请 | 引导端 | jianke-crm-onboarding |

## 租户端 12 工具

只读（scope `crm:read`）：
- `crm_get_whoami` — 当前身份/工作区/权限范围
- `crm_get_meta` — 枚举（stage/level/followTypes）
- `crm_get_dashboard` — 经营看板汇总
- `crm_search_customers` — 客户列表；参数 keyword, stage, level, page, pageSize(≤50)
- `crm_get_customer` — 客户详情+联系人；customerId(必填)
- `crm_list_owners` — 可分配的客户经理
- `crm_list_follows` — 跟进记录；customerId, dueOnly(bool), page, pageSize(≤50)
- `crm_export_customers` — 批量导出(≤200)；keyword, stage, level, limit

写入（scope `crm:write`）：
- `crm_create_customer` — name(必填), industry, level(A/B/C), stage, amount, contacts[]
- `crm_update_customer` — PATCH：customerId(必填)，只传要改的字段
- `crm_create_follow` — customerId(必填), type(电话/拜访/微信/邮件), date(YYYY-MM-DD), content, nextDate, nextNote
- `crm_import_customers` — 批量导入(≤50/次)；rows[]，同名自动跳过

## 枚举值

- stage：初步接洽 | 需求确认 | 方案演示 | 商务谈判 | 已签约
- level：A | B | C
- 跟进 type：电话 | 拜访 | 微信 | 邮件

调用写工具前，若用户给的值不在枚举内（如阶段名拼错），先 `crm_get_meta` 核对再纠正，不要硬塞。

## 平台端 5 工具

`platform_create_tenant` / `platform_invite_owner` / `platform_invite_member` / `platform_list_invitations` / `platform_revoke_invitation`

## 引导端 4 工具

- `onboarding_send_register_code`（email）
- `onboarding_register_tenant`（email, code, tenantName, username, name；可选 slug, createMcpToken, mcpScopes, mcpExpiresInDays）→ 返回 `jk_live_` token 与 workbuddyConfig
- `onboarding_preview_invite`（inviteToken）
- `onboarding_redeem_invite`（inviteToken）→ 返回 `jk_live_` token

## 错误处理

| 错误码 | 含义 | 处理 |
|--------|------|------|
| 401 / needs-auth | Token 过期/无效 | 提示重新创建 token 并更新连接器 |
| INSUFFICIENT_SCOPE | 只读 token 调写工具 | 提示创建含 `crm:write` 的 token |
| DUPLICATE_CUSTOMER | 同名客户已存在 | 先 search 检索确认 |
| QUOTA_EXCEEDED | 套餐客户数上限 | 提示升级套餐 |
| INVALID_DATE | 日期格式错 | 用 YYYY-MM-DD |
| CODE_RATE_LIMITED | 验证码 60 秒冷却 | 等 60 秒再发；首次返回 INTERNAL_ERROR 可能已发送成功，让用户查邮箱 |
| NOT_FOUND | 客户 ID 无权限/不存在 | 确认 ID 属于当前工作区 |

## 安全规则

- 写操作（create/update/import）执行前，向用户复述将要写入的具体内容并确认。
- 批量导入先展示条数与样例行，确认后再执行。
- 不主动暴露 token 明文；仅在用户要求时展示，展示用占位符。
- 日期一律 `YYYY-MM-DD`，不臆测时区。
