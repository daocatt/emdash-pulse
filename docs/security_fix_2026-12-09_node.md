# 安全补丁：Node.js 2026-12-09 安全版本（24.22.3 → 24.24.0）

> 状态：**代码已打补丁并验证 typecheck / build / 启动，未构建镜像、未部署**。

## 1. 公告

- 公告：<https://nodejs.org/en/blog/vulnerability/december-2026-security-releases>
- 发布日期：2026-12-09（`nodejs.org/dist/index.json` 中标记日期为 2026-12-07，`security: true`）
- 修复版本：**22.24.0 / 24.24.0 / 26.15.0**
- 漏洞数量：**17 个**（4 high / 12 medium / 1 low）
- 附带依赖更新：llhttp、openssl、undici、zstd

## 2. 版本选型

本项目原本已经钉在 `24.22.3`（2026-11-11 安全版本），本次只是**同一条 24.x 线上的补丁号推进**：
`24.22.3` → `24.24.0`。不涉及大版本迁移，也不改变 LTS 线（24.x = Active LTS Krypton，EOL 2028-04）。

## 3. 影响判定

服务端是 Astro 7 + `@astrojs/node`（自带 Node HTTP 服务），用 `pg` + `ioredis` +
`@aws-sdk/client-s3` + `resend`。`src/` 内**没有直接 import 任何 `node:*` 内置模块**
（全部经由依赖间接使用）。

| CVE | 严重度 | 本项目的情况 |
| :--- | :--- | :--- |
| CVE-2026-143941 HTTP/2 `respondWithFD()` 在途读 use-after-free | high | **不受影响**：`@astrojs/node` 走 `node:http`，未启用 `http2` 模块 |
| CVE-2026-143942 TLS 重协商换证书后 `authorized` 仍为 true | high | 不适用：容器内不监听 TLS（HTTPS 由前置反代终结），未启用 mTLS |
| CVE-2026-143943 带括号 IPv6 字面量（`[::1]`）跳过 IP SAN 匹配 | high | 不适用：未自建 `https.Agent`，无 `checkServerIdentity` 路径 |
| CVE-2026-143948 crypto 解析带 `Proc-Type`/`DEK-Info` 的 PEM 公钥时同步读 stdin/TTY | high | **不受影响**：`src/` 内无 `createPublicKey` / `publicEncrypt` / `publicDecrypt` / `createVerify` / `encapsulate` |
| CVE-2026-143884 / 143936 HTTP/2 会话挂起与 `maxSessionMemory` 绕过 | medium | 不适用：未启用 `http2` |
| CVE-2026-144275 `ERR_PROXY_INVALID_CONFIG` 泄露代理凭据 | medium | 不适用：未使用 `NODE_USE_ENV_PROXY` |
| CVE-2026-143937 / 143938 / 143940 / 143947 PSK / SNI / CRL / session cache | medium | 不适用：未启用 mTLS、`addContext()`、`crl`、TLS-PSK、外部 session cache |
| CVE-2026-143946 Permission Model 下 `fs.readFile`/`writeFile` 的 Buffer 路径 TOCTOU | medium | 不适用：容器内不用 `--permission` |
| CVE-2026-144276 / 144277 TLS 会话复用跳过 `checkServerIdentity` / 主机名校验 | medium | 不适用：未自建 `https.Agent`，无出网 HTTPS 调用 |
| CVE-2026-143949 `net.Server` 的 `blockList` 在 Worker 转移时被丢弃 | medium | 不适用：未使用 `blockList` 选项 |
| CVE-2026-144283 `secureConnection` 中 `socket.destroy()` 后仍执行请求处理器 | medium | 不适用：容器内不监听 TLS |
| CVE-2026-123873 `v8.setHeapSnapshotNearHeapLimit()` 写出 `--allow-fs-write` 之外 | low | 不适用：不用 Permission Model，也未调用该 API |

**应用层零命中**，但 24.22.3 落后两个补丁号，按策略升级。

## 4. 改动清单

