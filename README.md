# 智能核票 · 发票核验系统

> 本地运行的发票核验工作台：批量导入发票，OCR 识别票面字段，规则引擎核验，人工复核后进入台账，并可推送 ERP。

[![Java 21](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](backend/build.gradle)
[![Spring Boot 3.5](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?logo=springboot&logoColor=white)](backend/build.gradle)
[![Vue 3](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)](frontend/package.json)
[![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)](compose.yaml)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](compose.yaml)

## 目录

- [项目简介](#项目简介)
- [界面截图](#界面截图)
- [快速开始](#快速开始)
- [功能说明](#功能说明)
- [测试](#测试)
- [备份](#备份)
- [ERP 对接](#erp-对接)
- [项目结构](#项目结构)

## 项目简介

「智能核票」是一个面向发票核验场景的本地系统，覆盖从票据导入到入账推送的完整闭环：

- **导入**：一次最多上传 100 个 JPG / JPEG / PNG / PDF，每个不超过 20 MiB，支持批次进度跟踪。
- **识别**：带文本层的 PDF 在本地解析；图片类票据调用配置的大模型视觉接口识别。
- **核验**：必填字段、格式、日期范围、金额一致性（金额 + 税额 = 价税合计，容差 0.01）、置信度等确定性规则。
- **查重**：精确重复直接拦截（`BLOCKED_DUPLICATE`），疑似重复给出重复依据供人工判断。
- **复核**：工作台支持修正字段、查看核验问题与票面预览，通过后进入台账。
- **台账**：按条件筛选，支持导出 CSV 与 Excel。
- **推送**：已通过票据可按幂等键推送到 ERP，失败回滚、可重试。

技术栈：Vue 3 + Vite 前端，Spring Boot 3.5 / Java 21 后端，PostgreSQL 17 持久化，Flyway 管理迁移，Docker Compose 编排。

## 界面截图

所有截图来自本地真实运行的系统（合成演示数据）。

**登录**：邮箱 + 密码进入核票工作区。

![登录页](docs/readme-shots/01-login.png)

**导入票据**：拖拽或选择 JPG / JPEG / PNG / PDF，批量上传。

![导入票据](docs/readme-shots/02-imports.png)

**导入进度**：批次状态与每个文件的识别结果一目了然。

![导入进度](docs/readme-shots/03-import-progress.png)

**复核工作台**：左侧处理队列、中间票面预览、右侧识别结果表单。

![复核工作台](docs/readme-shots/04-review.png)

**核验问题**：规则引擎发现的问题（如金额不一致）与重复依据直接展示在复核界面。

![核验问题](docs/readme-shots/05-review-issues.png)

**台账**：已通过票据的筛选列表与 CSV / Excel 导出。

![台账](docs/readme-shots/06-ledger.png)

**OCR 凭证**：在设置页配置识别服务的服务域名与访问令牌，保存后只显示域名掩码。

![OCR 凭证](docs/readme-shots/07-ocr-settings.png)

## 快速开始

本地启动、配置、备份与测试说明。下面的命令都在 PowerShell 中执行，工作目录为仓库根目录。

### 环境变量

```powershell
Copy-Item .env.example .env
```

按下面的说明改 `.env`。文件里只放占位符或你自己在本机生成的值，不要把 `.env`、数据库转储或存储目录提交到 Git。

必填：

| 变量 | 要求 |
| --- | --- |
| `POSTGRES_PASSWORD` | 本机 PostgreSQL 口令 |
| `APP_JWT_SECRET` | 至少 32 字节 |
| `APP_CREDENTIAL_MASTER_KEY` | 恰好 32 字节的 Base64 |
| `APP_STORAGE_ROOT` | 发票文件存储目录，例如 `./data` |

可选：

| 变量 | 说明 |
| --- | --- |
| `APP_JWT_SECURE_COOKIE` | 本地 HTTP 设为 `false`。未设置时默认为 `true`，Cookie 只在 HTTPS 下发送 |
| `APP_ERP_PUSH_URL` | 已通过票据要推送到的 ERP 地址，必须是 `http` 或 `https`。未设置时推送会返回「尚未配置 ERP 推送地址」 |
| `APP_ERP_PUSH_TOKEN` | 可选。设置后，推送请求带 `Authorization: Bearer` |

生成密钥时使用下面这种形状，不要把示例输出当作真实密钥：

```powershell
[Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Maximum 256 }))
```

把该命令的输出写入 `APP_CREDENTIAL_MASTER_KEY`。同一形状的输出作为 `APP_JWT_SECRET` 时，按 UTF-8 计算超过 32 字节。如果希望 JWT 使用解码后的 32 字节，在值前面加上 `base64:`。

`docker compose` 会读取仓库根目录的 `.env`，用来替换 `compose.yaml` 中的 `${POSTGRES_PASSWORD}`。后端 `bootRun` 只读取当前进程的环境变量。启动后端前，在同一个 PowerShell 会话中导入：

```powershell
Get-Content .env | ForEach-Object {
    if ($_ -match '^\s*#' -or $_ -notmatch '=') { return }
    $name, $value = $_.Split('=', 2)
    Set-Item -Path "Env:$($name.Trim())" -Value $value.Trim()
}
```

### 启动

先启动 PostgreSQL。数据库名和用户都是 `invoice`，端口 `5432`。

```powershell
docker compose up -d
```

Flyway 在后端启动时执行迁移，不需要单独的迁移命令。

后端监听 `8080`：

```powershell
cd backend; .\gradlew.bat bootRun
```

另开一个终端启动前端。前端开发服务器端口是 `5173`。Vite 把 `/api` 代理到 `http://127.0.0.1:8080`。

```powershell
cd frontend; npm install; npm run dev
```

默认端口：Postgres `5432`，后端 `8080`，前端 `5173`。浏览器打开 `http://127.0.0.1:5173`。

开发服务已经占用 `5432` 或 `8080` 时，不要同时再起下面这套。整包把数据库、后端和页面放在一起，页面从 `http://127.0.0.1:8088` 进入，`/api` 由页面容器转到后端。先停掉本机的 `bootRun` 和 Vite。

```powershell
docker compose -f compose.prod.yaml up -d --build
```

## 功能说明

### 发票导入

- 支持 JPG、JPEG、PNG、PDF，单文件不超过 20 MiB，一次最多 100 个文件。
- 上传按批次管理，页面实时显示每个文件的处理状态（排队中、识别中、待复核、已通过、已拦截、处理失败）。
- 文件原件存储在 `APP_STORAGE_ROOT`，数据库只保存元数据与识别结果。

### OCR 识别

- 带文本层的 PDF 由后端本地解析（需包含「发票」等票面字样），无需配置识别凭证。
- 图片类票据（JPG / PNG）及无文本层的 PDF 走配置的大模型视觉接口，按 OpenAI 兼容的 chat/completions 协议调用，请求头为 `Authorization: Bearer <访问令牌>`，页面图片以 data URL 提交。
- 识别结果统一规范化为发票代码、发票号码、开票日期、金额、税额、价税合计等字段，供核验规则使用。

### 规则核验

确定性规则引擎（不依赖模型）对每张票执行：

| 规则 | 说明 |
| --- | --- |
| 必填字段 | 按票据类型检查发票代码、号码、日期、价税合计等 |
| 格式校验 | 增值税专用 / 普通发票的代码（10–12 位）与号码（8 位）格式 |
| 日期范围 | 开票日期不能在未来，也不能早于系统允许的最早年份 |
| 金额一致性 | 金额 + 税额 与 价税合计 一致，容差 0.01 |
| 置信度 | 识别置信度过低的字段进入人工核验 |
| 未知票种 | 无法识别票种时标记为未知，转人工复核 |

核验问题逐条展示在复核工作台，人工修正字段后重新核验。

### 重复检测

- 精确重复（相同发票代码 + 号码等关键字段）直接标记 `BLOCKED_DUPLICATE`，复核界面不可通过。
- 疑似重复给出重复依据（Duplicate Evidence），由人工判断。

### 复核、台账与推送

- 复核工作台：处理队列 + 票面预览 + 可编辑的识别结果，一键通过或修正后通过。
- 台账：汇总已通过票据，支持按发票类型、号码、日期范围筛选，导出 CSV 与 Excel。
- ERP：已通过票据 POST 到 `APP_ERP_PUSH_URL`，请求体含 `invoiceId`、`invoiceType`、`invoiceCode`、`invoiceNumber`、`invoiceDate`、`amount`、`tax`、`total`；支持 `Idempotency-Key` 幂等重推。

### 安全

- 注册 / 登录使用 JWT，令牌放在 HttpOnly Cookie 中，变更请求需携带 `X-XSRF-TOKEN` 防 CSRF。
- OCR 凭证用 AES-GCM 加密后存入数据库，查询接口只返回域名掩码，不回填令牌。
- 跨用户访问他人的发票、批次、文件一律返回 404（见端到端测试）。

## 测试

```powershell
cd backend; .\gradlew.bat test
cd frontend; npm test -- --run
cd e2e; npm test
```

端到端测试需要 Docker。它会自行启动一套 Postgres，映射到端口 `55432`，并启动 WireMock，不使用上面那套 `5432` 开发库。

## 备份

转储 Postgres 数据库，并复制 `APP_STORAGE_ROOT` 指向的目录。不要提交转储文件，也不要提交该存储目录。PowerShell 5.1 的 `>` 会按控制台编码解码标准输出再写成 UTF-16，所以用 `cmd /c` 关闭 TTY 并按原始字节写出 SQL。

```powershell
cmd /c "docker compose exec -T postgres pg_dump -U invoice -d invoice > invoice-backup.sql"
Copy-Item -Recurse $env:APP_STORAGE_ROOT .\storage-backup
```

## ERP 对接

已通过票据推送到 `APP_ERP_PUSH_URL`。对接字段和错误码见 [docs/api/erp-integration.md](docs/api/erp-integration.md)。

## 项目结构

```text
├── backend/                  # Spring Boot 3.5 API（Java 21）
│   └── src/main/java/com/acme/invoice/
│       ├── identity/         # 注册、登录、JWT 与 CSRF
│       ├── ingestion/        # 批量上传、文件存储与批次进度
│       ├── ocr/              # OCR 调用、结果解析与字段规范化
│       ├── verification/     # 规则核验引擎
│       ├── deduplication/    # 精确 / 疑似重复检测
│       ├── review/           # 人工复核与字段修正
│       ├── ledger/           # 台账查询与导出
│       ├── erp/              # ERP 推送与幂等回执
│       ├── credential/       # OCR 凭证加密存储
│       └── audit/            # 审计事件
├── frontend/                 # Vue 3 + Vite 单页应用
├── e2e/                      # Playwright 端到端测试（含 WireMock）
├── benchmark/                # 核验基准 fixtures
├── docs/api/                 # ERP 接口文档
├── compose.yaml              # 开发依赖：PostgreSQL 17
└── compose.prod.yaml         # 整包生产部署（页面 :8088）
```
