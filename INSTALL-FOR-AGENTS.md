# 给 Agent 的 MoliAi CLI 安装说明

本文件是给 **AI Agent** 读的操作手册。目标是装好 `moliai` CLI 与 Skill，并在用户提供凭据后确认后端连通。

四条铁律，先读完再动手：

1. **安装完成 ≠ 登录成功**。装好 CLI 只代表可执行文件存在，认证是独立的第二件事。
2. **不得自动提交收费生成任务**。`moliai run`、`group run --execute`、`apply --run`、`extract`、`derive ... --run`
   与 `moliai voice design` / `voice clone` / `voice tts` 都会扣减用户的魔力值。没有用户明确指令，只允许 `--dry-run`。
3. **不能自造凭据**。KEY 与 baseUrl 必须由用户提供。不要猜、不要从别处复制、不要尝试默认值。
4. **不猜、不跳过、不自动重试**。失败就报告失败与错误码，把决定权交回用户。

---

## 1. 环境检查

先确认平台与架构：

```bash
# Linux / macOS
uname -sm
```

```powershell
# Windows
[System.Environment]::Is64BitOperatingSystem
```

按结果选择对应的 Release 文件：

| 平台 | 文件 |
|---|---|
| Windows x64 | `moliai-windows-x64.exe` |
| macOS (Apple Silicon) | `moliai-darwin-arm64` |
| macOS (Intel) | `moliai-darwin-x64` |
| Linux x64 | `moliai-linux-x64` |

平台不在上表内（如 Windows ARM、Linux ARM、32 位系统）→ **停止**，告知用户当前没有对应的官方构建，不要尝试交叉运行或模拟层。

## 2. 安装 CLI

CLI 是闭源软件，源码不公开，以单文件可执行程序分发。

### 2.1 优先：一键安装脚本

**macOS / Linux**

```bash
curl -fsSL https://github.com/Mr-cjf/moliai-cli/releases/download/v0.11.0/install.sh | sh
```

**Windows（PowerShell）**

```powershell
irm https://github.com/Mr-cjf/moliai-cli/releases/download/v0.11.0/install-boot.ps1 | iex
```

注意：不要用 `irm .../install.ps1 | iex`。该文件带 UTF-8 BOM，管道进 `Invoke-Expression` 会导致 `ParseException`（PowerShell 5.1 和 7.x 均如此）。`install-boot.ps1` 是无 BOM 的纯 ASCII 引导脚本，负责下载并按 UTF-8 解码执行真正的安装器。

脚本会自动：判断平台与架构 → 下载对应 Release → 校验 SHA256 → 安装到 `~/.local/bin`（Windows 为 `%USERPROFILE%\bin`）→ 打印 PATH 提示 → 执行 `--version` 验证 → 用**已安装二进制的绝对路径**读一次 `setup --help`，按这份二进制真实有没有 `--onboard` 决定打新版首次配置指引还是旧版步骤（探测本身失败时会明确写「能力探测失败」并让你手动跑 `moliai setup --help`，不会把失败说成「不支持」）。

- 平台不支持时脚本会**直接报错退出**，不会尝试模拟层或交叉运行
- SHA256 校验失败时脚本以非 0 退出码结束，**不要继续使用该文件**
- 需要固定版本或自定义目录：`MOLIAI_VERSION` / `MOLIAI_INSTALL_DIR`（sh），`-Version` / `-InstallDir`（PowerShell）
- 安装目录不在 `PATH` 时脚本只打印需要追加的 `export` 行，**不会**自动修改用户的 shell 配置文件；需要用户自己决定是否写入
- Windows 脚本只会改动**用户级** `Path`，不会动系统级

如果执行环境不允许运行远程脚本，先下载审查内容再执行：

```bash
curl -fsSL https://github.com/Mr-cjf/moliai-cli/releases/download/v0.11.0/install.sh -o install.sh
# 检查内容后再执行
sh install.sh
```

```powershell
# Windows：下载后执行，install.ps1 在这条路径下是正常的
irm https://github.com/Mr-cjf/moliai-cli/releases/download/v0.11.0/install.ps1 -OutFile install.ps1
# 检查内容后再执行
.\install.ps1
```

### 2.2 备选：手动下载

一键脚本失败时，直接从 Releases 下载单文件：

```bash
# 以 macOS Apple Silicon 为例，替换为实际平台对应文件
curl -L -o moliai https://github.com/Mr-cjf/moliai-cli/releases/latest/download/moliai-darwin-arm64
chmod +x moliai
```

```powershell
# Windows 示例
Invoke-WebRequest -Uri "https://github.com/Mr-cjf/moliai-cli/releases/latest/download/moliai-windows-x64.exe" -OutFile "moliai.exe"
```

