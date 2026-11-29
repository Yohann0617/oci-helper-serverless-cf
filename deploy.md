# 部署指南（Deploy）

把 **OCI 抢机 / 实例管理面板**部署到你自己的 Cloudflare 账号，全部流程由 **GitHub Actions 自动完成**：推送到 `main` 分支即自动检测/创建 D1 数据库并部署，无需手动操作控制台。

## 特点

- **推送即部署**：每次 push 到 `main` 分支自动构建并部署到 Cloudflare Workers。
- **D1 数据库自动检测/创建**：GitHub Actions 部署前自动检测账号下是否已有名为 `oci-helper-serverless` 的 D1 数据库，存在则自动关联，不存在则自动创建。
- **敏感变量全部走 GitHub Secrets**：`AUTH_PASSWORD`、`AUTH_SECRET`、`KEY_SECRET`、Cloudflare API 均存在仓库 Secrets 中，不会写入任何配置文件。
- **两步前置校验（缺则跳过）**：部署前先校验 Cloudflare API 相关 Secrets，再校验项目必填 Secrets；缺少的步骤会以「跳过（Skip）」状态呈现，**不会报红叉**，补配后重新运行即可。只有真正部署出错时才显示失败。
- **部署结果 Summary**：每次运行结束自动生成总结，包含每步状态（成功/跳过/失败）及原因、Worker 访问地址。
- 数据库表结构由 Worker 在**首次请求时自动创建**，无需执行任何 SQL。
- 只需要一个 Worker + 一个 D1 数据库，部署后即可通过浏览器使用。

## 方式一：GitHub Actions 自动部署（推荐）

### 1. Fork 本仓库

打开 https://github.com/Yohann0617/oci-helper-serverless-cf ，点右上角 **Fork → Create fork**，之后所有操作都在你自己的 Fork 上进行。

### 2. 创建 Cloudflare API Token

Cloudflare Dashboard → 右上角头像 → **My Profile → API Tokens → Create Token**，选择 **Create Custom Token**，添加以下权限（Account 级别）：

| 权限 | 级别 | 用途 |
|---|---|---|
| Account → Workers Scripts | Edit | 上传/更新 Worker |
| Account → D1 | Edit | 自动检测/创建 D1 数据库 |
| Account → Account Settings | Read | 读取账号信息 |

Account Resources 选 **Include → All accounts**，创建后复制 Token 值。

> 同时记下你的 **Cloudflare Account ID**：Dashboard 右下角「Account ID」可直接复制。

### 3. 配置 GitHub Secrets

进入你 Fork 的仓库 → **Settings → Secrets and variables → Actions → New repository secret**，添加以下 5 个 Secret：

| Secret 名称 | 必填 | 说明 |
|---|---|---|
| `CLOUDFLARE_API_TOKEN` | ✅ | 第 2 步创建的 Cloudflare API Token |
| `CLOUDFLARE_ACCOUNT_ID` | ✅ | 你的 Cloudflare 账号 ID |
| `AUTH_PASSWORD` | ✅ | 登录密码（未设置时 Worker 会生成随机初始密码并输出到日志） |
| `AUTH_SECRET` | ✅ | 一串随机长字符串，仅用于签名登录 token |
| `KEY_SECRET` | ✅ | 一串随机长字符串，用于加密 OCI 私钥等敏感数据（**修改后已录入的敏感配置需重新添加**） |

> 生成随机密钥：`openssl rand -base64 32`
>
> 提示：如果你之前已用旧方式部署过，可从原 Worker 的 **Settings → Variables and Secrets** 中把已配置的三个值原样复制过来（尤其是 `KEY_SECRET`，换掉会导致已存的 OCI 私钥等数据全部无法解密）。

### 4. 推送触发部署

把任意改动推送到 Fork 的 `main` 分支（或到 Actions 页面手动 **Run workflow**）。GitHub Actions 会依次执行：

1. **检测 Cloudflare API Secrets**：确认 `CLOUDFLARE_API_TOKEN`、`CLOUDFLARE_ACCOUNT_ID` 已配置；缺少则跳过后续部署。
2. **检测项目必填 Secrets**：确认 `AUTH_PASSWORD`、`AUTH_SECRET`、`KEY_SECRET` 已配置；缺少则跳过后续部署。
3. **自动检测/创建 D1 数据库**：检测账号下是否已有 `oci-helper-serverless` 数据库——有则自动关联，无则自动创建。
4. **部署到 Cloudflare**：使用自动生成的配置（含真实 `database_id` 与三个 Secrets）执行 `wrangler deploy`。

