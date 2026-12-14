# 供应链

基准：Silver-cybersec/ARTEX-CC `main` @ `e351713b2b40560f670dcda3d5e640f2283a1f79`
提交时间：2026-12-12 11:50:09 香港时间（UTC+8）（2026-12-12T03:50:09Z）
作者：Owen Pierce &lt;88474954+sresarehumantoo@users.noreply.github.com&gt;
查询时间：2026-12-14 23:11–23:20 香港时间（UTC+8）。OSV 批量查询完成于 2026-12-14 23:20:24 香港时间（UTC+8）
方法：只解析清单和 lock，只读查询 OSV、模块代理、GitHub 提交和上游 checksums 文本。未安装依赖，未拉镜像层，未下载 nuclei、ffuf 或 gem 的二进制。

结论：Go 与 npm 清单没有 `replace`、非官方源或仿冒包名；OSV 对已钉的 Go 模块版本没有返回漏洞，对 npm 传递依赖返回了 8 条 GHSA，它们不在已读到的 Go 服务热路径上。基础镜像无 digest、`evil-winrm` 无校验和、发布物无签名，这三项的字节内容未核实，不能写成已确认安全。

## 7a 依赖是否恶意

结论用语只使用：未发现问题、可疑、已确认、未核实。OSV 没有返回记录，只说明这次查询没有命中，不是已证明无恶意。

- Go 模块：未发现问题。`go.mod` 无 `replace`，无 `go get` URL 直装。`go.sum` 有 58 个模块版本及 h1 校验和。直接依赖名称与常见上游一致。伪版本 `github.com/lqqyt2423/go-mitmproxy v1.9.6-0.20261129040222-c58f1cc93aea` 的 12 位提交在 `lqqyt2423/go-mitmproxy` 上解析为 `c58f1cc93aeace3752f5aab0c4f05c42addba156`（2026-11-29 12:02:22 香港时间，合并 PR #114，来源分支名含 sresarehumantoo）。这是上游仓库里的真实提交，不是改名后的另一模块。该补丁正文未逐行审计，补丁是否安全：未核实。
- npm（`web/`、`site/`）：未发现问题。两份 lock 的 `resolved` 主机只有 `registry.npmjs.org`。`hasInstallScript: true` 只出现在可选的 darwin 包 `fsevents@2.3.3`。`web/package.json` 与 `site/package.json` 的 scripts 没有 postinstall；site 的 prebuild 只跑本仓 `scripts/sync-media.mjs` 和 `scripts/gen-tools.mjs`。
- Python（镜像）：未发现问题（清单层）。`docker/requirements.in` 只有 `impacket` 和 `bloodhound`。`docker/requirements.txt` 由 pip-compile `--generate-hashes` 生成，`--no-emit-index-url`，抽查条目带 sha256。未执行 pip，未核对索引是否仍提供这些哈希：未核实。
- Ruby：未核实。`Dockerfile` 83 行 `gem install --no-document evil-winrm` 没有版本和校验和。RubyGems 元数据在查询时显示最新版 4.1（2026-09-03 20:11:34 香港时间，源码 URI `https://github.com/Hackplayers/evil-winrm`）。构建会装到查询当时的最新版，本单未安装。
- 容器基础镜像：未核实。`node:22-alpine`、`golang:1.26-alpine`、`alpine:3.21`、`postgres:16-alpine` 都是 tag，没有 digest。未拉层。见 CC-09。
- 被换名或 fork 型 Go 依赖：未发现问题。除上述伪版本外，没有第二条指向个人 fork 的模块路径。`eval/vulnapp/go.mod` 是仓内靶场夹具，不进入 `artex-cc` 主模块。
- 运行时自更新与远程工具：产品服务进程未见自更新 URL。镜像构建从 GitHub Releases 下载 nuclei 3.11.1 与 ffuf 2.1.0，并用 Dockerfile 52–57 行的 SHA-256 做 `sha256sum -c`。2026-12-14 23:20 香港时间拉取的官方 checksums 文本里，四个 linux amd64/arm64 条目与这些钉扎相同。压缩包字节未下载，发布物是否等于该 checksums 文件：未核实。`ARG CLAUDE_CODE_VERSION=2.1.333` 后 `npm install -g`，没有 lock。
- 恶意包库：本次 OSV 结果里没有 `MAL-` 编号。未另查 OSV 以外的恶意包名录。因此恶意与否对已查询版本是「未发现 OSV 收录的恶意通告」，不是已证明无恶意。

