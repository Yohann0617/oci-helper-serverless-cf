# OCI Helper Serverless（部署到 Cloudflare Workers）
> 原项目：https://github.com/Yohann0617/oci-helper

一键把 **OCI 抢机 / 实例管理面板**部署到你自己的 Cloudflare 账号。

## 特点

- **推送即部署**：每次 push 到 `main` 分支，GitHub Actions 自动构建并部署到 Cloudflare Workers。
- **D1 数据库自动检测/创建**：部署前自动检测账号下是否已有 `oci-helper-serverless` 数据库，存在则自动关联，不存在则自动创建。
- **敏感变量全部走 GitHub Secrets**：`AUTH_PASSWORD`、`AUTH_SECRET`、`KEY_SECRET`、Cloudflare API 均存在仓库 Secrets 中，不会写入任何配置文件。
- **缺密钥自动跳过**：前置校验缺少 Cloudflare / 项目 Secrets 时，对应步骤以「跳过（Skip）」呈现，不报红叉；补配后重新运行即可。
- **部署结果 Summary**：每次运行自动生成总结，包含每步状态（成功/跳过/失败）及原因、Worker 访问地址。
- 数据库表结构由 Worker 在**首次请求时自动创建**，无需执行任何 SQL。
- 只需要一个 Worker + 一个 D1 数据库，部署后即可通过浏览器使用。

## 快速部署

📖 **详细部署步骤见 [部署指南（deploy.md）](./deploy.md)**，包含：

1. Fork 本仓库
2. 创建 Cloudflare API Token（含所需权限表）
3. 配置 5 个 GitHub Secrets
4. 推送触发部署（4 步自动流程：检测 Cloudflare → 检测项目 Secrets → 自动检测/创建 D1 → 部署）
5. 后续更新方式

也可以直接用 Cloudflare 官方 **Deploy 按钮**（见 deploy.md「方式二」），或在本机命令行部署（见「方式三」）。

## 后续更新

所有部署方式都基于**你 Fork 的仓库**，更新流程一致：

1. 在你 Fork 的仓库页面点 **Sync fork → Update branch**。
2. GitHub Actions 自动重新构建部署（若没有自动触发，到 Actions 页面手动 Run workflow）。

## 需要哪些 OCI API 权限

在 OCI 控制台创建一个 IAM 用户 + API Key，把 user OCID / tenancy OCID / fingerprint / 私钥填到系统设置。建议给该用户单独的组，策略最小化，例如：

```
Allow group <你的组> to manage instance-family in tenancy
Allow group <你的组> to manage volume-family in tenancy
Allow group <你的组> to manage virtual-network-family in tenancy
Allow group <你的组> to read identities in tenancy
Allow group <你的组> to inspect limits in tenancy
```

换 IP 任务需要 `manage vnic-attachment-family in tenancy`。配额查询功能需要 `inspect limits in tenancy`（上面策略已包含）。本项目不调用容量报告接口，无需 `compute-capacity-report-family` 权限。

## 隐私与数据

- OCI 私钥、私钥口令、任务 root 密码及系统密钥均用 `KEY_SECRET` 经 HKDF-SHA256 派生的 AES-256-GCM 加密后存在**你自己的 D1 数据库**，本项目不收集任何数据；缺少 `KEY_SECRET` 时拒绝服务与写入。登录 token 含 `jti` 与口令版本，改密即失效。
- GitHub Actions 部署时只会把 Secrets 写入本次 CI 运行时的临时配置文件，不会写回仓库或日志。