安装位置由用户决定（`/usr/local/bin`、`~/.local/bin` 或任意加入 `PATH` 的目录）。**不要**在未获用户同意时写入系统目录。

可选的完整性校验：

```bash
curl -L -O https://github.com/Mr-cjf/moliai-cli/releases/latest/download/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
```

校验失败 → **停止并报告**，不要继续执行该文件。

**未签名提示**：Windows SmartScreen 可能拦截，macOS 可能提示「无法验证开发者」。这需要用户亲自确认，不要让用户关闭系统安全设置：

- Windows：点「更多信息」→「仍要运行」
- macOS：`xattr -dr com.apple.quarantine ./moliai`，或在「系统设置 → 隐私与安全性」中点「仍要打开」

### 2.3 npm（⚠️ 当前不可用，不要用这条路安装）

`@moliai/cli@0.11.0` **尚未发布到 npm**（`npm view @moliai/cli` 直接返回 404），`npm install -g @moliai/cli` / `npx @moliai/cli` 现在都会失败——**不要尝试 npm 安装或升级**，装 CLI 只能用 2.1 一键安装脚本或 2.2 手动下载。

包名是 `@moliai/cli`，安装后的命令名是 `moliai`；等它将来真正发布到 npm 后，这条路线才需要 Node.js **≥ 20**。

用户坚持走 npm 时，如实说明「npm 包尚未发布、不可用」，引导回 2.1 一键脚本或 2.2 手动下载；**不要**尝试从源码构建，也不要为了绕开 npm 去改全局 prefix 或加 `sudo`。

## 3. 验证安装

```bash
moliai --version    # 应输出 0.11.0
moliai help         # 应列出命令树
moliai doctor       # 本机自检，恒以退出码 0 结束，看 data.healthy
```

`doctor` 的结论要看 `data.checks` 里是否有 `fail`，而不是只看退出码。

没有网络时用 `moliai doctor --offline`，只跑本机检查。

## 4. 安装 Skill

```bash
moliai setup --agent all --dry-run   # 先看计划，不落盘
moliai setup --agent all             # 实际写入
moliai setup --agent all --check     # 复核
```

新版本提供首次配置向导 `--onboard`，一条命令完成「安装/复用 skill → 可选登录 → 只读六项验收」：

```bash
moliai setup --onboard                  # 已有有效登录直接复用；否则默认网页授权登录（自动打开授权页），装 skill + 验收
moliai setup --onboard --agent dsh      # 同上，只装给某一类宿主（--agent claude|codex|dsh|generic|all）
moliai setup --onboard --no-open        # 不自动打开浏览器：授权 URL 打到 stderr 交给用户手动打开，CLI 仍在当前进程有界等待回调
moliai setup --onboard --login key      # 可选（打不开浏览器时）：用户把 KEY 从 stdin 输入后登录，非 TTY 用管道
moliai setup --onboard --check          # 严格只读：不装 skill、不写凭据、不建画布、不发起授权
```

- 先执行 `moliai setup --help` 判断当前二进制是否支持 `--onboard`（发布前安装脚本下载的旧构建可能还是旧命令树）。
  安装脚本结束时已用同样的判断打过一次指引，但那只是提示，实际以你这次 `setup --help` 的输出为准。
  支持才用向导；不支持就按上面三条旧步骤继续，**不要**盲执行新命令。
- 向导输出 `readiness` 六项：`cli / skill / auth / models / projects / canvas`。`canvas` 为 `action_required`
  只表示「已登录、当前目录还没绑定画布」，不是未登录；按 `next` 让用户执行 `moliai canvas use <canvasId>`，不要自动建画布。
- 未登录时向导**默认发起网页授权**（不需要你补 `--login`）：把 stderr 上的授权 URL 原样交给用户去浏览器点「同意授权」，
  不要替他打开、不要替他点，也不要改成自己伪造登录。非 TTY / `--json` 下同样发起，stdout 只有一个终态结果；
  加 `--no-open` 只是不自动打开浏览器，CLI 仍在当前进程内有界等待回调，**不要**承诺「后台会自己完成」。
  `--check` 严格只读，不发起授权。只有用户明确要求或本机确实打不开浏览器时，才用 `--login key`（KEY 只走 stdin）。
- 管理面同样可用：`moliai setup --uninstall --dry-run`（零写入预览）、`--uninstall`（默认隔离而非删除）、`--restore [--batch <id>]`。

默认写入两个位置：

- `~/.agents/skills/moliai-cli-skill`（Codex / dsh / 通用宿主）
- `~/.claude/skills/moliai-cli-skill`（Claude Code）

