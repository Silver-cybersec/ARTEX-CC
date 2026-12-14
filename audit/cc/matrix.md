# 验收矩阵

基准：Silver-cybersec/ARTEX-CC `main` @ `e351713b2b40560f670dcda3d5e640f2283a1f79`
提交时间：2026-12-12 11:50:09 香港时间（UTC+8）（2026-12-12T03:50:09Z）
作者：Owen Pierce &lt;88474954+sresarehumantoo@users.noreply.github.com&gt;
查询时间：2026-12-14 23:11–23:20 香港时间（UTC+8）
方法：按本表逐项做静态阅读和只读查询。未构建、未安装、未部署、未做动态验证。

| 需求 | 检查项 | 证据 | 结论 | 未覆盖 |
| --- | --- | --- | --- | --- |
| 1. 仓库与基准 | 开工时 HEAD 是否仍为指定 SHA | 本地 `git rev-parse HEAD` 于 2026-12-14 23:11:45 香港时间等于 `e351713`；作者日期 `2026-12-11T22:50:09-05:00` | 已确认。HEAD 未变，审计基准就是该提交 | 无 |
| 1. 与上游关系 | fork 与 parent 是否同一提交，领先/落后多少；以合并基和单根历史为准 | `origin` 为 Silver-cybersec/ARTEX-CC，GitHub `parent`/`source` 为 sresarehumantoo/ARTEX-CC。`git merge-base HEAD upstream/main` = `e351713`。`rev-list --left-right --count` = `0 13`。唯一根提交 `6b671d001968237bbb69ec9f56a171374bb3d6c7` | 已确认。同一历史上的快进：fork 不领先，上游超前 13。GitHub compare 与本地计数一致，因为没有第二根 | 上游那 13 个提交的补丁内容未审计 |
| 1. 上游新提交 | 只列数量和文件范围，不并入结论 | `git diff --stat HEAD..upstream/main`：87 个文件，+3631/−308。目录见 REPORT「未审计的上游提交」 | 未审计 | 不评价这 13 个提交的安全结论 |
| 2. 用户原话 | 只做「预设的代码审计」 | 本目录四份交付物。未建专题页，未写飞书，未审 ARTEX-Ultra 与 artex_failsafe 的产品代码 | 已确认范围停在本 fork 的静态审计 | 专题页、飞书同步、另外两个仓库的审计不在本单 |
| 3. MCP 工具权限 | 71 个工具是否同一信任域，有无逐工具 ACL | 工具名清点 71，与 `mcpserver/catalog_test.go` 常量 71 一致。`list_task_credentials` 返回 password。`capture_command_output` 执行 shell。Intercept 种子在 `api/intercept.go` 105–111 行，只挂 Web 钩子 | 已确认。MCP 通道没有逐工具 ACL；聊天 Intercept 不约束直接 MCP。见 CC-01、CC-03 | 未运行目录测试，未动态调用工具 |
| 3. MCP 监听与鉴权 | 默认地址、回环是否免 token、非回环是否拒绝启动 | `main.go` 默认 `localhost:9400`；`mcpListenToken` 307–321 行；`--web` 时 `webMCPToken` 330–359 行生成 32 字节 token。Docker 入口 `:9400` | 已确认。回环 HTTP 默认可无 bearer；非回环没有 token 会退出，除非 `--web` 自己发 token。见 CC-01 | 未监听端口做探测 |
| 3. 多实例协调 | 通信总线、身份、租约 | PostgreSQL 变更发布；`identity/identity.go` HMAC；`main.go` 609–611 行默认不要求身份；`tools/claim.go` 19–27 行租约 30 分钟；compose DSN `sslmode=disable` | 已确认。信任根是数据库与 MCP 访问。见 CC-10 | 未做双实例联调 |
| 3. 代理与证据的敏感数据 | 目标流量、凭据、审计日志是否落盘，以及掩码 | `store/crypto.go` 66–71 行；`main.go` 578、631 行；`traffic/archive.go` 140 行 0600；Anthropic 流掩码头。证据文件 `evidence/evidence.go` | 已确认。凭据默认明文，MCP 默认不掩码，目标流量按捕获内容保存。见 CC-02 | 未打开一份真实流量库核对字段 |
| 3. Web UI 鉴权 | 何时强制口令、首次设密、cookie | `webAuthReason` 251–266 行；`auth.go` 193–195、268–270、311–319 行；bcrypt；口令至少 8 字符；cookie 的 Secure 在纯 HTTP 回环上关闭 | 已确认。Docker 非回环强制口令。非 root 回环 `--web` 且 shell 关闭时不要求口令。见 CC-01、CC-08 | 未在浏览器登录 |
| 3. 谱系 | 与 Autumn-27/ARTEX、RuoJi6/ARTEX、failsafe-security/artex、BaaRai/ARTEX 的共同提交或树对比 | 见 REPORT 第 1 节。词表四枚 blob 与 BaaRai `a716692` 相同；本仓单根不在那三个可访问仓库中；Autumn-27/ARTEX `ls-remote` 为 Repository not found | 已确认不是那三棵可访问树的同一历史。与 Autumn-27 仓库的共同提交未核实。部分文件拷贝已确认 | 未对 BaaRai 全树做递归 diff。Autumn-27 仓库不可访问 |
| 3. 提示注入面 | 目标内容如何进入工具结果，默认拦截和出站是否挡住 | `enrich.go` 235–239 行；空 scope `store/scope.go` 566 行；Intercept 只在 Web 钩子；`main.go` 1699 行 | 已确认数据流和默认策略。见 CC-03 | 未构造注入样本，未观察模型行为 |
| 3. 更新通道与遥测 | 运行时自更新、发布、文档站与 CI 外联 | Go 服务未见自更新调用。发布走 tag + goreleaser + Homebrew tap。聊天在代理开启时设置 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`。site 锁文件含 `@astrojs/telemetry`。CI 上传 codecov | 已确认服务进程没有独立更新器。遥测在文档站依赖和 CI，不在已读到的服务热路径。见供应链章 | 未运行 site 构建，不能确认 Astro 遥测是否发出。Homebrew tap 仓库不在本树 |
| 4. 交付物 | 中文报告、矩阵、发现列表、供应链章 | `audit/cc/REPORT.md`、`matrix.md`、`findings.json`、`supply-chain.md` | 已写入本分支 | 无 |
| 基础 1 概览与源 | SHA、规模、语言、许可与署名事实 | 932 个跟踪文件；Go 514；`go.mod` 模块路径 `github.com/SREsAreHumanToo/ARTEX-CC`；LICENSE 为 AGPL-3.0 文本；NOTICE 署名 SREsAreHumanToo，并声明衍生自 BaaRai/ARTEX | 已确认，详见 REPORT 第 1 节 | 许可证义务未做法律意见 |
| 基础 2 架构 | 组件、信任边界、跨子系统数据 | `cmd/artex-cc`、`mcpserver`、`tools`、`store`、`traffic`、`api`、`web`、`evidence`、`audit`、`plugin` | 已确认主要边界，详见 REPORT 第 2 节 | 未画拓扑全表（本单未启用） |
| 基础 3 代码安全 | 渗透能力与部署者风险分开，并分级 | findings.json 共 10 条：高 0、中 6、低 4 | 已确认静态结论。未做动态验证 | 未对每个工具做调用实验 |
| 基础 4 功能与使用 | README 宣称对照实现，标未实测 | README、`mcpserver/catalog_test.go`、`tools/register.go`、`traffic/`、`web/`、`eval/` | 主路径在源码中有实现。HTB Forest 时长未见可复核原始记录。全部未实测 | 未运行任何命令工作流 |
| 基础 5 编译与部署 | 工具链版本依据、外网、文档不符；标未实测 | `go.mod` `go 1.26.11`；`web/.nvmrc` 为 22；Dockerfile 与 compose 的镜像 tag；未见硬件需求 | 要求已从文件读出。不能称为已验证可部署 | 未编译、未拉镜像、未 `docker compose up` |
| 供应链 (a) | 各语言清单与 lock，含间接依赖 | `go.mod`/`go.sum`（58 个模块版本）、`web/package-lock.json`、`site/package-lock.json`（合计 922 个 npm 包版本）、`docker/requirements.txt` 带哈希。无 Ruby/gem lock | 已确认清单位置。gem 无 lock，记未核实 | 未安装，未展开镜像内 apk/npm 全局包的锁定树 |
| 供应链 (b) | 版本钉、校验和、git/URL 直装 | go.sum 有 h1；npm lock 有 integrity，源仅 `registry.npmjs.org`。无 `replace`。`go-mitmproxy` 为伪版本。Dockerfile 对 nuclei/ffuf 有 SHA-256 | 已确认。伪版本指向 lqqyt2423/go-mitmproxy 上存在的提交 `c58f1cc93aea` | 未逐行审计该提交补丁 |
| 供应链 (c) | 仿冒名、安装钩子、非官方源 | 两份 npm lock 的 `hasInstallScript` 仅 `fsevents`（可选、darwin）。未见 npmmirror 或其他镜像源 | 未发现仿冒名或非官方源。安装钩子限于 fsevents | 未执行安装钩子 |
| 供应链 (d) | 镜像来源、tag、digest | Dockerfile 与 compose 使用 Docker Hub 库镜像 tag，无 digest | 已确认 tag 浮动。未拉层，不得写成镜像已安全。见 CC-09 | 镜像层内容未核实 |
| 供应链 (e) | 子模块、下载脚本、运行时拉取、自更新锚 | 无 `.gitmodules`。镜像构建 wget nuclei/ffuf 并 `sha256sum -c`；`gem install` 无锚；`npm install -g` claude-code 只钉版本。Go 服务未见自更新 | nuclei/ffuf 摘要与查询时官方 checksums 文件一致。gem 与基础镜像未核实。无运行时自更新 | 未下载 nuclei/ffuf/gem 字节 |
| 供应链 (f) | CI：Action SHA、密钥、危险触发、发布签名 | `ci.yml`、`release.yml`、`site.yml`、`homebrew-cask.yml`、`dependabot.yml`。Action 使用提交 SHA。无 `pull_request_target`。`workflow_run` 只安装已发布 cask。codecov 使用 secret。发布无签名步骤 | 未发现危险的 pull_request_target。发布签名缺失，见 CC-09 | 仓库默认 GITHUB_TOKEN 权限未读到设置页，记未核实 |
| 供应链 (g) | OSV/GHSA | 2026-12-14 23:20:19–23:20:24 香港时间查询 `https://api.osv.dev/v1/querybatch`。Go 58 个版本 0 条；npm 922 个版本命中 3 个包 | 已知漏洞见 supply-chain.md 7b。查询无命中不等于已证明无恶意 | 未另查 OSV 以外的恶意包名录 |
| 供应链 (h) | 主要依赖维护状态 | `proxy.golang.org` 的 `@latest`：pgx 仍为 v5.13.0；mcp-go、x/crypto、x/net、go-mitmproxy 已有更新版本 | 直接依赖仍有人发布。本基准钉的版本落后于查询时的 latest，OSV 未返回这些钉死版本的漏洞 | 未评估维护者身份与发布签名 |
| 本单未启用 | 拓扑全表 | — | 本单未启用 | 未做 |
| 本单未启用 | 部署方案 | — | 本单未启用 | 未做 |
| 本单未启用 | 性能 | — | 本单未启用 | 未做 |
| 本单未启用 | 许可证深挖 | — | 本单未启用 | 只记录 LICENSE/NOTICE 事实 |
| 本单未启用 | 私库留存 | — | 本单未启用 | 私库留存：否 |
| 本单未启用 | 动态验证 | — | 本单未启用 | 未做 |
| 本单未启用 | 对旧审计的整体重做 | — | 本单未启用 | 未对照旧审计报告 |