| 文件 | 改动 |
| :--- | :--- |
| `Dockerfile` | 两处 `node:24.22.3-alpine`（deps / runner）→ `node:24.24.0-alpine`；补文件头注释说明钉补丁号的原因与当前版本 |
| `.github/workflows/deploy.yml` | `node-version: "24.22.1"` → `"24.24.0"`。**这是一处既有漂移**：CI 原本跑 `24.22.1`，比 Dockerfile 的 `24.22.3` 还旧两个补丁号，等于 CI 验证的不是线上那个 Node |
| `package.json` | `engines.node` `>=24.22.3` → `>=24.24.0` |
| `package-lock.json` | 仅同步根 package 的 `engines` 字段（不重新解析依赖） |
| `.nvmrc`（新增） | `24.24.0`，本地开发与 CI 对齐 |
| `docs/security_fix_2026-12-09_node.md`（新增） | 本文件 |

### 未改动

- 业务代码零改动：`src/`、`scripts/`、`plugins/` 全部未动。
- 本项目没有 `@types/node`（类型来自 `astro` 与各依赖自带声明），无需调整。
- `docker-compose.yml` / `.env` 未动。
- 其余依赖版本未动（`@hono/node-server` / `hono` 已在 `5aeceb7` / `fb7d554` 升到修复 CVE-2026-126210 的版本）。

## 5. 验证结果

本地在 **Node v24.24.0** 下执行：

| 检查 | 结果 |
| :--- | :--- |
| `npm run plugin:build`（`npm run build --workspaces`） | ✅ 通过 |
| `npm run typecheck:all`（两套主题 `astro check`） | ✅ 127 个文件，**0 errors / 0 warnings**（1 hint 为既有） |
| `npm run build`（`SITE_THEME=news-factory`） | ✅ 通过，13.66s |
| 服务启动（`node ./dist/server/entry.mjs`） | ✅ 正常启动（`@astrojs/node`） |
| `GET /` | ✅ 200 |

> 冒烟用的临时数据库 `pulse_smoke` 已在验证后删除。
>
> 启动日志里的 `Failed to enable search for articles/pages: Full-text search is only available
> with SQLite databases` 是 emdash 在 Postgres 上的既有行为（FTS 只支持 SQLite），
> 与本次 Node 版本变更无关。本项目也没有 `/api/health` 路由（返回 404 属正常）。

官方发布核对：

- `https://nodejs.org/dist/index.json` 中 `v24.24.0`（2026-12-07，`security: true`，LTS Krypton）存在；
- Docker Hub `library/node:24.24.0-alpine` 标签存在（HTTP 200）。

## 6. 部署方需要做的事

> ⚠️ **本项目部署走 `production` 分支**，不是 `main`。
> `.github/workflows/deploy.yml` 只在 push 到 `production` 时触发（`main` 仅作开发）。
> 本次补丁提交在 `main`，**要让线上生效必须把 `production` 推进到包含该提交的位置**。

1. 把 `production` 推进到 `main`（注意：`production` 当前落后 `main` 9 个提交，
   推进后这 9 个提交会一起上线，其中包含 emdash 1.3.0→1.6.0 升级、
   CVE-2026-126210 修复、Node 24.22.1→24.22.3 等）：

   ```bash
   git checkout production
   git merge main --ff-only
   git push origin production      # 触发 GitHub CD
   ```

2. CD 流水线会 SSH 到 VPS 执行 `docker compose build --no-cache` + `up -d`，
   失败即中止（不会沿用旧镜像假装成功）。

3. 核对线上版本：

   ```bash
   docker compose exec <app 服务名> node -v      # 期望 v24.24.0
   ```

4. 冒烟：首页、两套主题（`news-factory` / `pulse-news`）、`/_emdash` 后台、
   订阅周报/月报 cron、搜索重建（`npm run search:rebuild`）。

## 7. 回滚

把 `Dockerfile` 两处 `FROM` 改回 `node:24.22.3-alpine`、`deploy.yml` 的
`node-version` 改回 `"24.22.1"`、`package.json` 的 `engines.node` 改回 `>=24.22.3`
并重新 build 即可。本次不涉及数据库结构、持久化数据与业务代码，回滚无数据风险。
