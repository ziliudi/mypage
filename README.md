# mypage｜私人网址导航

一个基于原生 HTML/CSS/JavaScript、Cloudflare Pages Functions、D1 和 R2 的私人导航站。前台公开访问，后台仅管理员登录。

## 功能

- 响应式卡片导航、浅色/深色主题
- 后台路径：`/guanliyuan`
- 修改网页名称（位于添加站点之前）
- 添加、编辑、删除、隐藏/显示站点
- 拖拽排序并保存到 D1
- 站点图标使用外部图片 URL，加载失败显示文字占位
- 管理员首次访问时自动初始化；PBKDF2-SHA256 密码哈希（310,000 次）
- HttpOnly、Secure、SameSite=Strict 会话 Cookie，8 小时过期
- 登录失败次数限制、修改密码、退出登录

## Cloudflare 部署

### 1. 创建资源

在 Cloudflare 控制台创建：
- D1 数据库，名称：`mypage`
- R2 存储桶，名称：`mypage`

进入 D1 的 Console，执行仓库中的 `schema.sql`。

### 2. 创建 Pages 项目

将 GitHub 仓库 `ziliudi/mypage` 连接到 Cloudflare Pages。框架选择 None，Build command 留空，Build output directory 填 `/`（若控制台不接受则填 `.`）。

### 3. 绑定资源

Pages 项目 → Settings → Functions → Bindings：
- D1 database：变量名 `DB`，选择数据库 `mypage`
- R2 bucket：变量名 `BUCKET`，选择存储桶 `mypage`

`wrangler.toml` 中的 database_id 仅供 Wrangler 本地开发/CLI 部署使用；通过 Pages 控制台绑定时以控制台绑定为准。若使用 Wrangler，请把占位 database_id 替换为实际 ID。

### 4. 配置环境变量与 Secrets

Pages 项目 → Settings → Variables and Secrets，分别添加 Production（如需预览环境也可添加 Preview）：

普通变量：
- `ADMIN_INITIAL_USERNAME`：首次初始化的管理员用户名

Secrets：
- `ADMIN_INITIAL_PASSWORD`：首次初始化密码，建议使用密码管理器生成的长密码
- `SESSION_SECRET`：随机高强度密钥，至少 32 字节随机值

不要把真实密码或 Secret 写进 Git 仓库。初始管理员仅在 admins 表为空时创建一次。完成首次登录后，可在后台修改管理员密码。若忘记密码，需要通过受控的数据库维护流程重置管理员记录；不要重新设置初始化变量来尝试覆盖已有账号。

### 5. 部署

保存设置并触发一次重新部署。之后推送到 GitHub 默认分支会自动触发 Cloudflare Pages 部署。

## 本地预览

建议使用 Wrangler Pages 开发环境，并配置 D1/R2 本地绑定。不要将生产数据库用于测试。

## API

- `GET /api/public`：公开标题和可见站点
- `POST /api/login`、`POST /api/logout`
- `GET /api/admin`：管理数据
- `POST /api/settings`：修改网页名称
- `POST /api/sites`、`PUT|DELETE /api/sites/:id`
- `POST /api/reorder`
- `POST /api/password`

R2 当前作为预留绑定，不用于重复保存站点文本；后续可扩展数据库备份和 JSON 导出。

## 安全说明

请使用 HTTPS。不要公开分享后台密码。管理员登录后建议立即修改初始密码。当前登录限速按来源 IP 记录在 D1；如站点流量较大，可进一步接入 Cloudflare Turnstile 或 WAF 规则。