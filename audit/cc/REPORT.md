# ARTEX-CC 只读审计报告

基准：Silver-cybersec/ARTEX-CC `main` @ `e351713b2b40560f670dcda3d5e640f2283a1f79`
提交时间：2026-12-12 11:50:09 香港时间（UTC+8）（2026-12-12T03:50:09Z）
作者：Owen Pierce &lt;88474954+sresarehumantoo@users.noreply.github.com&gt;
查询时间：2026-12-14 23:11–23:20 香港时间（UTC+8）
上游对照：https://github.com/sresarehumantoo/ARTEX-CC `main` @ `cc3c29dfbb9d0affa8195a26cbb7742611b787c2`（2026-12-14 07:55:26 香港时间，2026-12-13T23:55:26Z）。2026-12-14 23:11 香港时间 fetch 到的 `upstream/main` 仍是该提交。
方法：静态阅读源码、清单和 CI，并对 OSV、GitHub 提交/文件 blob、模块代理和上游 checksums 文本做只读查询。未构建、未安装、未部署、未跑攻击工具、未对真实目标测试。下面的「已确认」都指读到了路径和行号，不是动态验证。

## 总结论

本基准是 sresarehumantoo/ARTEX-CC 的快照 fork，与 BaaRai/ARTEX、RuoJi6/ARTEX、failsafe-security/artex 没有共同提交；四个词表文件的 git blob 与 BaaRai 提交 `a716692` 相同，抽查的其他文件不同，所以这是带部分拷贝的另一棵树。对部署者，开箱没有固定默认口令，Compose 把宿主端口绑在 127.0.0.1，并且容器内的非回环监听会强制 Web 口令。主要风险是：非 root 的回环服务可以不鉴权、凭据默认明文、空 scope 被当成全开、Intercept 只约束 Web 聊天、容器以 root 读写挂载宿主 Claude 目录并持有 NET_ADMIN，以及 CSV 未中和公式。高 0、中 6、低 4。未做动态验证，不能称为已验证可部署。上游比本基准新的 13 个提交全部未审计。

| 级别 | 数量 | 编号 |
| --- | --- | --- |
| 高 | 0 | — |
| 中 | 6 | CC-01 回环默认可不鉴权；CC-02 凭据默认明文；CC-03 空 scope 与拦截边界；CC-04 CSV 公式；CC-05 容器 root、NET_ADMIN 与宿主目录；CC-06 非 root 打开聊天 shell 时警告被丢弃 |
| 低 | 4 | CC-07 插件无签名执行；CC-08 setup token 留在 stderr；CC-09 镜像与发布锚点不完整；CC-10 多实例默认不要求身份 |

## 1. 概览与源

本仓是 Go 写的 MCP 渗透平台，git 历史独立于已核对的 ARTEX 树，词表四个文件与 BaaRai 的一笔提交字节级相同。

- 开工 HEAD 等于指定基准，没有自行切到上游。提交说明是 `findings: refuse exact duplicate findings by structured endpoint fingerprint (#650) (#689)`。父提交 `ae4e44fd747917d6a11a8e4e47d9a23b73cc11f1`。
- 本历史有 1432 个提交，唯一根是 `6b671d001968237bbb69ec9f56a171374bb3d6c7`（2026-11-22 00:00:15 香港时间，作者栏 SREsAreHumanToo，说明为 `init: scaffold cc-artex MCP tool server`）。
- 跟踪文件 932 个，其中 Go 514、TS/TSX 190。Go、TS/TSX 与 SQL 合计约 17.2 万行。语言以 Go 为主，Web 为 React/Vite，文档站为 Astro。
- 顶层组件目录：`cmd/artex-cc`、`mcpserver`、`tools`、`store`、`traffic`、`api`、`web`、`evidence`、`audit`、`identity`、`plugin`、`egress`、`enrich`、`ingest`、`report`、`config`。`audit/` 是产品的审计流代码；本报告在新建的 `audit/cc/`，没有改产品文件。
- 模块路径 `github.com/SREsAreHumanToo/ARTEX-CC`（`go.mod` 第 1 行）。`go 1.26.11`。
- LICENSE 文件是 GNU AGPL-3.0 文本。NOTICE 写 Copyright (C) 2026 SREsAreHumanToo，并写明部分文件衍生自 https://github.com/BaaRai/ARTEX ，版权栏为 Autumn-27、BaaRai 与 ARTEX 贡献者，同样是 AGPL-3.0。README 写 v0.1.0 至 v0.3.0 曾误带 MIT 文件，现按 AGPL-3.0 分发。这里只记录文本，不做许可证结论。
- GitHub 仓库为 public fork，创建于 2026-12-12 22:43:49 香港时间，`parent` 与 `source` 都是 sresarehumantoo/ARTEX-CC，默认分支 `main`。

