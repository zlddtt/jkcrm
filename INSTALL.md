# 安装到 QwenWork / 千问办公

本插件是 **QwenWork（千问办公）自定义插件**，包含 5 个技能（4 个用户可调用 + 1 个内置知识库）。任何使用者都能通过下面两种方式装到自己电脑上。

## 方式 A：Git Clone（推荐）

1. Clone 本仓库到你的 QwenWork 自定义插件目录：

**macOS / Linux**

```bash
git clone https://github.com/<你的用户名>/crm-assistant.git \
  ~/.qwenworkcn/plugins-custom/crm-assistant
```

**Windows（PowerShell）**

```powershell
git clone https://github.com/<你的用户名>/crm-assistant.git `
  "$env:USERPROFILE\.qwenworkcn\plugins-custom\crm-assistant"
```

2. **完全退出并重启 QwenWork**（插件在启动时扫描）。
3. 「设置 → 插件」里应能看到 **我的 CRM助理**，打开开关启用。
4. 对话输入 `@` 或 `/` 即可调用其中 4 个技能。

## 方式 B：下载 ZIP

1. 在仓库主页 → Code → Download ZIP，或从 Releases 下载。
2. 解压后把整个 `crm-assistant` 文件夹放到：
   - macOS/Linux：`~/.qwenworkcn/plugins-custom/crm-assistant/`
   - Windows：`%USERPROFILE%\.qwenworkcn\plugins-custom\crm-assistant\`
3. 重启 QwenWork，在插件页启用。

## 首次使用（配置简客 CRM 连接）

插件依赖 **简客 CRM（Jianke CRM）** MCP 服务。装好后按提示配置一次即可：

1. 登录 `https://crm.tokentran.com`（如没有账号，用引导端自助注册）。
2. 「个人中心 → MCP 访问令牌」新建 token，勾选 `crm:read` + `crm:write`。
3. QwenWork「设置 → 连接器 → 自定义 MCP」新增 `jianke-crm`：
   - URL：`https://crm.tokentran.com/mcp`
   - Header：`Authorization: Bearer <你的 jk_live_ token>`
4. 对话里问一句「我的权限范围是什么」验证连通即可。

> 详细步骤见插件内 `CONNECTORS.md`。

## 目录结构

```
crm-assistant/
├── .qwenwork-plugin/plugin.json    # 插件元数据
├── .mcp.json                        # 引导式 MCP 配置（不含真实凭证）
├── CONNECTORS.md                    # 连接器配置说明
├── README.md                        # 插件介绍
├── INSTALL.md                       # 本文件
└── skills/
    ├── crm-toolkit/SKILL.md         # 内部知识库（用户菜单不可见）
    ├── customer-manager/SKILL.md
    ├── followup-assistant/SKILL.md
    ├── pipeline-report/SKILL.md
    └── crm-setup-guide/SKILL.md
```

## 安全说明

- `.mcp.json` 使用 `guided-setup` 模式，**不包含任何用户的真实 token / 邮箱 / 公司信息**。
- 每个使用者安装后填自己的凭证，凭证只保存在其本机的连接器配置里。
- 上架前建议自己 grep 一遍仓库确认无泄露：`grep -rniE "jk_live_[A-Za-z0-9]{20}|@qq\.com" .`