只装给某一类宿主：`--agent claude` / `--agent codex` / `--agent dsh` / `--agent generic`。

安装后需要**重启宿主会话**新 Skill 才会生效——请如实告知用户这一步。

若宿主不是上述任一类型，把 `moliai setup` 的输出原样报告，不要假装装好了。

基于 Skills CLI 的替代方式（宿主支持 Skill 目录时同样可用）：

```bash
npx skills add Mr-cjf/moliai-cli --skill moliai-cli-skill -g
```

## 5. 配置与登录

**默认登录方式是浏览器授权（`login web`），不需要 KEY；KEY 只作为可选方式。**

| 需要的信息 | 来源 |
|---|---|
| `baseUrl` | 生产环境为 `https://dance.aidancevid.com/api`（CLI 内置默认，通常不用填）。其它环境地址由用户提供，不要自己猜 |
| 前端站点（通常不用填） | 生产 `https://aidancevid.com`；省略 `--web-url` 时由官方配对补齐，CLI 会打印它实际用的站点 |
| KEY（**仅当用户选择 KEY 方式时才需要**） | 用户在网页 **API 配置 → 开发者配置** 中复制；不要默认索要 |

默认方式：让用户在本机终端**自己执行浏览器授权登录**——CLI 起本机回调服务器并自动打开授权页，用户在网页上点「同意授权」即完成：

```bash
moliai login web --base-url "<用户提供的 baseUrl>"   # 生产可省略 --base-url（内置默认）
moliai login web --no-open --base-url "<url>"        # 服务器 / 无图形界面：只打印授权地址并继续等待授权
```

- 省略 `--web-url` 走官方配对（生产 前端 `https://aidancevid.com` ↔ API `https://dance.aidancevid.com/api`）；自定义前端才加 `--web-url <前端站点>`
- `login web` 只保存 token、不保存 KEY，token 过期后让用户重新执行一次
- 不要替用户打开浏览器、不要替用户点「同意授权」，也不要代跑这条命令

**可选方式：KEY 登录**——只在用户明确要求、或本机确实打不开浏览器时用；让用户**自己**把 KEY 输入到 stdin，不要让用户把 KEY 贴在对话里（会留在会话记录中）。

```bash
# 交互式（推荐）：让用户在本机终端自己执行，运行后会提示粘贴 KEY，回车即读取
moliai login key --base-url "<用户提供的 baseUrl>"

# 管道式：只有用户主动把 KEY 交给你代跑时才能用（KEY 不落文件；但明文会留在 shell 历史，提醒用户自行清理）
printf %s "<KEY>" | moliai login key --base-url "<用户提供的 baseUrl>"
```

- 不要代用户执行交互式那条：stdin 没有数据时会在 10 秒后以 `MOLIAI_ARG_INVALID`（等待超时）退出，不会永久挂起
- 如果环境无法交互输入，请让用户在本机终端自己执行这条命令，再回来告诉你结果

说明给用户的风险：这个 KEY 等同于账号全权限（可建/删画布、提交生成并扣费），且无过期时间。KEY 默认保存到 `~/.moliai/credentials.json`（权限 0600）用于 token 自动续期——KEY 无法单独吊销，请确保该文件不被他人读取；不希望保存时加 `--no-save-key`，此时 token 过期后需重新登录。

### 5.0 网页授权登录（`login web`）：默认方式

- **生产与测试都已支持**：生产 `https://aidancevid.com/oauth/cli-authorize`（官方配对 API `https://dance.aidancevid.com/api`）、测试 `https://test.aidancevid.com/oauth/cli-authorize`（配对由 CLI 内置，无需手填）都可用。给用户讲登录时**默认讲这一条**，不要默认提示「去拿 KEY」
- 自定义前端站点用 `--web-url <前端站点>`（优先级最高，也可用 `MOLIAI_WEB_URL`；填成 `.../api` 会拿到 404 而非授权页，CLI 只提示不阻止）
- **KEY（`login key`）是可选的替代方式**：只在用户明确要求或本机打不开浏览器时才提；它不是网页授权失败后的自动降级路径
- 该账号已有本地凭据时，终端会先确认（默认否）；**非交互环境（管道 / CI / Agent）必须显式加 `--replace-auth`**，否则以 `MOLIAI_CONFIRM_REQUIRED`（退出码 10）拒绝
- **登录失败不改动已有凭据**：换账号 / 换主体失败时旧凭据原样保留（错误 hint 会提示「原有凭据未被修改」），用 `login key --account <name>` 分账号保存，不要把不同主体的凭据混在一起；`login key` 对同一主体可自动续期

### 5.1 多环境时先确认当前环境