任何一步因缺少密钥被跳过，都会在 Actions 页面的 **Summary** 里明确显示「跳过（Skip）+ 缺少哪个 Secret」，补配后重新运行即可；只有真正部署出错（如 API Token 无权限、D1 创建失败）才会显示红叉失败。

部署完成后，打开 Worker 域名（`https://oci-helper-serverless.<你的子域>.workers.dev`）登录，首次请求会自动建表。

### 5. 后续更新

上游仓库发布新版本后，在你的 Fork 页面点 **Sync fork → Update branch** 同步即可，GitHub Actions 会自动重新部署。由于 `database_id` 由 CI 自动检测注入，**同步时不会产生数据库配置冲突**。

## 方式二：Deploy 按钮（可选）

> 不想用 GitHub Actions、想用 Cloudflare 官方部署向导的话，也可以直接用下面的按钮。向导会自动 Fork 仓库并引导你新建 D1 数据库。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Yohann0617/oci-helper-serverless-cf)

这种方式下数据库 ID 会由向导写回你 Fork 仓库的 `wrangler.toml`（覆盖占位符）。若你之后切回 GitHub Actions 方式，`wrangler.toml` 中的 ID 会被 CI 自动检测覆盖，不受影响。

## 方式三：本机命令行部署（可选）

<details>
    <summary> ☜ Read more 👨‍💻</summary>

如果你想在自己机器上部署：

```bash
git clone https://github.com/Yohann0617/oci-helper-serverless-cf.git
cd oci-helper-serverless-cf
npm install
npx wrangler login
npx wrangler d1 create oci-helper-serverless   # 把返回的 database_id 填进 wrangler.toml
npx wrangler deploy
```

</details>

## 部署后必做（安全🔒）

> 使用 GitHub Actions 方式时，以下三个变量已通过 GitHub Secrets 自动注入 Worker，**无需**再到控制台手动配置。

- `AUTH_PASSWORD`：你的登录密码。修改该变量会使已签发 token 立即失效。
- `AUTH_SECRET`：一串随机长字符串（仅用于签名登录 token，与加密密钥相互独立）。
- `KEY_SECRET`：另一串随机长字符串（**必填**，用于 HKDF 派生 AES-GCM 密钥加密 OCI 私钥、私钥口令、root 密码及系统密钥；**修改后已录入的敏感配置需重新添加**）。

在「系统设置」页填写 Telegram Bot Token / Chat ID（可选，用于通知）。

> 提示：本项目没有默认口令。若未设置 `AUTH_PASSWORD`，请从 Worker 日志获取随机初始密码并尽快改为自己的密码。

<img width="898" height="555" alt="image" src="https://github.com/user-attachments/assets/9d4a62fd-55be-402d-bb38-b336ac8831a7" />

## 常见问题

- **Actions Summary 显示「跳过 Cloudflare Secrets」**：到 Settings → Secrets and variables → Actions 添加 `CLOUDFLARE_API_TOKEN` 和 `CLOUDFLARE_ACCOUNT_ID`，然后重新推送或手动 Run workflow。
- **Actions Summary 显示「跳过项目 Secrets」**：添加 `AUTH_PASSWORD`、`AUTH_SECRET`、`KEY_SECRET` 后重跑。
- **部署失败（D1 创建失败）**：检查 API Token 是否包含 **D1 → Edit** 权限，以及是否已勾选正确的 Account。
- **部署成功但页面报错 / 提示数据库未初始化**：Worker 没有名为 `DB` 的 D1 绑定。确认 `wrangler.toml` 中 `database_id` 不是占位符（GitHub Actions 会自动注入；若手动部署需填入真实 ID）。
- **改了 `KEY_SECRET` 后原有 OCI 配置报解密失败**：这是预期行为，加密密钥已变，需重新录入私钥等敏感信息。
- **同步上游后 `wrangler.toml` 出现冲突**：GitHub Actions 方式下数据库由 CI 自动检测，`wrangler.toml` 中保持占位符即可，直接选择「保留上游版本」即可，不会影响部署。
- **报 `Cannot apply new-sqlite-class migration ...` (10074)**：说明你的 Worker 里已有早期的 Durable Object 命名空间。本仓库配置已改用声明式 `exports`，正常情况下不会触发；若仍出现，请用最新仓库重新同步部署，或删除旧 Worker 后重建（D1 数据不受影响，`KEY_SECRET` 需沿用）。