## 7b 已知漏洞

结论：Go 已钉版本在本次 OSV 查询中未发现问题。npm 传递依赖有已确认的 GHSA 条目，影响面是构建依赖，不是已读到的服务进程。

查询：`POST https://api.osv.dev/v1/querybatch`，2026-12-14 23:20:19–23:20:24 香港时间。随后对命中的 GHSA 编号读取了 OSV 漏洞文档。

### Go

`go.sum` 的 58 个模块版本全部返回空漏洞列表。其中包括：

| 模块 | 本基准版本 | 查询时 proxy.golang.org `@latest` |
| --- | --- | --- |
| `github.com/jackc/pgx/v5` | v5.13.0 | v5.13.0（2026-11-12 02:26:18 香港时间） |
| `github.com/mark3labs/mcp-go` | v1.7.0 | v1.9.0（2026-12-11 21:12:45 香港时间） |
| `github.com/lqqyt2423/go-mitmproxy` | `v1.9.6-0.20261129040222-c58f1cc93aea` | v1.9.6（2026-12-10 18:00:45 香港时间） |
| `golang.org/x/crypto` | v0.60.0 | v0.61.0（2026-12-10 00:39:07 香港时间） |
| `golang.org/x/net` | v0.64.0 | v0.65.0（2026-12-10 01:49:23 香港时间） |
| `modernc.org/sqlite` | v1.64.0 | v1.64.0（2026-12-01 10:31:14 香港时间） |
| `github.com/santhosh-tekuri/jsonschema/v6` | v6.0.3 | v6.0.3（2026-06-29 01:38:00 香港时间） |

版本落后于 `@latest` 是维护差，OSV 没有把这些差量标成漏洞。上游 main 上把 mcp-go 和 `golang.org/x/sys` 往前拨的提交不在本基准，未审计。

### npm

922 个 lock 包版本里有 3 个包命中。它们都不是 `web/package.json` 或 `site/package.json` 的直接依赖。Go 二进制和 Docker 运行阶段不安装这两份 lock；前端在构建阶段 `npm ci` 后只把 `web/dist` 拷进镜像。

| 包与版本 | 出现位置 | 由谁依赖 | OSV/GHSA | 影响版本（OSV 文档） | 摘要 |
| --- | --- | --- | --- | --- | --- |
| `cross-spawn@7.0.6` | `web/package-lock.json`，经 `execa` 与 `@dotenvx/dotenvx` 内的 `execa` | 传递 | GHSA-ghv9-86vm-4v8m、GHSA-m6qr-m48x-3xhh、GHSA-w3gc-668g-rf8f | 7.0.0 或 7.0.4 起，修复于 7.1.0 或 7.1.1 | Windows 上的命令或参数注入 |
| `minimatch@10.2.6` | `web/package-lock.json`，经 `@ts-morph/common` | 传递 | GHSA-c859-jr93-m5j4、GHSA-g3hv-75wg-m249 | 7.4.0 或 7.0.0 起，修复于 11.0.8 或 11.0.1 | `escape()` 行为偏差；glob 放大造成的拒绝服务 |
| `css-what@7.0.0` | `site/package-lock.json`，经 `css-select` 与 `svgo` | 传递 | GHSA-2xp8-p559-r942、GHSA-4x64-245j-54h4、GHSA-9j36-46c5-8qff | 2.0.0 或 3.0.0 起，修复于 8.1.0 | 选择器解析的栈耗尽，以及把原始 CSS 分隔符再序列化出去 |

结论：已确认这些版本落在 OSV 给出的影响区间内。未核实它们是否进入浏览器包或文档站运行时。`cross-spawn` 三条的利用条件是 Windows。服务进程的已读路径不加载这些包。

### 其他生态