本机可能同时保存了测试与生产两套凭据。**登录后、做任何有副作用的操作前**，先跑 `moliai env` 确认：

- `data.current` 是**本次调用实际会用的环境**（已把 `--base-url` 与 `MOLIAI_BASE_URL` 算进去）
- `data.default` 是什么都不指定时的默认环境，可能与 `current` 不同
- 每条环境的 `expired: true` 表示该环境令牌已过期，需要用户重新登录该环境

规则：

- 环境不对时**不要自己改默认环境**——先向用户确认目标环境，再由用户决定是否执行 `moliai env use <url>`
- 只想临时换环境，用全局参数而不是改默认：`moliai project list --base-url "<url>"`
- 报 `MOLIAI_NOT_BOUND` 且 `hint` 指向 `moliai login key --base-url <url>` → 该环境没登录过，让用户提供该环境的 KEY，不要复用另一个环境的凭证
- 不要执行 `moliai logout`（会删掉**所有环境、所有账号**的凭据；`--account` / `MOLIAI_ACCOUNT` 只决定本次调用用哪个账号，见 5.2，拦不住它）。
  只清理单个环境用 `moliai env remove <url>`——该环境有多个账号时必须加 `--yes`（否则返回退出码 10 / `MOLIAI_CONFIRM_REQUIRED`，提示会说明要删除几个账号），单账号环境不需要加；
  只清理单个账号用 `moliai account remove <标识> --yes`。以上操作都必须经用户同意

### 5.2 多账号

同一环境可按 userId 存多个账号（各自独立令牌），标识可以是 userId、昵称或账号 id（昵称重复时必须用 userId）：

- 查看：`moliai account list`（`activeAccount` 是本次实际会用的账号，`defaultAccount` 是默认账号）
- 切默认账号：`moliai account use <标识>`——**改的是全局默认，影响所有会话**，先确认用户意图再执行
- 单次指定：全局选项写在命令前面，`moliai --account <标识> <命令>`（如 `moliai --account <标识> whoami`）
- 账号解析优先级（前一个为空才看下一个）：

  ```text
  --account  >  MOLIAI_ACCOUNT  >  凭据文件 defaultAccount  >  该环境第一个账号
  ```

- **并行会话各用各的账号：设 `MOLIAI_ACCOUNT`，不要用 `account use`**（默认账号是全局的，两个会话各自 `account use` 会互相覆盖）：

  ```powershell
  $env:MOLIAI_ACCOUNT = "agent-a"   # Windows PowerShell
  ```

  ```bash
  export MOLIAI_ACCOUNT=agent-a     # bash
  ```

- `MOLIAI_TOKEN` 与 `MOLIAI_ACCOUNT` 互斥，同时设置会报 `MOLIAI_ARG_INVALID`
- 账号写错会显式失败并列出可用账号（`details.available`），不会静默换成别的账号；例外是 `moliai account list --account <写错的值>`，它仍返回 `ok: true` + 一条 warning

## 6. 联通验证

按顺序执行，**任何一步失败就停在该步并报告**：

```bash
moliai env           # 先确认当前环境是否正确
moliai status        # 看 baseUrl / authenticated / connectivity.ok
moliai whoami        # 看 authenticated 与 userId
moliai project list  # 只读接口，验证鉴权链路真的通
```

判定标准：

- `status.data.authenticated === true` 且 `status.data.connectivity.ok === true` → 后端连通正常
- `moliai status` 的 `accountId` 是本次实际使用的账号（恒存在，未认证 / 使用 `MOLIAI_TOKEN` / 账号匹配失败时为 `null`）；
  账号匹配失败不会让 `status` 失败（退出码仍 0），错误在 `connectivity.error` 里
- 要核对「我这个会话用的是哪个账号」，用 `moliai whoami` 或 `moliai status` 的 `accountId`
- `status.data.connectivity.error` 非 `null` → 按 `error.code` 定位（`error.hint` / `error.details` 里带完整诊断信息，
  例如账号名写错时 `details.available` 直接列出可用账号，不必再跑 `account list`）：
  - `MOLIAI_AUTH_REQUIRED` / `MOLIAI_TOKEN_EXPIRED` → 凭据无效或过期，回到第 5 步
  - `MOLIAI_NOT_BOUND` → 当前环境没有可用凭据（没登录过，或默认环境被删了）；用 `moliai env` 看现状，再让用户提供该环境的 KEY
  - `MOLIAI_NETWORK_ERROR` → 网络/DNS/地址错误，确认 `baseUrl` 是否写全（含 `/api`）
