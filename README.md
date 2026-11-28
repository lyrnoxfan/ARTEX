<div align="center">

# ARTEX

**AI 自主渗透测试系统** · 百度 agent+ 攻防挑战赛冠军项目

![Go](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/License-AGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey)

🌐 **在线 Demo**：<https://artex-demo.vercel.app/>

</div>

---

## 简介

ARTEX 是一套由 **LLM 多 agent 驱动的自主渗透测试系统**。后端以 Go 编写为单个内嵌前端的可执行文件，前端为 Next.js 应用，数据落地于 PostgreSQL。系统用**资产图 + 探索图**双图组织“目标是什么”和“测到什么程度”，由 planner 规划、worker 执行、mainagent 负责人在环路对话，并辅以流量录制、命令拦截审批、漏洞复测与 IM 推送等运营能力，把一次渗透从情报收集推进到漏洞验证与复测闭环。

---

## 截图预览

> 完整交互见[在线 Demo](https://artex-demo.vercel.app/)。

| 仪表盘 | 任务列表 | 会话 / 工具调用 |
| :---: | :---: | :---: |
| ![仪表盘](screenshots/dashboard.png) | ![任务](screenshots/tasks.png) | ![执行过程](screenshots/sessions.png) |

| 探索链路 | 发现 | 资产覆盖图 |
| :---: | :---: | :---: |
| ![探索链路](screenshots/graph.png) | ![发现](screenshots/findings.png) | ![资产覆盖图](screenshots/assets_test.png) |

| 流量录制 | 人在环路对话 | 拦截审批 |
| :---: | :---: | :---: |
| ![流量](screenshots/traffic.png) | ![对话](screenshots/chat.png) | ![拦截](screenshots/intercept.png) |

---

## ✨ 功能特性

- **双图架构**：**资产图**（全局共享的资产真值库：域名 / 子域 / IP / 服务 / 应用 / 端点）与**探索图**（每任务独立的 goal / intent / fact / finding / hint 血缘链）分离，靠锚点关联；由此支撑资产测试覆盖度与资产覆盖图。
- **自主探索闭环**：事件驱动引擎，图一变即唤醒 planner；planner 在共享 todolist 上按依赖逐步派意图，worker 领取单条意图、调用真实工具执行并把新资产 / 事实 / 漏洞写回，直至目标被证明。
- **worker 间过程级信息交换**：后续 worker 可检索其他 work 的执行过程（`search_all_worker_traces` / `list_worker_traces` / `get_worker_trace`），复用过程中的观察，减少重复劳动。
- **人在环路**：对话式 mainagent 随时介入；工具调用经**命令拦截 / 审批门**，全局审批记录、任务内拦截审批与对话审批卡片均可展开查看详情。
- **流量录制**：内置记录型 MITM 代理与 CA 留痕，Bash / HTTP 执行全过程留痕，作为证据与复现依据。
- **漏洞复测**：可编辑的 `retester` agent 独立复测，结论分为「仍可复现 / 已修复 / 无法确认」；判定已修复时自动同步漏洞处置状态。
- **漏洞推送**：发现可推送到钉钉、飞书、企业微信、通用 Webhook、Telegram、邮件六类渠道，支持实时 / 汇总模式、四维过滤、投递历史与失败重发、凭据掩码回显。
- **资产同步**：接入 [ScopeSentry](https://github.com/Autumn-27/ScopeSentry)，按项目或任务维度一键导入资产并按公司范围归并。
- **可扩展**：内置技能（api-recon / playwright-cli / scopesentry）与技能上传；支持 MCP（Streamable HTTP 与旧版 SSE）；支持自定义工具与多 LLM 配置。
- **一键更新与回滚**：页面可检查并安装新版本，下载后做 SHA256 校验与冒烟测试，失败不留坏程序，连续启动失败自动回滚到上一版本。

---

## 🧱 技术栈 / 架构

- **后端**：Go 1.26 单二进制，`net/http` + JWT 鉴权 + SSE；`Manager` 统一托管任务、引擎与 store 生命周期。agent 能力由 [`norma`](https://github.com/Autumn-27/norma) SDK 提供（agentcore / tool / permission / harness / memory / transcript）。
- **前端**：Next.js 16（React 19，静态导出）经 `go:embed`（`-tags embedui`）内嵌进同一二进制；Tailwind CSS v4 + shadcn/ui，AntV G6 / XYFlow 负责双图可视化，TanStack Table 承载列表。
- **数据**：PostgreSQL 16（pgx）为主数据源，schema 随启动幂等迁移；流量录制落 SQLite。
- **支撑子系统**：记录型 MITM 代理（go-mitmproxy）、guard / intercept 审批门、enrich 异步补全、notify 多渠推送、llmpool 池健康与配额、report / evidence 报告与证据。

```
前端 Next.js ──HTTP/SSE── server(net/http) ── Manager ── engine
                                                 │
                              ┌──────────────────┼──────────────────┐
                           planner             worker ×N          mainagent
                              └────────── PostgreSQL 双图 + activity ──────────┘
```

---

## 🚀 快速开始 / 构建

> 依赖 **PostgreSQL**；探索需配置 **LLM**（`ANTHROPIC_API_KEY` 或 `OPENAI_API_KEY`，也可在 UI 里配）。安装后打开 <http://localhost:8787>，首次进入 `/setup` 设置管理员密码。

### 方式一：一键安装脚本（推荐）

```bash
git clone https://github.com/lyrnoxfan/ARTEX.git
cd ARTEX
./install.sh
```

脚本自动检测 / 安装 Docker，并让你选择 **① 全部 Docker** 或 **② 本地编译运行**：
- **① 全部 Docker**：填 Postgres 密码（可回车随机）→ 写 `.env` → `docker compose up -d`。
- **② 本地运行**：选数据库 → 生成 `config.json` → `go` 编译内嵌单二进制 → 启动。

### 方式二：Docker Compose（手动）

```bash
git clone https://github.com/lyrnoxfan/ARTEX.git
cd ARTEX
cp .env.example .env          # 填 POSTGRES_PASSWORD，可选 ANTHROPIC_API_KEY
docker compose up -d          # 拉取 autumn27/artex 镜像 + postgres
# → http://localhost:8787
```

镜像已含常用工具（ripgrep / curl / vim / npm / nmap 等）；`./skills` 与 `./data` 以绑定挂载持久化。

### 方式三：从源码编译单二进制

```bash
# 1) 前端静态导出
cd web && npm ci && npm run build:static && cd ..
# 2) 拷进内嵌目录
cp -r web/out server/webui/dist
# 3) 编译（-tags embedui 才内嵌前端）
CGO_ENABLED=0 go build -tags embedui -o artex ./cmd/artex
./start.sh
```

### 方式四：预编译二进制（Releases）

到 [Releases](https://github.com/lyrnoxfan/ARTEX/releases) 下载对应平台 zip，解压得到 `artex` + `start.sh`（Windows 为 `start.bat`）+ `skills/` + `config.example.json`：

```bash
cp config.example.json config.json   # 填好 database 连接
./start.sh                           # → http://localhost:8787
```

> 请用 `start.sh` / `start.bat` 启动而非直接 `./artex`：它是守护脚本，程序退出后按退出码决定是否重拉，页面「一键更新」靠它完成换装。后台常驻：`nohup ./start.sh >artex.log 2>&1 &`。

### 构建跨平台发布包

```bash
./build.sh --release
# 产物：dist/artex-<version>-*.zip（Linux/macOS amd64+arm64、Windows amd64）
ARTEX_TARGETS=linux/amd64,windows/amd64 ./build.sh --release   # 自定义目标
```

### 开发与测试

```bash
./dev.sh          # 后端(:8787) + 流量代理(:8788) + 前端 next dev(:5173) → http://localhost:5173
go test ./...     # 后端测试
```

**常用配置**（`config.json`，或环境变量 `ARTEX_PG_DSN` 覆盖）：

```json
{
  "database": { "host": "127.0.0.1", "port": 5432, "user": "artex", "password": "yourpass", "dbname": "artex", "sslmode": "disable" }
}
```

LLM：`export ANTHROPIC_API_KEY=sk-...`（或 `OPENAI_API_KEY`），也可在 UI「LLM 配置」页填写；可选 `ARTEX_LLM_PROVIDER` / `ARTEX_LLM_MODEL` / `ARTEX_LLM_BASE_URL` / `ARTEX_LLM_PROXY`。

---

## 📂 目录结构

```
ARTEX/
├── cmd/artex/        程序入口（启动参数 / 横幅 / 自更新引导）
├── agent/            多 agent 引擎：goals · planner · worker · mainagent
├── server/           net/http 路由 · JWT · SSE · Manager 生命周期
├── db/               PostgreSQL 双图落地 · schema 幂等迁移
├── traffic/          流量录制代理（MITM + SQLite 落盘）
├── guard/ · intercept/   工具审批门 · 命令拦截
├── enrich/ · notify/ · report/ · evidence/   补全 · 推送 · 报告 · 证据
├── llmpool/ · llmrec/ · mcphttp/   LLM 池 · 调用记录 · MCP 客户端
├── skills/           内置技能：api-recon · playwright-cli · scopesentry
├── web/              Next.js 前端（静态导出后 go:embed 内嵌）
└── build.sh · start.sh · install.sh · Dockerfile   构建 / 运行 / 部署
```

---

## 📄 许可 / 致谢

### 开源协议

本项目采用 **GNU Affero General Public License v3.0（AGPL-3.0）** 授权，完整条款见仓库根目录的 [LICENSE](LICENSE)。任何人可自由使用、修改和分发，但**衍生作品必须同样以 AGPL-3.0 开源**；特别地，若修改本项目并通过网络向用户提供服务，也必须向这些用户公开对应的完整源码。

### 使用限制与免责声明

开源协议本身不限制用途；以下为作者对使用者的额外约定，请务必遵守。

- **仅限**：个人学习、代码研究，以及在**本地隔离环境**中进行技术原理验证等非攻击性用途。
- **禁止**：对任何网站、线上服务或联网系统发起扫描、探测、利用或攻击（无论是否获得授权、是否为自有资产）；任何实际渗透测试、攻防对抗或生产环境使用；非法入侵、数据窃取、勒索、拒绝服务或任何破坏性、犯罪性活动。
- **合规责任**：使用者须自行遵守所在国家/地区关于网络安全、数据保护与计算机犯罪的全部法律法规；因使用本工具产生的一切法律责任与后果由使用者自行承担。
- **免责**：本项目按“现状（AS IS）”提供，不附带任何明示或默示担保；作者及贡献者不对使用本工具导致的任何直接或间接损失、数据丢失、系统损坏或法律纠纷承担责任。下载、安装或使用即表示已阅读并同意上述条款。

### 致谢

- Agent 能力：[`norma`](https://github.com/Autumn-27/norma)
- 资产数据同步：[ScopeSentry](https://github.com/Autumn-27/ScopeSentry)
- 思路参考：[oritera/Cairn](https://github.com/oritera/Cairn)
- 审批详情组件参考：[RuoJi6/AegisHook](https://github.com/RuoJi6/AegisHook)

---

## 交流群

扫码关注微信公众号 **SecSentry**，后台私信即可入群交流。

<div align="center">

<img src="screenshots/wx.png" alt="微信公众号 SecSentry" width="360" />

</div>
