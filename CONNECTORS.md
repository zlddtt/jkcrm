# Connectors（数据连接）

本插件的核心数据源是 **简客 CRM（Jianke CRM）** MCP 服务。所有 CRM 技能都通过它读写真实数据。

| 品类 | 连上后能做什么 | 支持的服务 | 配置方式 |
|------|---------------|-----------|----------|
| CRM 系统 | 客户增删改查、跟进、看板、导入导出 | 简客 CRM（jianke-crm） | 引导式：登录平台建 `jk_live_` token，填入连接器 Authorization 头 |
| CRM 平台管理 | 建租户、邀请成员、开户 | 简客 CRM 平台端（jianke-crm-platform） | 需 `jk_platform_` token（向平台管理员申请） |
| CRM 注册引导 | 自助注册、兑换邀请 | 简客 CRM 引导端（jianke-crm-onboarding） | 无需 token，用邮箱验证码 |
| 文档平台 | 分析结果发布为文档 | 钉钉文档 / Notion / 飞书文档 | 连接器设置页启用 |
| 数据表格 | 导出写入在线表 | 钉钉AI表格 / 飞书多维表 | 连接器设置页启用 |
| 沟通/日历 | 待跟进推送、跟进提醒日程 | 钉钉 / 飞书 / Google Calendar | 连接器设置页启用 |

## 主连接器：简客 CRM 配置步骤

1. 登录 `https://crm.tokentran.com` → 个人中心 → **MCP 访问令牌** → 新建，勾选 `crm:read` + `crm:write`。
2. 复制 `jk_live_` 开头的 token。
3. 在本应用「设置 → 连接器 → 自定义 MCP」添加 `jianke-crm`：
   - URL：`https://crm.tokentran.com/mcp`
   - Header：`Authorization: Bearer <你的 token>`
4. 用「查身份」功能（`crm_get_whoami`）验证连通。

> 所有技能在无连接器时仍可给出操作指引；连上简客 CRM 后即可实际读写数据。