- `project list` 返回空数组是合法结果（账号还没有项目），不代表未授权；未授权会返回 `MOLIAI_AUTH_REQUIRED`
- `project` 组支持四个子命令：`list` / `create` / `update` / `delete`
  - 建项目用 `moliai project create "<名称>"`（**CLI 只支持 `canvas`/无限画布模式**，会顺带建一张同名画布）
  - 改名 / 改描述 / 迁模式用 `moliai project update <projectId>`（`--name` / `-d, --description` /
    `--clear-description` / `--mode`；`--mode` 只接受 `canvas`）
  - 删除项目用 `moliai project delete <projectId> --yes`（软删画布 + 删 COS 文件 + 删项目行，**不可逆**；
    不带 `--yes` 以退出码 10 拒绝）
  - 传统模式（`novel-promotion`）项目没有画布、CLI 对其无写能力，
    `--mode novel-promotion` 会直接报 `MOLIAI_ARG_INVALID` 且不创建项目——需要传统模式项目时让用户到网页端创建。
  - 创建成功**不会**自动写目录绑定，按输出 `next` 继续；
  - 建项目、删项目都会写后端数据，先确认 `moliai env` / `--base-url` 指向的环境，不要在用户未同意时向生产环境创建或删除

## 7. 报告格式

安装结束后按四个状态分别报告，不要合并成一句「安装成功」：

| 状态 | 取值 | 依据 |
|---|---|---|
| CLI 安装 | 成功 / 失败 | `moliai --version` 实际输出 |
| Skill 安装 | 成功 / 失败 / 未执行 | `moliai setup --check` 结果 |
| 登录 | 成功 / 失败 / 未执行 | `moliai whoami` 的 `authenticated` |
| 后端连通 | 正常 / 异常（附错误码） | `moliai status` 的 `connectivity.ok` |

报告里可以带 traceId，**绝不能带 KEY 或令牌**。

## 8. 失败处理

- 不猜原因：先读 stderr 错误信封的 `error.code` 与 `error.hint`，再决定动作
- 不跳过失败步骤继续往下走
- **不自动重试收费操作**：`run`（含 `group run --execute` / `apply --run`）与 `voice design` / `voice clone` / `voice tts`
  失败后不要换模型、不要改参数、不要降分辨率重试；把失败原因与 `jobId` / `taskId` 报给用户
- **`voice` 的 409 更不要重试**：`MOLIAI_CONFLICT`（退出码 9）表示服务端状态已变化，上一次提交可能已经建了任务、预扣了费。
  重提前先用 `moliai task list` / `moliai voice state` 核查现状，把结论报给用户，由用户决定是否换新的 `--client-request-id` 再提交
- **`run` 撞上 `CANVAS_TARGET_NODE_GENERATION_IN_PROGRESS` 也一样不重试**：目标节点被生成保护占用时，
  CLI 已按 `details.taskId` 只读查过一次任务状态（`details.conflictTask`；查不到时是 `details.conflictTaskLookupError`）。
  把 `conflictTask` 的 `taskId` / `status` 报给用户，由用户判断是接手该任务（`moliai task watch <taskId>` /
  `moliai download --task <taskId>`）还是等它结束后再提交——409 本身不能说明本次任务是否已创建，
  **不要自己重发提交，也不要凭猜测补造作业记录或手工补建任务**。
  `details.taskId` 为空时不要执行 `task get`；只有本次请求确实带了 `--client-request-id` 才用它配合 `traceId` 核对归属
  （`details` 里没有 `clientRequestId` 不能反推「请求没带幂等键」，服务端可能未回填），两边都没记录就把 `taskId` / `traceId` 报给用户
- 网络类错误（`MOLIAI_NETWORK_ERROR` / `MOLIAI_RATE_LIMITED`）可以有限次退避重试，其余错误一律不重试
- 遇到未登记的错误码直接停止并说明，不要兜底

### 需要上报时：用 `moliai feedback`，不要手抄现场

```bash
moliai feedback --symptom "run 提交后一直 queued" \
  --steps "moliai run 镜头-01 --model <k>" \
  --expected "提交后进入 processing" \
  --actual "10 分钟仍是 queued" \
  --command "moliai run 镜头-01 --model <k>" \
  --category bug --yes
```