谱系（只认共同提交或 blob，不认名字）：

- 与 parent：同一 git 历史。合并基就是本基准。fork 侧 0 个独有提交，上游侧 13 个。这是快进，不是历史分叉，所以 GitHub compare 的领先数和本地 `rev-list` 一致。
- 与 BaaRai/ARTEX、RuoJi6/ARTEX、failsafe-security/artex：本仓根提交和本基准 SHA 在这三仓都不存在（GitHub 422）。本仓只有一个根，因此整段祖先都不可能出现在这三仓。三仓 `go.mod` 的模块路径都是 `github.com/Autumn-27/artex`，与本仓不同。查询时三仓 `main` 尖端：BaaRai `59971174f7aaf3fb62f47249aec145f6c6189c27`（2026-12-14 23:09:27 香港时间），RuoJi6 `c556195791832f207986059bbac46abf7737696e`（2026-12-09 14:18:36 香港时间），failsafe-security `e4d45ea518267c63ad6f1bd6b05198280d0ee0c9`（2026-12-09 18:53:07 香港时间）。
- 树对比：NOTICE 点名的词表来自 BaaRai `a716692ebb05c378462e8f13d9b5ce77b7514846`（2026-12-07 02:17:05 香港时间，说明为合并词表 PR）。该提交不在本仓对象库，也不在 parent 的该 SHA 查询结果里。四个 blob 与本基准相同：`wordlists/common.txt` `ad4486fe1e8a4be5b449af70e34f7e7ac9bf6c12`，`api.txt` `5ad7948588de8900626ecca6d0da3038c2a45f3d`，`subdomains.txt` `294469a58ef3460f81f82e6217ecfa25dac6da45`，`params.txt` `aeab53810286e08f98ba7ebd89694d8d209cdb80`。`web/src/lib/status.ts` 的 blob 不同（本仓 `c2ab2a0714d4781d8d60216b35b461f85137a618`，BaaRai 该提交 `befa83affb3a6e7fcba80244bb75079cc43f21ce`）。BaaRai 该提交与其 `main` 上都没有 `store/schema.sql` 这条路径（contents API 404）。
- Autumn-27/ARTEX：2026-12-14 23:18:02 香港时间 `git ls-remote` 返回 Repository not found。共同提交未核实。BaaRai 等仓使用模块路径 `github.com/Autumn-27/artex` 只是它们自己的 `go.mod` 文本，不能代替对 Autumn-27 仓库的提交对比。

## 2. 架构

操作者的模型在进程外做决定，本程序保存参与状态、录流量、执行被调用的工具，信任边界是本机用户、MCP 调用方和数据库口令。

- 入口是 `artex-cc`。`serve --stdio` 给本机 Claude Code；`serve` 的 HTTP 默认 `localhost:9400`；`--web` 在同一端口提供 REST 和界面，并强制 MCP bearer。
- 工具面：`tools.RegisterAll` 加上 `mcpserver` 的 `list_sessions` 与 `switch_engagement`，源码登记 71 个名字，与 `mcpserver/catalog_test.go` 的常量 71 一致。本单未运行该测试。流量工具另在 `--proxy` 时注册。测试常量还期望 13 个工具带 `RequiresProxy`，本单未逐个复核该布尔值。
- 状态在 PostgreSQL（`store`，pgx）。流量索引另用 sqlite 文件（`cmd/artex-cc/health.go` 打开只读 sqlite）。AGENTS.md 写 PostgreSQL 是唯一后端，指的是参与数据；流量索引是文件库。
- 记录代理在 `traffic/`，基于 `github.com/lqqyt2423/go-mitmproxy` 的伪版本。目标流量写入数据目录；发往 Anthropic 主机的流分开存放并掩码凭据头。SOCKS5 可选，且依赖代理已经开启。
- Web 聊天在 `api/` 里启动操作者指定的 `claude` 二进制，用 PreToolUse 钩子做 Intercept。stdio 上的 Claude Code 不走这个钩子。
- 多实例：同一数据库上的 `LISTEN/NOTIFY`、意图租约、`switch_engagement`。身份头可选。
- 证据在数据目录的 `evidence/`。插件从本地目录执行。审计流写 `audit/*.jsonl`（产品代码，不是本报告）。

