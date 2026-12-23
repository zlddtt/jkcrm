---
name: crm-setup-guide
version: 1.0.0
description: Account, team and workspace setup for 简客 CRM — check your identity/scopes, connect a token, register a new tenant, or invite members via platform/onboarding tracks.
description_en: Identity, token setup, tenant registration and member invites for Jianke CRM.
description_zh: 简客 CRM 账户与团队——查身份权限、连接 token、自助注册新租户、平台端邀请成员开户。
user-invocable: true
argument-hint: 例：我的权限范围是什么 / 注册一个新公司 / 邀请同事加入 / 连接器怎么配
argument-hint-en: e.g. my scopes, register tenant, invite member, set up connector
argument-hint-zh: 例：查身份权限 / 注册租户 / 邀请成员 / 配置连接
---

# 账户与团队

前置：读 [CRM 知识库](../crm-toolkit/SKILL.md) 三轨说明。

## 场景分流

### 查身份/权限
「我是谁 / 有哪些权限」→ `crm_get_whoami`（展示 user/tenant/roles/scopes）。

### 连接器未配好 / needs-auth
「连不上 / token 无效」→ 指导：
1. 登录 `https://crm.tokentran.com` → 个人中心 → MCP 访问令牌 → 新建，勾选 `crm:read` + `crm:write`。
2. 复制 `jk_live_` token，到「设置 → 连接器 → jianke-crm → 编辑」，Authorization 头填 `Bearer <token>`。
3. 用 `crm_get_whoami` 验证。

### 自助注册新租户（引导端，无需 token）
「帮我注册一个新公司」→
1. `onboarding_send_register_code(email)`。若返回 INTERNAL_ERROR 但随后 429，多半已发出，让用户查邮箱。
2. 拿到 6 位验证码后，补齐 tenantName、username、name（管理员姓名）→ `onboarding_register_tenant(...)`。
3. 返回的 `jk_live_` token 提示用户更新到 jianke-crm 连接器即可开始用。

### 邀请成员 / 平台开户（平台端，需 jk_platform_ token）
「邀请同事加入」→ `platform_invite_member` 等；提示平台端需单独的 `jk_platform_` token，租户 owner 身份无法自助获取，需向平台管理员申请后配到 jianke-crm-platform 连接器。

## 规则

- 涉及邮箱、姓名等个人信息，用用户提供的，不臆造。
- 注册写操作前先复述所有字段让用户确认。
- 绝不把 token 明文回显给用户（除用户主动索要，用占位符）。