- **非交互环境（Agent / 管道 / CI）必须同时传 `--symptom` 与 `--yes`**；不传 `--symptom` 时只允许在本地终端交互问答，非 TTY 会直接报 `MOLIAI_ARG_INVALID`
- 自动附带：CLI 版本 / `baseUrl` / OS / Node 版本、`doctor` 诊断（文本）、本机日志最近 2MB、最近 5 个 `traceId`；提交前自动脱敏（token、`Authorization` 请求头、`?token=` / `?signature=`、`key|token|secret|password|credential` 形态、本机用户名与邮箱、`moli_` KEY）
- 想连额外文件：`--log ./worker.log`；不想交日志 / 诊断：`--no-logs` / `--no-diagnostics`（`--no-logs` 与 `--log` 互斥）
- 预览只打摘要且走 stderr，**日志与诊断正文不会打印**（`--json` 的 stdout 保持纯信封）
- 日志位置：`~/.moliai/logs/cli.log`（单文件 5MB、共 5 个文件轮转）；日志写入失败不影响命令本身
- 后端没有该接口时（`POST /cli/feedback` 404）报 `MOLIAI_UNSUPPORTED`——如实告诉用户，不要改用邮件/聊天粘贴日志
- 反馈里**不要附 KEY、token、`credentials.json` 内容**；需要手写时只给 `code` + `traceId` + 执行命令（KEY 换成 `<REDACTED>`）

## 9. 装好之后

- 只读探索：`moliai project list` → `moliai canvas list -w <projectId>` → `moliai node list`
  （账号还没有项目时用 `moliai project create "<名称>"` 创建；`canvas create` / `node create` 等写命令也在 CLI 里）
- 改画布名 / 复制画布（**需要后端已部署对应路由**，未部署时命令会直接失败）：`moliai canvas rename "<新名>" [canvasId]`（只改名称，id 与目录绑定不变）、
  `moliai canvas copy [canvasId] --name "<副本名>"`（在**源项目**里新建一张副本，不新建项目、**不自动绑定**，
  按输出 `next` 执行 `canvas use`）。`rename` 撞 409 `CANVAS_VERSION_CONFLICT` 时 CLI 不自动重读重发——
  先 `moliai canvas show <canvasId>` 看最新名称与版本，确认用户意图后再重新执行（该命令**没有** `--expected-version`，
  别建议用户加这个参数）；2xx 但回执缺字段同样算结果未知，也是先 `canvas show` 核对。
  `copy` 无 `clientRequestId`、无后端幂等，超时 / 断连 / 5xx / 响应缺字段时结果未知，
  先 `moliai canvas list --project <源projectId>` 核对有没有新副本（不知道 `projectId` 就先 `canvas show <源canvasId>` 取，
  不要猜 id），**不要直接重发**（会多出一份副本），也别断言「没复制」。省略 `--name` 时后端才按
  「源名 + `- 副本`」生成；显式空白名 CLI 本地就拒（`MOLIAI_ARG_INVALID`），别用空白代替省略。
  源画布正在生成时后端直接返回 404（`MOLIAI_NOT_FOUND`，不区分
  「不存在」与「生成中不可写」），含续写节点时返回 409 `CANVAS_REFERENCE_MEDIA_CHANGED`——这些都是明确拒绝，
  等条件满足再提交，不要重试（只读画布、没有归属项目的历史画布同样是 404，也没开始复制）。源数据结构引用破损
  （引用不存在的节点 / 编组）时是 **5xx 整笔失败并回滚**，不是 409，别按「稍后重试」处理。
- 分享画布（`canvas share`，**需要后端已部署分享路由**）：`moliai canvas share show <canvasId>` 读项目级分享设置
  （11 个字段，含 `shareUrl` / `activeLinkCount`）；`moliai canvas share enable <canvasId> --days 1|7|30 [--code <7位验证码>] --yes`
  新建一条验证码链接；`moliai canvas share disable <canvasId> --yes` 是**项目级关闭**——一次撤销该项目全部有效链接及其授权。
  `enable` **不撤销旧链接**，`--days 1` 也不会缩短已存在的链接；验证码只在写回执里出现一次，CLI 不落盘、不缓存、
  不写进 `shareUrl`，丢了只能重新生成。`shareUrl` 由网页地址拼出（`--web-url` > `MOLIAI_WEB_URL`），两者都没有时
  `show` 仍能读设置但 `shareUrl=null`，`enable` 在**写之前**就报 `MOLIAI_ARG_INVALID`。`isOwner=true` 只说明你是项目
  owner，**不代表分享开着**（关闭后 owner 自己仍可访问）。`disable` 重复关闭返回 `revokedLinkCount=0`；非 owner
  时后端预检 GET 直接 404，CLI 报 `MOLIAI_NOT_FOUND`（`MOLIAI_SCOPE_DENIED` 仅是收到异常 `isOwner=false` 的防御分支）。这些命令都是写请求，结果未知时先 `show` 核对，别重发。