- Python 哈希清单未送 OSV 逐条查询：未核实已知漏洞。
- `evil-winrm` 未钉版本：未核实。
- 镜像 OS 包：未拉层，未核实。
- CI 里的 `postgres:16` 在 `.github/workflows/ci.yml` 93–94 行设置了数据库口令。该口令只存在于 Actions 的临时服务，不是产品默认口令。本报告不抄录它。

## 分项证据

### (a) 清单与间接依赖

- Go：`go.mod`、`go.sum`。间接依赖在 `go.sum` 与 `go.mod` 的第二个 `require` 块。
- Node：`web/package-lock.json`、`site/package-lock.json`。无 pnpm/yarn lock。
- Python：`docker/requirements.txt` 是哈希 lock；`docker/requirements.in` 是源。
- Ruby：无 lock。
- Rust/Java：无清单。

### (b) 版本钉与直装

- Go 与 npm 由 lock/sum 钉死。
- 唯一的提交级依赖是 `go-mitmproxy` 伪版本，模块路径仍是 `github.com/lqqyt2423/go-mitmproxy`。
- 无 `replace`。

### (c) 包名、钩子、源

- 未发现与官方名差一个字符的模块或 npm 包。
- 未发现 npmmirror、goproxy.cn 或其他写死的镜像源。
- 安装钩子：仅 `fsevents`。

### (d) 镜像

- 来源是 Dockerfile 与 compose 中的库镜像名，tag 未钉 digest。
- `claude-login` 使用 `image: artex-cc:local` 且 `pull_policy: never`，不另拉应用镜像。
- 未拉层，层内容未核实。

### (e) 子模块、下载、自更新

- 无 git 子模块。
- 无 `curl | bash`。
- 构建期下载：nuclei、ffuf（有校验和，且与查询时的官方 checksums 文本一致）、evil-winrm（无校验和）、`@anthropic-ai/claude-code@2.1.333`（无 lock）。
- 运行期：插件从本地目录执行（CC-07），未见服务自己拉取模型或远程工具。
- 词表在仓内，NOTICE 称拷自 BaaRai `a716692`；四枚 blob 与该提交相同，见 REPORT 第 1 节。

### (f) CI 与发布

- `ci.yml`、`site.yml`、`release.yml`、`homebrew-cask.yml` 里的 `uses:` 都带提交 SHA 注释。
- 触发：push、pull_request、tag `v*`、`workflow_dispatch`、`workflow_run`（Release 成功后安装 cask）。没有 `pull_request_target`。
- `workflow_run` 作业权限是 `contents: read`，不检出 PR 头，只 `brew install` 已发布 cask。
- `ci.yml` 未写顶层 `permissions`。仓库默认 token 权限未读设置页：未核实。
- 密钥：`CODECOV_TOKEN`、`GITHUB_TOKEN`、`HOMEBREW_TAP_GITHUB_TOKEN` 来自 Actions secrets，清单里没有明文。
- 发布：`.goreleaser.yaml` 生成 sha256 `checksums.txt`，写入 Homebrew tap `SREsAreHumanToo/homebrew-tap`。cask 在 macOS 上执行 `xattr -dr com.apple.quarantine`。未见 gpg/cosign。goreleaser 动作参数是 `"~> v2"`，动作本身的 SHA 是钉死的，二进制版本不是。
- dependabot：gomod 每周，`eval/vulnapp` 每月，github-actions 每周。无 npm ecosystem 条目。

### (g) OSV 查询边界

- 覆盖了 `go.sum` 全部模块版本和两份 npm lock 的包版本。
- 未覆盖：apk、gem、未钉版本的全局 npm 包、镜像层、Python 哈希清单的逐包 OSV。
- 无命中只表示这次查询没有漏洞文档，不表示依赖无恶意。

### (h) 维护状态

- 上表中的 Go 模块在 2026 年仍有发布，`jsonschema` 的 `@latest` 停在 2026-06-29 香港时间的 v6.0.3，与本基准相同。
- mcp-go、x/crypto、x/net、go-mitmproxy 的 latest 新于本基准。是否应该升级不由本单决定；已知漏洞栏对当前钉死版本是 OSV 未命中。
- `DATA-DOG/go-sqlmock` 在主 `go.mod` 的 require 中，用途是测试，未见生产入口引用它来打开数据库。