信任如何跨过去：

- MCP 调用方一旦能连上（回环无 token，或持有 bearer），就能调用全部已注册工具，包括读凭据和 `capture_command_output`。
- Web 在强制登录时用 bcrypt 会话；不强制时 REST 对能访问该端口的人开放。浏览器跨源写请求有 `sameOriginWrites`（`api/security.go` 23–39 行）。
- 空 scope 在 `store/scope.go` 564–568 行被定义成所有主机都在范围内，代理按这个快照放行。
- 执行器防火墙只在 `ARTEX_EXEC_EGRESS` 不为 off、进程是 Linux root、并且具备 iptables 与 `CAP_NET_ADMIN`/`CAP_SETPCAP` 时安装。Docker Compose 把该变量设为 `scope`。非 Docker 默认关闭。
- enrich 与代理的拨号拒绝回环、链路本地、云元数据、数据库地址和本服务端口，除非某条 IP/CIDR 规则点名该地址（`cmd/artex-cc/main.go` 1511–1526 行，`api/egress_internal.go` 98–110 行）。`enrich.DialControl` 在 `main.go` 679 行接到这组拒绝。目标 TLS 探测使用 `InsecureSkipVerify`（`enrich/enrich.go` 185 行），这是对目标证书的产品行为。

## 3. 代码安全

对部署者的已确认问题是 6 条中和 4 条低；下面先列出产品故意具备的渗透能力，再列出宿主侧问题。未做动态验证。

故意具备的能力（产品功能，不单列成漏洞）：

- 71 个 MCP 工具覆盖资产、意图、发现、凭据、范围、流量回放、证据和 `capture_command_output`。
- 记录代理解密并保存目标 HTTP，可选保存 TCP。目标证书不按公共 CA 验证。
- 镜像在 `PENTEST_TOOLS=1` 时安装 nmap、impacket、bloodhound、john、nuclei、ffuf、evil-winrm 等。`Dockerfile` 99 行给 nmap `cap_net_raw`，129 行设置 `NMAP_PRIVILEGED=1`。执行器在出站防火墙开启时设置 `no_new_privs`（`main.go` 666 行），文件能力因此到不了这些命令。
- `eval/vulnapp` 是仓内靶场，不进入服务二进制的已读入口。

对部署者的问题：

- CC-01（中，鉴权）：非 root、回环、默认不开聊天 shell 时，`--web` 不要求口令，REST 含凭据接口。未加 `--web` 的回环 HTTP MCP 不要求 bearer。证据：`cmd/artex-cc/main.go` 251–266、307–321、502 行；`api/auth.go` 193–195 行；`api/chat_shell.go` 99–102 行。
- CC-02（中，敏感数据）：无 `ARTEX_CREDENTIAL_KEY` 时口令明文入库，MCP 默认不掩码，`list_task_credentials` 的 JSON 含 `password`。Compose 将该密钥默认留空。证据：`main.go` 578、631 行；`store/crypto.go` 66–71 行；`store/credentials.go` 21 行；`docker-compose.yml` 65 行。
- CC-03（中，代理约束）：目标 HTML title 进入 fact 再回到模型。没有主机规则时所有主机都在范围内，默认 egress 策略是 alert，范围内请求不告警。Intercept 的 allow/ask/deny 只作用于 Web 聊天钩子。非 Docker 默认不做出站防火墙，范围门只解析命令文本里的目标名。证据：`store/scope.go` 564–568 行；`enrich/enrich.go` 235–239 行；`api/intercept.go` 105–111 行；`api/intercept_enforce.go` 1179–1186 行；`main.go` 1699 行。
- CC-04（中，导出）：CSV 只转义引号，不中和公式前缀。证据：`web/src/lib/export.ts` 13–26 行，以及 Activity、Coverage、Credentials 页的同类拼接。
- CC-05（中，容器）：运行镜像没有 `USER`。Compose 把 `NET_ADMIN` 给整个服务，把 `${HOME}/.claude` 读写挂到 `/root/.claude`，并加入 `host.docker.internal:host-gateway`。宿主端口发布在 127.0.0.1。未证明逃逸。证据：`Dockerfile` 30–132 行；`docker-compose.yml` 97–108 行；`docker-entrypoint.sh` 60–64 行。
- CC-06（中，命令执行）：`ARTEX_CHAT_SHELL=on` 在非 root 时仍以服务用户跑 Bash，并能读数据目录；`main.go` 492 行丢掉了这段警告。默认 auto 不会走到这里。证据：`api/chat_shell.go` 103–106 行。
- CC-07（低）：插件目录中的可执行文件在启动时被执行，无签名。`plugin/discovery.go` 66 行。
- CC-08（低）：没有固定默认口令。setup token 为 16 字节随机数，设密前写在 stderr 并在重启后仍然有效。数据库口令由 `docker/postgres-entrypoint.sh` 17–18 行生成。入口脚本会警告一种历史默认口令仍写在连接串里，本报告不抄录该口令。
- CC-09（低）：基础镜像无 digest；`gem install evil-winrm` 无校验和；发布 checksum 无签名，goreleaser 版本为 `"~> v2"`。
- CC-10（低）：默认不要求 `X-Artex-Identity`。意图租约 30 分钟。Compose 的数据库 DSN 是 `sslmode=disable`。