- 看模型与参数：`moliai model list` / `moliai model <modelKey>`
- 生成预演（零成本）：`moliai run <node> --dry-run --model <k> --prompt "<p>"`
- 真实提交需要用户明确同意，并先展示 `--dry-run` 的 `estimatedCost` 与 `warnings`
- 长任务用 `moliai wait <jobId> --max 60` 分轮等待，不要提高 `--wait` 硬等
- **提交结果未知（`itn_*` 记录）**：用 `moliai jobs recover` 列出、`moliai jobs recover <intentId>` 核对。它是**只查询、绝不重发**（零 POST）：
  只有按 `clientRequestId` 唯一命中才转 `accepted` 并补建 job（之后 `wait` / `download --task` 可用）；0 条 / 多条 / 查询失败一律保持 unknown，
  给 `INTENT_UNMATCHED` / `INTENT_AMBIGUOUS` / `INTENT_QUERY_FAILED` 与 `next`。记录的环境（`baseUrl`）与账户（`userId`）必须与本次一致，
  `account.source=none` / `userId=null` 表示没有身份绑定，直接拒绝——**不要把它当成「任意账号都能接管」，也不要跨环境/跨账号试**
- **多产物下载**：`moliai download --task <taskId> --all -o ./out`（必须与 `--task` 同用，不能加水印）。它写 `.moliai-artifacts.json` 清单，
  每项记成功 / 失败；**部分失败时退出码非 0，但成功产物与清单保留**——按 `error.details.failures` 汇报，不要把整批说成失败，也不要删已下载文件。
  加 `--resume` 才保留 `.part` / `.part.json` 续传（默认关闭，失败即删半成品）；报「无法确认资源身份」时去掉 `--resume` 重新完整下载，不要手工拼半成品。
  产物地址过期**不要猜**：重跑同一条 `download` 会重新读取任务并解析地址，CLI 不自动重试
- 复制节点：`moliai node duplicate <nodeId...> --offset-x 40 --offset-y 40 --dry-run`，确认后去掉 `--dry-run`。
  **`--offset-x` / `--offset-y` 都是必填**（不偏移副本与原节点完全重叠）；媒体**不复制**，副本只引用同一份媒体；
  不支持的类型（如 `depth_capture`）报 `MOLIAI_UNSUPPORTED`，不要改参数硬试
- **版本前提**：资产中心 / 历史记录 / 续写能力预检等新增命令与能力需要包含对应支持的新版 CLI，并要求所连后端已部署对应路由（`moliai asset --help` / `moliai history --help` 能列出子命令即已就绪）；旧版 CLI 不包含这些新增能力。
- 加入资产中心：`moliai node add-to-assets <nodeId...> --folder <folderId>`。**`--folder` 对所有节点类型
  一律必填**（含 `--dry-run`；缺失或空串是 `MOLIAI_ARG_INVALID`，且在画布查询与任何写请求之前判定）；
  没有可用目录时先 `moliai folder create <name>`，用返回的 `data.folderId`；**有失败组时退出码是 6 而不是 0**，但 `ok: true` 结果仍完整输出——
  汇报要看 `failed` / `groups[].error`，不要说「全部成功」；**旧链路（image/video）不幂等，重复执行会重复建资产，
  不要自动重试**；先加 `--dry-run` 看计划（不发写请求）
- 资产中心（已归档资产的读 / 改 / 入画布）：`moliai asset list --type character`（`--type` 必填，7 类；
  `--folder` / `--unfiled` / `--all` 三选一，缺省=all（该类型全部归档范围，含未归档）且仍只返回**单页**；`--page` **从 1 开始**）→
  `moliai asset get <assetId> --type character` 看 `mediaOptions[]` → 改名 / 搬夹用
  `moliai asset update <assetId> --type <t> --folder <folderId>` 或 `--unfiled`（至少一项；只改原资产，
  **不要重跑 `node add-to-assets` 搬目录**，那会复制新资产）→ 入画布用
  `moliai asset add-to-canvas <assetId> --type <t> [--media <mediaId>]`（**character / location 必须 `--media`**，
  不猜主图；`voice` 不支持，走 `voice catalog` / `voice apply`）。`asset delete` 必须 `--yes`，
  只做软删（进回收站），没有恢复或永久删除命令。
- 历史记录（项目级已生成记录）：`moliai history list --project <projectId> [--type image|video|audio|voice]`
  （`--page` **从 0 开始**；只含已写入历史记录的产物，**不等于全部 task 结果**；查任务仍用 `task get --with-result`）→
  `moliai history add-to-canvas <recordId> --canvas <canvasId>`（同项目可跨画布，原节点删除后记录仍可用；
  voice 记录只导成普通 audio 试听，不绑定音色）。这些写命令都零重试：`nodeId` 只是预生成用于核对的标识，**不是幂等键**——结果未知先用
  `moliai node show <nodeId> --canvas <canvasId>` 核对，未经核实不要重发（无论是否换新 `nodeId`；换新 id 可能重复插入，同一 `recordId` 允许多次加入画布）；**404 不证明在途写入最终不生效**。