监听与暴露：

- 原生默认是回环。非回环且没有 MCP token 时，未加 `--web` 的 `serve` 直接退出。
- Compose 发布 `127.0.0.1:9400` 和 `127.0.0.1:8788`。容器内部仍是 `:9400` 与 `0.0.0.0:8788`，后者依赖生成的 `ARTEX_PROXY_AUTH`。
- `claude-login` 只在 profile `login` 下启动，回调端口段发布在 127.0.0.1。

遥测与更新：

- 已读的 Go 服务路径没有自更新，也没有独立的统计上报端点。
- Web 聊天在把代理变量交给 `claude` 时追加 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`（`api/chat_shell.go` 235–247 行）。
- 文档站 lock 依赖 `@astrojs/telemetry`。本单未跑 site 构建，不能确认构建时是否外发。
- CI 把覆盖率上传到 codecov，token 来自 secret。Homebrew 工作流设置了 `HOMEBREW_NO_ANALYTICS=1`。

## 4. 功能与使用

README 里的主路径在源码中有对应实现；本单没有运行任何一条，全部标未实测。

| README 或仓内说明 | 结论 | 依据 |
| --- | --- | --- |
| 71 个 MCP 工具 | 已实现（源码登记），未实测 | 工具名清点与 `mcpserver/catalog_test.go` 常量 |
| 资产图与探索图 | 已实现，未实测 | `tools/asset_tools.go`、`tools/exploration_tools.go`、`web/src` 的图组件 |
| 多实例协调 | 已实现，未实测 | 租约、`switch_engagement`、数据库变更通知、可选身份 |
| Web UI | 已实现，未实测 | `web/` 与 `serve --web` |
| 记录代理与证据 | 已实现，未实测 | `traffic/`、`evidence/`；代理工具要 `--proxy` 才注册 |
| 用 Claude 订阅、服务自身不带模型密钥 | 已实现（服务不调用模型），未实测 | 聊天运行 `claude` 二进制；账户存在数据目录 |
| `docker compose up` 与首次 setup token | 已实现于入口脚本，未实测 | `docker-compose.yml`、`docker-entrypoint.sh`、`api/auth.go` |
| Homebrew cask | 发布配置已写，未实测 | `.goreleaser.yaml` 77–92 行指向另一仓库 `homebrew-tap` |
| HTB Forest 约 8 分钟 | 未见实现于可复核的原始记录 | README 的宣传句。`eval/` 有场景夹具，没有该次运行的证据包 |
| 只支持 PostgreSQL | 部分 | 参与数据是 PostgreSQL；流量索引用 sqlite |

使用面（未实测）：`init`、`serve`、`health`、`tools`、`identity`、`web-info`、`wrapup`。配置来自标志、`ARTEX_*` 环境变量和数据目录里的 `.artex.json`。典型流程是 init、把 MCP 配进 Claude Code、由模型调用工具；Web 聊天是另一条入口。

## 5. 编译与部署要求

构建方式写在 Dockerfile 和 Makefile 里，版本以文件为准；本单没有编译，也没有把镜像拉起来，不能称为已验证可部署。

- Go：`go.mod` 写 `go 1.26.11`。CI 使用 `1.26.x`。Dockerfile 构建阶段是 `golang:1.26-alpine`，tag 不包含补丁号。
- Node：`web/.nvmrc` 为 `22`。`site/package.json` 写 `>=22.23.4`。Dockerfile 前端阶段是 `node:22-alpine`。
- 数据库：Compose 为 `postgres:16-alpine`。连接串来自 `--pg` 或 `ARTEX_PG`。
- 前端：`web` 用 npm ci 与 Vite 构建，产物经 `go:embed` 进二进制（Dockerfile 注释与 COPY）。
- 镜像内 Claude Code 版本参数默认 `2.1.333`。
- 硬件需求：README、AGENTS.md、Dockerfile 都没有写 CPU、内存或磁盘下限。此项未覆盖，没有从代码反推一个数字。
- 外网：构建需要 Go 模块代理、npm、Alpine 包、GitHub Releases（nuclei/ffuf）、RubyGems（evil-winrm）和容器仓库。运行时，模型调用走操作者的 Claude 账户；目标流量由参与范围决定。服务进程未见自更新。
- 文档与代码：AGENTS.md 的「PostgreSQL 是唯一后端」没有把流量 sqlite 索引算进去。README 的 71 个工具与源码常量一致。Compose 的出站默认是 `scope`，与「非 Docker 默认 off」的说明一致。

## 未审计的上游提交

上游 `cc3c29dfbb9d0affa8195a26cbb7742611b787c2` 比本基准新 13 个提交，作者日期最晚为 2026-12-14 07:55:26 香港时间。这些提交不进入上面的结论。

提交（新到旧，时间已换算成香港时间）：

- `cc3c29df` 2026-12-14 07:55:26，Owen Pierce，`release v0.14.0 (#708)`
- `63a80467` 2026-12-14 06:26:22，Omar Elshamy，导入包不得带着 verified/proven 标记
- `eea13a13` 2026-12-14 03:33:23，Owen Pierce，changelog 提及 go-mitmproxy
- `6a7c0607` 2026-12-14 03:33:14，Omar Elshamy，IP 字面量代理测试里的证书检查
- `31a192ed` 2026-12-14 01:39:48，Owen Pierce，`bind_fact_evidence`
- `39bde91d` 2026-12-14 01:04:52，Owen Pierce，nuclei 与发现证据说明
- `fdbcf630` 2026-12-14 01:04:22，Owen Pierce，go-mitmproxy 升到 v1.9.6
- `b0787211` 2026-12-13 19:01:08，Owen Pierce，测试计时
- `563245c0` 2026-12-13 18:29:36，Owen Pierce，路径段折叠
- `27ba0953` 2026-12-13 18:17:19，dependabot[bot]，mcp-go 1.7.0 到 1.8.0
- `a1725487` 2026-12-13 18:17:09，dependabot[bot]，`golang.org/x/sys` 0.50.0 到 0.51.0
- `458b9353` 2026-12-13 14:55:20，Owen Pierce，发现端点展示与 CSV 公式单元格
- `9cff2466` 2026-12-13 13:29:23，Owen Pierce，测试 stdout

文件范围：87 个文件，+3631/−308。目录覆盖 `api/`、`cmd/artex-cc/`、`docker/`、`docs/`、`mcpserver/`、`report/`、`site/`、`store/`、`tools/`、`traffic/`、`web/src/`。其中 `458b9353` 的标题涉及 CC-04 那类 CSV 行为，本单没有把该补丁当成已修复。

## 未覆盖

- 动态验证、部署、性能、拓扑全表、许可证法律意见、私库留存、对旧审计的重做：本单未启用。
- Autumn-27/ARTEX 仓库不可访问，与它的共同提交未核实。
- 未对 BaaRai 全树做递归 diff，只对比了词表、`status.ts` 和 `schema.sql` 路径。
- 未拉镜像层，未下载 nuclei、ffuf、gem 的字节。
- 未运行 site 构建，Astro 遥测是否外发未核实。
- Homebrew tap 仓库不在本树。
- `go-mitmproxy` 那笔合并的补丁正文未逐行审计。
- Python 哈希清单和镜像 OS 包未做逐条 OSV。
- 上游 13 个提交未审计。