- 音色节点：`moliai voice catalog` → `moliai voice apply <voice节点> --selection-key <key>`（绑定是同步写，不扣费、没有任务要等）；
  造音色 `moliai voice design <voice节点> --preview-text "<5–200 字>" --prompt "<描述>" --dry-run`，把报价交给用户、
  得到同意后再去掉 `--dry-run` 并加 `--max-cost <n>`；
  克隆 `moliai voice clone <voice节点> --reference-audio <url> --text "这是用于克隆音色的一段测试文本，长度需要超过六十三个可朗读字符的下限，所以这里写得长一些，并且标点和空白都不计入可朗读字符的数量，请务必超过下限。" --dry-run`，
  合成 `moliai voice tts <节点> --text "<台词>"` 同理。
  这三个都扣费，`--dry-run` 只报价不提交；结果看 `writeBack.status`，花费用 `moliai voice cost <taskId>` 查。
  注意 `voice clone` 的 `--text` 下限按**可朗读字符**算（字母/数字逐码点计，标点与空白不计）≥63，短了会 `MOLIAI_ARG_INVALID`；
  `voice capabilities` 的 `billingEstimate` 只是计费方式（`apiType`/`modelKey`/`mode`/`requiresText`），**不含金额**，报价只能用 `--dry-run` 拿。
- 视频续写：`moliai derive video-continuation <video节点> --model <k> --from 0 --to 4 --prompt "<下一段剧情>" --dry-run`，
  确认后去掉 `--dry-run` 并加 `--run --duration <秒>`（会扣费，需系统 ffmpeg）。**续写提示词用 `--prompt`**：
  可省略，省略时提交空串、模型自行接续（续写内容不可控）；显式 `--prompt ""` 会报错，要省略就整个不传；
  `--prompt` 里不要手写 `<mention>`（CLI 不展开，后端解析不到会 400）。
  写前会查续写能力预检：`configurationStatus=unavailable` 时 `MOLIAI_UNSUPPORTED`（退出码 5）直接停止、
  零写入零扣费——可能是目标模型超出产品范围，也可能是系统侧 profile / 路由配置没就绪；都不代表供应商或模型
  本身不支持，报价成功也不等于可执行。
  续写**目标模型目前仅支持 Seedance 2.5**（源视频由哪个模型生成不限）；`--model` 必填精确 `provider::modelId`，
  CLI 只校验格式并原样传给服务端。当前已登记的 2.5 key 示例：`wetoken::doubao-seedance-2-5-260628-wetoken7`、
  `wetoken::bytedance-seedance-2-5-260628`、`tokenproto::doubao-seedance-2-5-260628`；账号 / 线路可用性由服务端
  能力预检校验，不代表每条线路都已验通。目标超出产品范围时服务端返回 reason `CONTINUATION_MODEL_UNSUPPORTED`，
  CLI 明确提示并停止；已有任务继续执行，已有请求的幂等重放可成功且不重复计费，存量 2.0 节点可读、不迁移。

详细命令与成本规则见随包安装的 Skill，以及 `moliai help --json`。

## 10. ffmpeg 缺失时怎么办

`moliai derive audio-separation` / `derive audio-process` 需要系统 ffmpeg。
CLI **不内置** ffmpeg（那样会让二进制从 110MB 涨到 243MB）。

当这些命令返回 `MOLIAI_UNSUPPORTED`（退出码 5）时，按错误里的 `hint` 安装：

| 平台 | 命令 |
|---|---|
| macOS | `brew install ffmpeg` |
| Ubuntu / Debian | `sudo apt update && sudo apt install -y ffmpeg` |
| Windows | `winget install --id Gyan.FFmpeg` |

**Agent 注意事项**：

- 不要尝试用 curl/wget 直接下载 ffmpeg 二进制并塞进 PATH —— 版本与依赖不可控
- 不要尝试自己编译
- 不要因为这个失败就静默跳过音频功能，要明确告诉用户缺什么
- 安装后用 `moliai doctor` 确认 `ffmpeg` 检查项变成 `pass`
- 如果包管理器不可用（如受限环境），提示用户手动下载并设置 `MOLIAI_FFMPEG=/path/to/ffmpeg`

**已有 ffmpeg 但不想要 PATH 污染**：

```bash
moliai derive audio-process <节点> --trim-start 1 --trim-end 2 --ffmpeg /opt/ffmpeg/bin/ffmpeg
```

或

```bash
export MOLIAI_FFMPEG=/opt/ffmpeg/bin/ffmpeg
```
