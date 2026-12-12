---
name: moliai-cli-skill
description: 通过 moliai CLI 调用 MoliAi 能力：命令速查、成本安全规则（run 前必须先 --dry-run 看 estimatedCost）、写操作预演前后对照（--dry-run --diff）、参数校验与 400 可选值处理、破坏性操作确认、批量任务汇总通知、长任务轮询与错误信封解析。
metadata:
  version: "0.11.0"
---

# MoliAi CLI Skill

> **版本说明**：frontmatter 的 version 跟随 CLI 包版本；`canvas share` 的 `disable` 与新增字段、`asset`、`history` 等命令/能力需要包含对应支持的新版 CLI，并要求所连后端已部署对应路由。旧版 CLI 不包含这些命令/能力，以 `moliai <命令> --help` 是否列出为准。

## 开始前

- `moliai status` 确认 `authenticated` 与 `baseUrl`；`moliai whoami` 确认身份。
- **多环境（测试/生产）时用 `moliai env` 确认当前环境**：`data.current` 是本次实际会用的环境（已含 `--base-url` / `MOLIAI_BASE_URL` 覆盖），`data.default` 是默认环境；两者可能不同。环境不对时先问用户，不要自己切。
- **未登录先走默认的浏览器授权登录**：让用户在本机终端执行 `moliai login web`（生产省略 `--web-url` 走官方配对：前端 `https://aidancevid.com` ↔ API `https://dance.aidancevid.com/api`）；CLI 会起本机回调服务器并自动打开授权页，用户点「同意授权」即完成。不要替用户打开浏览器、不要替用户点确认。
- 服务器/无图形环境加 `--no-open`（只禁「自动打开浏览器」，授权地址打到 stderr 交由用户手动打开，回调仍在**当前进程**内有界等待，**不是**只打印就退出，也不要承诺后台常驻回调）。`--web-url` 要填**前端站点**（如 `https://aidancevid.com`），填成 API 网关（`.../api`）时授权页只会 404 JSON——CLI 的 auth-target 校验会**明确拒绝**这种域名并提示改用官方 Web 站点，官方配对固定为前端 `aidancevid.com` ↔ API `dance.aidancevid.com/api`。
  **现状**：网页授权页生产 `aidancevid.com` 与测试 `test.aidancevid.com` 都已支持，默认就用 `login web`，**不要一上来就提示用户「用 KEY」**。KEY 只是可选方式（见下一条）：`moliai login key --base-url <url>` 只从 stdin 读 KEY（等同账号全权限，不要写进日志或 shell 历史），只有用户主动给出 KEY 时才用管道代跑 `printf %s "<KEY>" | moliai login key --base-url <url>`；交互式那条必须由用户在本机终端执行，裸跑且 stdin 无数据会在 10 秒后超时报错（不会永久挂起）。
  该账号已有本地凭据时终端会先确认（默认否，非交互环境必须加 `--replace-auth`，否则退出码 10）；**登录失败不改动已有凭据**（同一主体用 `login key` 续期，多账号用 `login key --account <name>` 分开保存）。
- 所有命令输出 JSON 信封：成功 `{ ok: true, command, data, warnings, traceId }`，失败 `{ ok: false, error: { code, message, hint, details }, traceId, traceIdSource }`。失败信息在 stderr。
- Windows 下 JSON 里的中文会被转义成 `\uXXXX`（纯 ASCII，保证 PowerShell 5.1 的 `ConvertFrom-Json` 可用；解析后自动还原）。要用 jq / PS7 / 直接读文件时设 `MOLIAI_JSON_NO_ESCAPE=1` 关闭转义；非法取值报 `MOLIAI_ARG_INVALID`（不会静默忽略）。
- 失败信封的 `traceId` 是**服务端** traceId（`traceIdSource: "server"`）；网络错误与纯本地错误为 `null` + `"local"`。stderr 另有一行可直接复制的 `错误 traceId: ...`。
- 汇报时带上 `traceId`（`null` 时说明是本地错误，不要编造）。

## 多环境

| 目的 | 命令 |
|---|---|
| 看有哪些环境 / 当前环境 | `moliai env` |
| 切默认环境（不重新登录） | `moliai env use <baseUrl>` |
| 删某环境凭据 | `moliai env remove <baseUrl>`（含该环境全部账号；多个账号时需 `--yes`，输出 `accounts` 为删除数量） |
| 单次调用临时换环境 | 任意命令加 `--base-url <url>` |

- 每个 `baseUrl` 一份独立令牌，登录新环境不覆盖旧环境
- `MOLIAI_NOT_BOUND` + hint 指向登录命令 = 该环境没登录过：先让用户执行 `moliai login web`（默认网页授权，官方配对补齐前端站点）；确认本机打不开浏览器再用 `moliai login key --base-url <url>` 的 KEY 方式，**不要**复用别的环境的凭据
- `moliai logout` 会删掉**所有环境、所有账号**（`--account` / `MOLIAI_ACCOUNT` 只影响本次调用用哪个账号，拦不住它）；只想清一个环境用 `moliai env remove <url>`（该环境有多个账号时加 `--yes`）、单个账号用 `moliai account remove <标识> --yes`，且需用户同意。**`logout` 只删 `credentials.json`**：`~/.moliai/jobs/`（作业记录）、`~/.moliai/pending/`、`~/.moliai/config.json` 与目录绑定都还在；要彻底清理须由用户手动删整个配置目录
- 全局 `--account` 对 `login` 保存的 `accountId` 无效：保存的 `accountId` 由新 token 的 `userId` 决定；只有 `login key --account <name>` 才影响账号命名

## 多账号 / 多会话并行

`env` 按 `baseUrl` 区分环境；`account` 是**同一 baseUrl 下**的多个账号（按 userId 索引，各自独立令牌）。一个环境可以存多个账号。

| 目的 | 命令 |
|---|---|
| 看该环境有哪些账号 / 本次用哪个 | `moliai account list`（`activeAccount` = 本次实际用的，`defaultAccount` = 默认的） |
| 切默认账号（不重新登录） | `moliai account use <userId\|昵称\|账号id>` |
| 单次调用换账号 | 任意命令加全局 `--account <标识>`，如 `moliai whoami --account <userId\|昵称\|账号id>` |
| 看本次用的账号 id | `moliai whoami` 的 `accountId` / `moliai status` 的 `accountId`（未认证或走 `MOLIAI_TOKEN` 时为 `null`） |

- **默认账号是全局的**：`account use` 写的是凭据文件里的 `defaultAccount`，所有会话共用。两个会话各自 `account use` 会互相覆盖，**后执行的赢**。
- **并行会话要隔离账号，用 `MOLIAI_ACCOUNT`，不要用 `account use`**：

  ```powershell
  $env:MOLIAI_ACCOUNT = "agent-a"     # Windows PowerShell
  ```

  ```bash
  export MOLIAI_ACCOUNT=agent-a       # bash
  ```

- 账号解析优先级（前一个为空才看下一个）：

  ```text
  --account  >  MOLIAI_ACCOUNT  >  凭据文件 defaultAccount  >  该环境第一个账号
  ```

- 指定的账号匹配不到时**直接失败**（`MOLIAI_ARG_INVALID`），`details.available` 列出可用账号，不会静默换成默认账号。唯一例外：`moliai account list --account <写错的值>` 仍返回 `ok: true`，只多一条 warning 给出可用账号（诊断命令不该因为参数写错就看不见列表）。
- `MOLIAI_TOKEN` 与 `MOLIAI_ACCOUNT` 互斥：同时设置报 `MOLIAI_ARG_INVALID`（直接给的令牌无法对应本地账号）。
- **凭据文件并发写是安全的**：读-改-写 + 原子替换，不会写坏另一个会话的写入，所以并行会话可以放心各写各的。

## 首次配置（`setup --onboard`）

新版本才有 `--onboard`：先跑 `moliai setup --help` 确认命令树里出现 `--onboard`，再使用；没有就退回
`moliai setup --agent all` + `moliai login web`（老二进制要显式给前端站点：`moliai login web --web-url https://aidancevid.com --base-url https://dance.aidancevid.com/api`）。

| 目的 | 命令 |
|---|---|
| 装 skill + 复用登录 + 六项验收（**默认网页授权**，会自动打开授权页） | `moliai setup --onboard` |
| 同上，只装给某一类宿主（`--agent claude\|codex\|dsh\|generic\|all`） | `moliai setup --onboard --agent dsh` |
| 不自动打开浏览器：授权 URL 打到 stderr 由用户手动打开，CLI 仍在当前进程有界等待回调 | `moliai setup --onboard --no-open` |
| 可选：KEY 登录（只在用户明确要求 / 打不开浏览器时；KEY 只走 stdin，别贴进对话） | `moliai setup --onboard --agent <宿主> --login key` |
| 自定义前端站点授权（省略 `--web-url` 走官方配对：前端 `https://aidancevid.com` ↔ API `https://dance.aidancevid.com/api`） | `moliai setup --onboard --login web --web-url <前端域名>` |
| 严格只读验收（不装 skill、不写凭据、不建画布、不发起授权） | `moliai setup --onboard --check` |
| 卸载预览 / 卸载 / 还原隔离批次 | `moliai setup --uninstall --dry-run` / `moliai setup --uninstall` / `moliai setup --restore` |

- 验收六项 `cli / skill / auth / models / projects / canvas`；`canvas=action_required` 是「已登录但当前目录未绑定画布」，
  按 `next` 执行 `moliai canvas use <canvasId>`，**不要**自动建画布。
- 登录语义：已有有效登录**直接复用**；没有则**默认发起网页授权**，不需要 `--login web`。非 TTY / `--json` 下同样发起，
  授权 URL 走 stderr、stdout 只留一个终态。`--no-open` 只禁自动打开，不改变等待行为（当前进程内有界等待回调）。
- 显式 `--login key` 仍可选：KEY 只从 stdin 读，非交互显式选它但没提供 KEY 时，在写任何文件前失败；`login web` 覆盖已有凭据用 `--replace-auth`，`setup --onboard` 用 `--yes`。
- 安装后要重启宿主会话新 skill 才生效；把 `setup` 的输出原样报告，不要假装装好了。

## 升级 CLI（`update`）

| 目的 | 命令 |
|---|---|
| 只查有没有新版本（不下载） | `moliai update --check` → `data.hasUpdate` |
| 看会做什么（不下载） | `moliai update --dry-run` → `data.actions` |
| 真更新（⚠️ 替换当前二进制） | `moliai update`（`setup --upgrade` 等价） |
| 同版本重装 | `moliai update --force` |
| 换镜像/私有 fork | `moliai update --repo <owner/repo>` 或 `moliai update config --repo <owner/repo>` 持久化 |
| 看当前生效仓库与来源 | `moliai update config --show`（`arg` / `env` / `config` / `default`） |

- **只有用户要求升级时才执行 `moliai update`**：它会替换正在使用的二进制，Windows 下 CLI 会直接退出（`replaced=false`，更新由 `.update.bat` 在后台完成）。汇报时要说明"CLI 将退出，更新在后台完成"，并提醒用户重新执行 `moliai --version` 确认。
- 仓库优先级：`--repo` > `MOLIAI_UPDATE_REPO` > 配置 `updateRepo` > 默认 `Mr-cjf/moliai-cli`。`github.com` 下载域名不通时用 `--repo` 指向镜像，**不要**改代码或跳过校验。
- `MOLIAI_UNSUPPORTED`（"当前不是单文件二进制安装"）= npm/源码安装，改用安装脚本按版本重装（`install.sh` / `install-boot.ps1`），不要试图继续自动更新；`@moliai/cli` 尚未发布到 npm，`npm i -g @moliai/cli@latest` 不可用。
- `MOLIAI_UNSUPPORTED`（"当前平台不支持自更新"）= 该平台无发布产物，改用安装脚本按版本重装。
- `MOLIAI_NETWORK_ERROR`（404 / 下载失败 / SHA256 不匹配）= 如实上报，不自动换源、不跳过校验；SHA256 不匹配时已删除临时文件。

## 命令速查

| 目的 | 命令 |
|---|---|
| 当前环境 / 已登录环境 | `moliai env` |
| 身份/连通性 | `moliai whoami`（`data.balance` 是真实余额，`quota` 只是本地占位） |
| 魔力值流水（只读零扣费） | `moliai billing transactions [--page <n>] [--page-size <n>] [--type <t>] [--from <d>] [--to <d>]`（`--page` **从 1**，与 `task list --page` 的 0 起不同）；**顶层 `currency` 是页级判定**，每行单位看 `amountUnit`：`CNY` 看 `cnyAmount`、`MAGIC` 看 `balanceDelta ?? amount`；充值行 `amount` 恒 0 |
| 项目 → 画布 | `moliai project list` → `moliai canvas list -w <projectId>`（等价写法 `--project <projectId>`）；没有项目时 `moliai project create "<名称>"`（**CLI 只支持 `canvas`/无限画布模式**，顺带建一张同名画布；传统模式 `novel-promotion` 项目没有画布、CLI 无法操作，会直接报错，请到网页端创建；不自动写目录绑定，按输出 `next` 继续）。`project list` 分页：`--limit` 每页 1..200（默认 20）、`--page` **从 1 开始**；信封带 `page`（1 起，回显实际传入页码）/ `count` / `total` / `hasMore`，**`hasMore=true` 就是还有下一页**，别把默认 20 条当成全部项目 |
| 绑定画布到当前目录 | `moliai canvas use <canvasId>` |
| 作品分享（项目级；需后端已部署分享路由） | `moliai canvas share show <canvasId>` 看 11 个字段（含 `shareUrl` / `activeLinkCount`）→ `enable --days 7 --yes`（新建验证码链接，**不撤旧链接**）→ `disable --yes`（**项目级**一次撤销全部有效链接及授权，重复关闭 `revokedLinkCount=0`）；验证码只在写回执出现一次，不落盘、不写 URL；`isOwner=true` 不代表分享开启 |
| 改画布名 / 复制画布（需后端已部署对应路由） | `moliai canvas rename "<新名>" [canvasId]`（只改名称，id 与绑定不变；409 `CANVAS_VERSION_CONFLICT` 不自动重试，先 `canvas show` 核对再重新执行）/ `moliai canvas copy [canvasId] --name "<副本名>"`（同项目内新建副本，**不自动绑定**，按输出 `next` 执行 `canvas use`；无幂等键，报错不等于没复制，先 `canvas list --project <源projectId>` 核对） |
| 看画布与节点 | `moliai canvas show` / `moliai node list --limit 200` |
| 画布体检（只读，零扣费） | `moliai diagnose` → 先看 `data.source`（`server` = 后端 Doctor 报告，`local` = 后端无该路由时的本地降级）；再按 `empty` / `failed` / `rerunnable` 查看问题，`--out report.json` 落盘 |
| 按条件筛节点 | `moliai node list --status completed --has-result` / `--group "<组名>"` / `--sort y --limit 20` |
| 查模型契约与能力 | `moliai model list` / `moliai model search <kw>` / `moliai model <modelKey>` / `moliai capabilities [--model <modelKey>]` |
| 建节点 | `moliai node create "<名>" -t image --x 0 --y 0`（`-t super_resolution` 必须加 `--super-resolution-type image\|video`） |
| 看节点完整字段 | `moliai node show <nodeId> [--connections]`（零裁剪；`node list` 是 12 字段精简视图，`content` / `modelParams` / `voiceState` 只在 `node show` 里有） |
| 复制节点 | `moliai node duplicate <nodeId...> --offset-x 40 --offset-y 40 --dry-run` → 去掉 `--dry-run`（**偏移必填**；媒体不复制只引用；不支持的类型报 `MOLIAI_UNSUPPORTED`） |
| 加入资产中心 | `moliai node add-to-assets <nodeId...> --folder <folderId>`（**`--folder` 一律必填**，所有类型含 `--dry-run`；**旧链路无幂等，重复执行会重复建资产**；有失败组退出码 6） |
| 资产中心：查资产 | `moliai asset list --type character`（`--type` 必填，7 类；`--folder`/`--unfiled`/`--all` 三选一，缺省=all 且仍**单页**；`--page` **从 1**）/ `moliai asset get <assetId> --type character`（看 `mediaOptions[]` 再选媒体） |
| 资产中心：共享素材（只读） | `moliai folder list --scope shared` → 用返回的 `folderId`（真实目录 id，不是 `sharedFolderId`）→ `moliai asset list --type character --scope shared --folder <folderId>` / `moliai asset get <assetId> --type character --scope shared`。`--scope personal\|shared` 缺省 personal；shared 下 `--unfiled`/`--media-type` 是 `MOLIAI_UNSUPPORTED`、`--keyword` 仅自由创作；详情响应缺 `sourceScope` 说明后端未支持，**不会退回 personal** |
| 资产中心：改名/搬夹 | `moliai asset update <assetId> --type <t> --folder <folderId>` 或 `--unfiled`（至少一项；只改原资产，不是复制） |
| 资产中心：软删 | `moliai asset delete <assetId> --type <t> --yes`（缺 `--yes` 退出码 10；软删进回收站，不永久删、不删媒体；无恢复命令） |
| 资产中心：入画布 | `moliai asset add-to-canvas <assetId> --type <t> [--media <mediaId>] --canvas <c>`（character/location 必须 `--media`，不猜主图；**voice 不支持**，走 `voice catalog`/`apply`）。共享素材加 `--scope shared`：详情、复读确认、`asset-nodes` 全链路同一 scope；回执必须回 `sourceScope=shared`（否则说明后端未支持，需更新后端，不改用 personal 重试）；shared 未登记媒体 fail-closed，不在 CLI 侧补登记（会写共享方资产） |
| 资产中心：入画布选图 | `moliai asset add-to-canvas <assetId> --type <t> --list-media` 只读列举候选；character 用 `--appearance <appearanceId> [--image-index <n>]`（多图造型必须给序号），location 用 `--location-image <locationImageId>`；多候选**不默认取第一张**，未登记候选先 prepare 补登记并复读确认再建节点 |
| 历史：查项目记录 | `moliai history list --project <projectId> [--type image\|video\|audio\|voice]`（`--page` **从 0**；只含已写历史记录，≠ 全部 task 结果） |
| 历史：加回画布 | `moliai history add-to-canvas <recordId> --canvas <c>`（同项目可跨画布；voice 记录只导成普通 audio 试听，不绑音色） |
| 查资产夹（拿 folderId） | `moliai folder list`（默认缩进成树；`--flat` 平铺、`--show-deleted` 含已删除）；输出 5 字段 `id`/`name`/`parentId`/`depth`/`sortOrder`。`--scope shared` 列他人共享目录：每项带 `folderId`（真实目录 id，`asset list --scope shared --folder` 必须用它）/ `sharedFolderId`（共享关系 id，仅共享根有值）/ owner / team 字段；`--show-deleted` 在 shared 下不支持，`assetScope`/`complete` 标识来源与完整性 |
| 新建资产夹（拿 folderId） | `moliai folder create "<名称>"` → 读 `data.folderId`（**写操作**：无 `--dry-run`/`--yes`、不自动重试；`--parent <folderId>` 建子目录，不支持按名称找父；名称 trim 后非空且 ≤191 字符；同层同名 400→`MOLIAI_ARG_INVALID`、层级 >3 层 422→本命令转 `MOLIAI_ARG_INVALID`、父夹不存在 404；回执缺 `success=true`/`folder` 时报「创建结果未知」，先 `folder list` 核对再决定，**不要直接重试**） |
| 音色：读（零扣费） | `moliai voice catalog --scope owned --keyword <kw>`（拿 `selectionKey`）/ `moliai voice state <voice节点>` / `moliai voice capabilities <voice节点>`（看当前模型允许的参数） |
| 音色：绑定（零扣费、同步） | `moliai voice apply <voice节点> --selection-key <key>`（无任务、不等待、不扣费；`--dry-run` 只校验并展示将要绑定的音色，不发写请求） |
| 音色：生成（**扣费**，须用户同意） | `moliai voice design <节点> --preview-text "<5–200 字>" --prompt "<音色描述>" --dry-run` → 确认后去掉 `--dry-run --max-cost <n>`；克隆 `voice clone <节点> --reference-audio <url>` 或 `--context-node <audio 节点>` + `--text "这是用于克隆音色的一段测试文本，长度需要超过六十三个可朗读字符的下限，所以这里写得长一些，并且标点和空白都不计入可朗读字符的数量，请务必超过下限。"`；合成 `voice tts <节点> --text "<台词>"` |
| 音色：查这次花了多少 | `moliai voice cost <taskId> --max-pages 20`（`estimate` / `preDeductedAmount` / `actualAmount` 三件事，查不到是 `null` 不是 0） |
| 连线 | `moliai connection create <源> <目标>` / `moliai connection list` / 批量删 `moliai connection delete --ids a,b --canvas <canvasId> --yes`（画布必须用 `--canvas`） |
| 编组 | `moliai group create <节点...> --name "名"` / `moliai group list` / `moliai group merge <g1> <g2> --yes` |
| 声明式搭建（默认零扣费） | `moliai apply -f plan.json --dry-run --diff` → 确认后 `moliai apply -f plan.json`；加 `--run` 建完即生成（⚠️ 扣费），加 `--prune --yes` 清理组内计划外节点（⚠️ 删除） |
| 分镜组（读/建/改/清/成员） | `moliai storyboard list` / `show "<组名>"` / `create --from-nodes <节点...> --dry-run` / `config "<组名>" --rows 2 --columns 3 --dry-run` / `add-node "<组名>" "<节点>" --slot 1` / `move "<组名>" "<节点>" --from 0 --to 2` / `duplicate "<组名>" --offset-x 200 --offset-y 200 --yes` / `stitch-inputs "<组名>"` / `dissolve "<组名>" --yes` |
| 分镜拼接（上传+登记，零扣费，需本机 ffmpeg） | `moliai storyboard stitch "<组名>" -o ./分镜.png --keep-inputs ./原图`（依赖后端 `cells[]` 新字段；旧构建会 `MOLIAI_UNSUPPORTED`） |
| 整组批量执行 | `moliai group run "<组名>"`（预览）→ `moliai group run "<组名>" --execute`（真跑） |
| 派生场景清单 | `moliai derive list` |
| 深度动作捕捉（建节点，零扣费） | `moliai derive depth-capture <video节点> --resolution 480p --dry-run` |
| 视频续写（建占位节点，零扣费） | `moliai derive video-continuation <video节点> --model <k> --from 0 --to 4 --prompt "继续推向窗外" --dry-run`（**目标模型目前仅支持 Seedance 2.5**，源视频模型不限；`--prompt` 可省略＝提交空串，模型自行接续；写前查续写能力预检，未就绪或目标超出范围 → `MOLIAI_UNSUPPORTED`） |
| 视频续写生成（本地裁切+上传，扣费，需本机 ffmpeg） | `moliai derive video-continuation <video节点> --model <k> --from 0 --to 4 --duration 5 --resolution 720p --prompt "继续推向窗外" --run --max-cost <n>`（`--duration` 是输出秒数=计费秒数，与选段长度无关；预检不过则零写入零扣费） |
| 预设图派生（零扣费建节点+连线） | `moliai derive panorama <image节点> --model tencent::gpt-image-2` / `moliai derive three-view <image节点>` / `moliai derive nine-grid <image节点>` / `moliai derive portrait-texture <image节点>` |
| 超分（零扣费建节点+连线） | 图片：`moliai derive super-resolution <image节点> --size 1080p --dry-run --run`；视频：`moliai derive super-resolution <video节点> --resolution 1080P --dry-run --run`（视频按秒计费，只报价不跑） |
| 涂鸦重绘（零扣费建节点+连线） | `moliai derive image-edit <image节点> --doodle ./doodle.png --model <k> --dry-run --run`（`--doodle` 是「源图+涂鸦」完整整图，不是 mask） |
| 视频编辑（默认只预览报价） | `moliai derive video-edit <video节点> --model <k> --resolution 720p`（720p 24 魔力值/秒；确认价格后才加 `--run`） |
| 音视频分离（零扣费，需本机 ffmpeg） | `moliai derive audio-separation <video节点> --dry-run` → 确认后去掉 `--dry-run`（产出无声视频 + 分离音频两个节点） |
| 音频截取/变速（零扣费，需本机 ffmpeg） | `moliai derive audio-process <audio节点> --trim-start 0.5 --trim-end 3.7` / `--speed 1.5`（变速保调；输出 PCM wav） |
| 网格切图（零扣费，需本机 ffmpeg） | `moliai derive from-grid <image节点> --rows 2 --columns 2`（切成 N 张 → 建 N 个 image 节点 + N 条 manual 连线；源图格子有间隔时加 `--gap <px>`） |
| 上传素材 | `moliai upload <file> <canvasId>` → `storageKey` / `mediaId` |
| 预演生成（零成本） | `moliai run <node> --dry-run --model <k> --prompt "<p>" --set k=v`（画布可写第 2 位位置参数，或用 `--canvas <canvasId>`） |
| 查参数来源（零成本） | 加 `--explain`：`moliai run <node> --model <k> --explain`（自动走 dry-run，输出每个参数为什么是这个值） |
| 真实提交（扣费） | `moliai run <node> --model <k> --prompt "<p>" --set k=v --wait 60`（可加 `--max-cost <n>` 设上限） |
| 长任务接续 | `moliai wait <jobId> --max 60` / `moliai jobs --active` |
| 提交结果未知（`itn_*`） | `moliai jobs recover` 列出待恢复记录 → `moliai jobs recover <intentId>` **只查询远端核对，绝不重发提交**；唯一命中才转 `accepted` 并补建 job（之后 `wait` / `download` 可用），0 条 / 多条 / 查询失败保持 unknown 并给 `next` |
| 作业标签（并行 Agent 区分） | `moliai run <node> ... --label agent-a` → `moliai jobs --label agent-a`（也可用 `MOLIAI_AGENT_LABEL`） |
| 完成通知 | `moliai run <node> ... --notify desktop`（或 `--notify 'cmd:<本地命令>'`；`run` / `wait` 单节点通知，批量命令整批汇总一条） |
| 查任务/下载 | `moliai task get <taskId>`（加 `--with-result` 看完整 result；默认只给 resultSummary 摘要）/ `moliai download --task <taskId> -o ./out`（`--task` 要求任务已完成；产物字段自动识别 `mediaUrl` / `videoUrl` / `imageUrl` / `audioUrl` / `storageKey` 等，生成视频/图片/音频的任务都能用；全都没有时报 `MOLIAI_NOT_FOUND` 并列出 result 实际字段；**不传 `-o` 也会下载**，文件落在当前工作目录，`warnings` 给出绝对路径） |
| 按节点下载 | `moliai download <nodeId\|nodeName> [canvasId] -o ./out`（与 `--task` 二选一；加 `--watermark-text` / `--watermark-image` 需本机 ffmpeg，水印参数在下载前校验） |
| 多产物 / 续传下载 | `moliai download --task <taskId> --all -o ./out`（全部产物，必须与 `--task` 同用、不支持水印；写 `.moliai-artifacts.json` 清单，每项记成功/失败；部分失败**退出码非 0 但成功产物保留**，按失败明细处理后可用 `--all` 重跑）· 加 `--resume` 才保留 `<目标>.part` + `.part.json` 用 `Range`/`If-Range` 续传（默认关闭：失败即删半成品） |
| 列任务与翻页 | `moliai task list --limit 50 --page 0`（输出 `total` / `hasMore`；旧后端这两项为 `null`；`data.page` 是 **0 起**，与 `project list` 的 1 起不同，别把页码直接跨命令复用） |
| 按 clientRequestId 找回 | `moliai task list --client-request-id <id>`（可单独用，不需要 `--canvas`；未命中报 `MOLIAI_NOT_FOUND`） |
| 实时观察任务 | `moliai task watch <taskId> --output text`（状态/进度变化各打印一行，终态退出；失败退出码 6） |
| 取消任务（不退费） | `moliai task cancel <taskId> --yes`（只有 queued/processing 会被取消） |
| 反馈问题（自动附带脱敏诊断与日志） | `moliai feedback --symptom "<现象>" --steps "..." --yes`（本地终端可去掉 `--symptom` / `--yes` 走交互问答；非 TTY 必须显式传 `--symptom`） |
| 查本机日志 | `~/.moliai/logs/cli.log`（单文件 5MB、共 5 个文件轮转；只写文件，不写 stdout/stderr） |

## 成本安全规则

1. **提交前必须先 `--dry-run`**（`run` 与 `voice design` / `voice clone` / `voice tts` 同规则），读报价：`run` 看
   `data.estimatedCost`，`voice` 看 `billing.estimate.amount`。这是唯一零成本路径（只调报价接口，不建任务、不预扣费）。
2. `estimatedCost` 为 `null` 时**不代表免费**，只代表算不出来；同时看 `warnings` 里的 `ESTIMATE_UNAVAILABLE` / `ESTIMATE_UNSUPPORTED`。若拿不到成本，提交前必须告知用户。
3. **视频成本 ≈ 单价 × 时长**，`480p` 与 `720p` 单价通常差一倍。改 `duration` 或 `resolution` 后必须重跑 `--dry-run`。
   视频生成（`taskType=video`）必须显式给出 `resolution`：模型参数契约声明了 `default` 时 CLI 会补上并在 `warnings` 里说明（位置：单节点 `run` 在顶层 `warnings`；`group run` 在 `data.nodes[].warnings`、`apply --run` 在 `data.run.nodes[].warnings`，**按顶层读会漏掉**）；
   契约没有默认值时 CLI 直接报错并列出可选档位（`moliai run <节点> --set resolution=720p`）——CLI 不从候选档位里替你挑一个，后端也不再猜。
   **`duration` 同样参与计费**：未指定时按参数契约 `default` 补齐并给 warning「未指定 duration：使用参数契约默认值 5（模型 …；用 --set duration=<值> 可覆盖）」。
   补上的是**计价与提交口径**，不是「免费」，也不是「CLI 决定了最终生成时长」——要别的时长就显式 `--set duration=<秒>`；
   契约没声明默认值时同样直接报 `MOLIAI_ARG_INVALID`，既不编值也不给出偏低报价。
4. **用户未明确要求时不真实提交**。默认只执行 `--dry-run`，把模型、参数、成本呈现给用户，等确认后再提交。
5. 重复提交用同一 `--client-request-id` 走后端幂等。真实提交的 `data.deduped` 三态（需包含本次修复的新版 CLI；本次发布之前的线上版本尚不含该输出）：`true` = 服务端明确命中已有受理记录
   （未重复扣费）；`false` = 本次新受理；`null` = 服务端未提供有效标记，**不能**据此断言新建或重放。
   用 `--fields` 裁剪输出时须显式列出 `deduped`，没列出会被过滤掉，不要据此判断该字段或该版本不存在。
6. **成本上限**：`--max-cost <n>`（或环境变量 `MOLIAI_MAX_COST`，参数优先）在**提交前**校验预估消耗；
   超限或**无法预估**都会以 `MOLIAI_BUDGET_EXCEEDED`（退出码 5）拒绝且不提交。`--max-cost 0` 是合法值。
   它是预估口径，**不保证实扣不超**；用户给了预算时优先带上它。

## 查参数来源（`--explain`）

用户/自己不确定「这个值为什么是这样」时，用 `--explain`（**自动走 dry-run，零写入零扣费**）：

```bash
moliai run <node> --model qwen-image::qwen-image-2.1 \
  --set aspectRatio=9:16 --set resolution=1K --set generationMode=normal --explain
moliai run --where 'type=image' --max-nodes 1 --explain   # 批量：每个 nodes[] 都带 explain
```

输出在 dry-run 结构上多 `data.explain = { request, parameterSources, steps, warnings }`：

| 字段 | 用途 |
|---|---|
| `request` | 将发出的请求体（key 名含 key/token/secret/password/credential 的值已替换为 `***`） |
| `parameterSources` | 参数名 → 来源，七类：`explicit` / `binding` / `schema-default` / `upstream-inferred` / `node-config` / `cli-default` / `unknown` |
| `steps` | 组装流程各步（resolve-canvas / resolve-node / resolve-prompt / resolve-parameters / build-request / validate-params）与来源 |
| `warnings` | explain 自身的问题（最重要：schema 不可得、契约必填参数缺失） |

规则：

1. `--explain` 就是 dry-run 的超集，**它不会提交**；批量模式下给 `--execute` 也会被忽略（`warnings` 说明）。
2. `explicit` 优先：即使显式值和契约默认值相同，也标 `explicit`，不会被说成「默认值」。
3. **schema 只覆盖已配置参数契约的 modelKey**（`moliai model list` 里 `schemaAvailable=true` 的那几条）。
   其它模型 `parameterSources` 会标 `unknown` + warning「该模型未配置参数契约」，这是真实情况，不是 CLI 漏报。
4. 契约声明的**必填参数**如果既没 `--set` 也没在节点上，`warnings` 会明确列出（并附契约默认值），
   但 **CLI 不会替你填**——后端不会自动补默认值，直接提交会 400。
5. prepare 被 400 拒绝时，`error.details.explain` 里同样有 explain，可直接定位少传/传错了什么。

## 整组批量执行（`group run`）
⚠️ **和 `run` 的三处默认值完全相反**：

| | `run` | `group run` |
|---|---|---|
| 默认是否扣费 | **默认真跑**（`--dry-run` 预览） | **默认只预览**（`--execute` 才真跑） |
| 连线推导 | 永远不做 | **默认开启**（`--no-from-connections` 关闭） |
| 提交节流 | 无 | **间隔 ≥ 6 秒**（网关限 10 次/分钟） |

1. 先 `moliai group run "<组名>"` 预览：读 `totalEstimatedCost`、`nodes[].estimatedCost`、
   `nodes[].contextNodeIds`、`skipped`、`blockers`，把成本与顺序呈现给用户。
2. 用户确认后加 `--execute`。20 个节点至少 20×6 秒 ≈ 2 分钟提交，别在 120 秒就断言"卡死"。
3. `--order position`（默认，按坐标行优先）/ `member` / `topological`（DAG 拓扑，有环直接报错）；
   `STORYBOARD` 组强制 `member`，输出 `orderStrategyApplied` 会写明。
4. `--concurrency > 1` 必须同时 `--no-from-connections`（并发时上游产物未就绪），否则 `MOLIAI_ARG_INVALID`。
5. `--rerun-failed` 只重跑失败成员：远端 `status=failed`，**或本地有该节点的失败作业记录**
   （prepare 阶段被拒时远端仍是 `idle`，只有本地记录能识别）；远端已完成且有产物一律跳过。
   `status=generating` 一律跳过，避免重复提交。`skipped[].reason` 区分
   `already-completed` / `already-generating` / `not-failed`。
   本地没有该画布的作业记录时（换机器），CLI 会在 `warnings` 里提示无法识别 prepare 失败的节点，
   此时需去掉 `--rerun-failed` 全量执行或手动指定。
   `--max-attempts <n>` 可限制同一节点的重跑次数（已重跑次数 = 本地 run 作业记录数 - 1，超限进
   `skipped` 且 `reason=max-attempts-reached`）；**不传时不限制**（保持既有行为）。
6. `--client-request-id` 是**前缀**：每节点用 `<prefix>-<序号>`。整组共用一个会被后端幂等去重，
   第 2 个节点起全部丢弃。
7. 有任何一个节点构建失败（缺模型/缺提示词/参数非法）→ `--execute` 拒绝整组，`details.blockers`
   列出全部问题节点；修好再跑，不要绕过。
8. 视频节点默认 `--wait 90` 等不到：`succeeded[].status` 为 `queued`/`processing` 时用
   `moliai wait <jobId>` 分轮跟进，不要提高 `--wait` 硬等。
9. `--max-cost <n>` 在**任何节点提交之前**判定整组合计：超限 → 整组零提交（`MOLIAI_BUDGET_EXCEEDED`，
   退出码 5，`details.nodes` 给每节点明细）；有节点无法预估时 `totalEstimatedCost` 为 `null`（不当 0），
   `warnings` 注明「上限校验不完整」；全部无法预估 → 直接拒绝整组。预览输出带 `maxCost` / `withinBudget`。

## 按选择器批量生成（`run --where`）

⚠️ **默认行为与单节点 `run` 刻意相反**：

| | `run <node>` | `run --where '<expr>'` |
|---|---|---|
| 默认是否扣费 | **默认真跑**（`--dry-run` 预览） | **默认只预览（零扣费）**（`--execute` 才真跑） |
| 连线推导 | 永远不做 | **默认开启**（`--no-from-connections` 关闭） |
| 提交节流 | 无 | **间隔 ≥ 6 秒** |

1. 先预览：`moliai run --where 'type=image&hasResult=false'`，读 `matched` / `matchedBeforeLimit` /
   `nodes[].estimatedCost` / `nodes[].skipReason` / `totalEstimatedCost` / `estimatedSubmitMinutes` / `blockers`。
2. 用户确认后加 `--execute`。命中数超过 `--max-nodes`（默认 20）需 `--yes`，否则退出码 10。
3. 画布写第 1 位位置参数（`moliai run --where '...' <canvasId>`）或用 `--canvas <canvasId>`（两者等价；
   同时给且不一致 → `MOLIAI_ARG_INVALID`）。单节点模式的画布是**第 2 位**，同样支持 `--canvas`。
   同时给节点会报 `MOLIAI_ARG_INVALID`。
   批量模式不支持 `--ref-*` / `--client-request-id`（会显式报错，不会静默忽略）。
4. 命中 0 个 → `MOLIAI_ARG_INVALID`「没有匹配的节点」（不静默成功）。
   `status=generating` 与不支持生成的节点类型进 `skipped`；缺模型/提示词/参数非法进 `blockers`，
   `--execute` 时整批一个都不提交。
5. `run --rerun-failed` 等价于 `--where 'status=failed'`（并额外包含本地有失败作业记录的节点），
   **默认预览**。`--max-attempts <n>` 默认 1：同一节点最多再重跑一次，超限进 `skipped`
   （`attemptsUsed` 按「本地 run 作业记录数 - 1」推断）。
6. 命中节点已有产物时**不会自动跳过**（显式选择优先），但 `warnings` 会提示会再次扣费。

## 提交撞上「目标节点生成保护」409（`CANVAS_TARGET_NODE_GENERATION_IN_PROGRESS`）

`run`（单节点与 `--execute` 批量）提交时，服务端认为目标节点有进行中的生成（或保护未释放）会返回这个 409，
CLI 报 `MOLIAI_CONFLICT`（退出码 9），**不自动重发**。CLI 只做一次只读补偿查询：

- `details.taskId` 非空 → 按它 `GET /tasks/{taskId}`，成功时 `details.conflictTask = { taskId, status, progress }`，
  message 里注明当前状态；查询失败只写 `details.conflictTaskLookupError`（原始 `serverCode` / `traceId` 保留）。
- `details.taskId` 为空 → 不做查询，直接返回原 409。

判定步骤（**不要只看退出码 9 就重发**）：

1. `conflictTask` 非空：这个任务可能是**本次请求已被受理**（服务端建了任务才占用节点），
   也可能是别的任务占着节点。用 `moliai task get <taskId>`（或 `task watch`）看它的 `type` / `payload` / `clientRequestId`
   与本次是否一致——一致就用 `moliai task watch <taskId>` 等它到终态、`moliai download --task <taskId>` 取产物，
   **不要再提交**（批量模式落的是 `taskId=null` 的失败尝试，`moliai wait` 对它直接报错，用不上）；不一致才等它结束/取消。
2. `conflictTask` 为空且 `details.taskId` 为空：服务端没给任务标识，**不要**执行 `task get`。归属核对是条件化的——
   只有本次请求侧确实带了 `clientRequestId`（你自己的记录里有）时，才用它配合 `traceId` 核对
   （`moliai task list --client-request-id <id>` 按幂等键找回）；`details` 里没有 `clientRequestId`
   **不能**反推「本次请求没带幂等键」（服务端可能未回填）。两边都没有记录时，保留 `taskId` / `traceId`
   请服务端核对，**核对清楚之前不要重发，也不要手工补建任务**。
3. **HTTP 409 本身不能证明「本次任务已创建」或「未创建」**，不要据此断言成功或失败；批量模式会落一条
   `taskId=null` 的失败尝试记录，那只是「这次没拿到任务 id」，不是「远端没建任务」的证据。
4. 批量模式该节点计入 `failed`，其余节点按 `--continue-on-error` 决定是否继续；不要把整批重跑一遍。

`extract` 撞同一互斥时行为不同：CLI 改写成 `MOLIAI_ARG_INVALID`（退出码 2）+ `details.runningTaskId`，
不做补偿查询，确认归属后自行决定重试时机。

## 音色（`voice`：目录 / 绑定 / 造音色 / 克隆 / 合成）

1. **先分清收费与免费**：
   - 免费：`voice catalog`（音色目录）、`voice state`（节点状态）、`voice capabilities`（当前模型允许的参数）、`voice apply`（绑定）、`voice cost`（查账）。
   - **收费**：`voice design`（造音色）、`voice clone`（克隆音色）、`voice tts`（合成台词）——都建任务并扣魔力值。
     **没有用户明确同意不要执行**；执行前先 `--dry-run`，把 `billing.estimate.amount` 报给用户。
2. `--dry-run` 会真实调 `/billing/estimate` 报价，但不提交、不建作业、不改节点（`writeBack.status = "not-submitted"`）。
   这是唯一「知道要花多少」的零成本路径。
3. `--max-cost <n>` 是**提交前**的预估门槛，不是服务端扣费上限：报价超限报 `MOLIAI_BUDGET_EXCEEDED`（退出码 5）且不提交，
   但实扣由服务端按任务结算。`--no-estimate` 跳过报价，与 `--max-cost` 互斥。
4. `--wait <秒>`（默认 90，0–90，`0` = 立即返回）是本次进程的等待窗口，不是服务端超时。窗口用完照样拿到 `taskId` / `jobId`，
   用 `moliai wait <jobId> --max 90` 续等，**不要重提任务**。
5. **版本号不要手工传**：`design` / `clone` / `tts` / `apply` 从 `voice state` 自动读 `nameState.name` /
   `nameState.nameRevision` / `revision`，读不到就显式失败，不会猜默认值。
6. **409（`MOLIAI_CONFLICT`，退出码 9）不要盲重试**：CLI 不会自动重读重提。重提可能已经建了任务、预扣了费——
   先 `moliai task list` / `moliai voice state` 核查现状、向用户报告，确认后换新的 `--client-request-id` 再提交。
7. **结果判定看 `writeBack.status`**：只有 `written` 且节点 `latestSpeech.taskId` == 本次 taskId 才有本次 `audio`；
   `pending` / `superseded` / `not-submitted` 一律 `audio: null`（不会拿节点上的旧音频充数）。
   `written` 但 `audio` 为 `null` 会有 warning，用 `voice state` 核对。
8. **TTS 只能合成节点当前绑定的音色**：没有 `--voice-id` / `--voice-provider` / `--model`，换音色先 `voice apply`；
   当前模型只接受 `text` 与 `instruction`，**没有** `--speed` / `--volume`。节点未绑定音色时报 `MOLIAI_ARG_INVALID`
   并提示 `moliai voice apply`。
9. **查花费用 `voice cost <taskId>`**：三件事要分开——`billing.estimate.amount`（提交前报价）、
   `billing.preDeductedAmount`（任务预扣）、`billing.actualAmount`（交易里查到的实扣）。查不到是 `null` +
   `status=pending|unavailable`，**不是 0**；`lookupComplete=false` 表示翻页上限（默认 10 页 × 20 条）用完还没找到。
10. 参数要点：`--preview-text` 必填、5–200 字；`--prompt` ≤500 字且与 `--context-node` 至少给一个；
    `voice clone` 的 `--text` ≤5000 码点，且**可朗读字符**（字母/数字逐码点计，标点与空白不计）≥63，
    `--reference-audio` 与 `--context-node` 恰好给一个；
    `--instruction` 加权长度 ≤100（汉字计 2），只有声明了该参数的模型支持。
11. 典型闭环：`voice design --dry-run` → 把报价报给用户 → `voice design --max-cost <n>` →
    `voice tts --text "<台词>" --max-cost <n>` → `voice state` 核对 `writeBack` / `audio` → `voice cost <taskId>` 报实际花费。

## 派生（`derive`：深度动作捕捉 / 视频续写）

1. 先 `moliai derive list`：`scenes[].supported` 为 `false` 的场景没有独立命令，`note` 里给了替代方案
   （多数可用 `moliai run` 间接实现）。
2. **两个命令默认只建节点、不提交生成、不扣费**；只有加 `--run` 才提交生成（会扣费）。
   用户没明确要求时不要传 `--run`。
3. 幂等键是 `--operation-id <uuid>`（`--client-request-id` 是别名），后端字段名是 `operationId`，
   不是 `clientRequestId`。同键不同请求体 → 409，需换新键。`--dry-run` 输出里会打印本次 `operationId`。
4. 本地硬约束（CLI 先拦，退出码 2）：
   - `--resolution` 只接受**小写** `480p` / `720p`；
   - 深度捕捉源：`video` / `super_resolution(video)` / `depth_capture`，且 `mediaUrl` 非空；
   - 续写源必须是 `video`，有 `mediaUrl` 与 `duration`；**源全长与选段都要 4–30 秒**，
     选段 `0 <= start < end <= 源时长`；`--from/--to`（秒）与 `--from-ms/--to-ms` 二选一。
   - 续写 `--prompt` **可省略**（省略＝提交空串，模型自行接续）；显式 `--prompt ""` 报 `MOLIAI_ARG_INVALID`；
     CLI 不插 `<mention>`（原样透传，后端编译成 `@视频N`，定位不到会 400）。
5. 续写产出是 `mediaUrl` 为空的占位 `video` 节点，必须再生成才有产物；
   生成请用 `--run` 或对新建节点单独 `moliai run`（后者同样扣费，先 `--dry-run`）。
6. **写前能力预检（`--dry-run` / `--explain` / 真实创建共用）**：先查该画布的续写能力
   （`video-continuation-capability`，按 `--model` 查询）。`configurationStatus=ready` 只表示**系统配置就绪**
   （能力已登记、路由分组已配置），**不是供应商实测**，也不代表上游保证或本机 ffmpeg / 网络 / 鉴权就绪；
   `unavailable` 时直接 `MOLIAI_UNSUPPORTED`（退出码 5），`reasons` 说明缺什么，**零写入、零扣费**——
   这不等于厂商或模型本身不支持：命中 `CONTINUATION_MODEL_UNSUPPORTED` 时按范围改用 2.5 的 key，其它 reason 属
   配置诊断、不要拿别的模型硬试；报价（只查定价）成功也不等于可执行。查询模型由服务端回显并 trim，
   CLI 按 `--model` 原值传入，不做额外归一化。预检 404 只追加版本核对提示，不降级放行。
7. 视频续写能力预检通过后、创建前 CLI 会先 `reference-media/prepare` 取 `sourceExpectations`（后端强制要求），
   这一步会登记素材元数据；`--dry-run` 不调它。
8. **续写 `--run` 走 `frontend_clip`**：CLI 下载源视频 → 本地 ffmpeg 裁切 `[--from,--to)` → 上传片段
   （`clipMediaId` = storageKey）→ 提交时补 `options.duration` / `options.resolution` /
   `videoContinuation.inputMode=frontend_clip / clipMediaId / clipDurationMs / extensionDurationSeconds`。
   因此：
   - **`--duration <秒>`（4–30 整数）`--run` 时必填**，它是「续写输出秒数」也是计费秒数（720p 16 魔力值/秒，
     4 秒=64、5 秒=80）；不要和选段长度 `--to - --from` 混淆；
   - `--resolution` 默认 `720p`，只接受 `480p` / `720p`（续写恒 reference 档，缺参会 400）；
   - 需要系统 ffmpeg（`--dry-run` 不做裁切，不需要）；
   - 裁切默认**重编码**（精确到帧）；`--fast` 用 `-c copy`（快、不重编码，但端点吸附包/关键帧边界，
     实测 4.000 秒 → 4.1 秒，偏差随源 GOP 增大）；`--keep-clip <path>` 可保留片段检查；
   - 临时文件用完自动删除。
9. **续写目标模型范围（产品限制）**：目标模型目前**仅支持 Seedance 2.5**，源视频由哪个模型生成不限。
   `--model` 仍必填精确 `provider::modelId`，`--dry-run` / `--explain` / 真实创建都会先查续写能力；CLI 只校验
   `provider::modelId` 格式并原样传给服务端，不做客户端白名单、不设默认模型、不自动换线。
   当前已登记的 2.5 key 示例：`wetoken::doubao-seedance-2-5-260628-wetoken7`、
   `wetoken::bytedance-seedance-2-5-260628`、`tokenproto::doubao-seedance-2-5-260628`；账号 / 线路可用性由
   服务端预检校验，不代表每条线路都已验通。服务端 reason `CONTINUATION_MODEL_UNSUPPORTED` 表示目标超出产品范围，
   CLI 以 `MOLIAI_UNSUPPORTED`（退出码 5）提示并停止；其它 reason（能力登记 / profile / 路由缺失）保留详细诊断，未知码不丢；旧服务端未返回
   该码时，不按模型名自行判定不支持。显式新建 / 新生成冻结在 2.5，但已有任务继续执行，已有请求的幂等重放
   可成功且不重复计费，存量 Seedance 2.0 续写节点可读、不迁移。

## 节点写入（`node create` / `node update`）

1. `node create` 必填 `-t` + `--x` + `--y`；`node update` 用 `nodeId` 定位，至少给一个可更新字段。
2. **文本节点：正文用 `--content`，AI 提示词用 `--prompt`**（写 `promptDraft`）——**不要用 `--content` 存提示词**。
   两者是两个字段：`--content` 是画布上显示的文字，`--prompt` 才是喂给模型的。清空分别用 `--clear-content` / `--clear-prompt`
   （提交空串；后端对 `null` 忽略，只有空串才真正清空）。`--where` 批量模式不支持 `--prompt`。
3. **`-t super_resolution` 必须带 `--super-resolution-type image|video`**：后端不补默认值，落 null 的节点在网页端
   `resolveSuperResolutionType` 处直接抛错，`connection create` / `derive` 也判不出语义。缺这个参数 CLI 直接
   `MOLIAI_ARG_INVALID`（不是 warning）。
4. 非 `super_resolution` 节点传 `--super-resolution-type` → `MOLIAI_ARG_INVALID`（不静默忽略）；
   `node update` 会先按 nodeId 读节点类型再判。
5. `node create` / `node update` / `node list` / `canvas show` 输出都带 `superResolutionType`（非超分节点为 `null`）。
   排查「为什么这条连线/派生被拒」时先看它。
6. **写前预演**：`node update <nodeId> ... --dry-run` 零写入（不发 PATCH），输出
   `{ mode: "dry-run", nodeId, canvasId, diff: { before, after, changes } }`；再加 `--diff` 让
   `changes` 展开成「只含真正变化的字段」。`--diff` 不带 `--dry-run` → `MOLIAI_ARG_INVALID`（退出码 2）。

## 改生成参数（`node update` 的 `--model` / `-s, --set` / `--clear-params`）

1. 写模型：`moliai node update <nodeId> --model qwen-image::qwen-image-2.1`（写 `modelKey`，下一次生成用它）。
2. 写参数：`-s, --set <key=value>` 可重复，值**优先按 JSON 解析**——`--set count=3` 是数字 `3`，
   `--set flag=true` 是布尔，解析失败按字符串（`--set ratio=9:16` → `"9:16"`）。
3. 清空：`--clear-params`（提交 `{}`）；与 `--set` 互斥，两个一起给 → `MOLIAI_ARG_INVALID`。
4. **后端对普通节点是整体替换 `modelParams`**（只有 `video_continuation` / `voice` 在服务端逐键合并），
   所以 CLI 会先读节点当前值再本地合并后提交：`-s duration=5` 不会清掉已有 `ratio`。不要自己拼完整对象。
5. `node update` 输出带 `modelKey` / `modelParams`（后端回执的最终值），改完可直接核对。

## 批量改生成参数（`node update --where`）

1. `moliai node update --where 'type=image&group=第01集' -s ratio=9:16`：选择器语法与 `node delete --where` 完全相同。
   位置参数 `<nodeId>` 与 `--where` **互斥**。
2. 走 `PUT /api/canvases/{id}/nodes/batch`，逐节点先读后合并再一次性提交（all-or-nothing：任一节点不属于本画布则整批 400）。
3. 必须至少给 `--set` / `--model` / `--clear-params` 之一；命中 0 个 → `MOLIAI_ARG_INVALID`（不会静默成功）。
4. `--dry-run` 展示将改动的节点与目标参数（不提交）；命中数 > `--max-nodes`（缺省 20）且无 `--yes` →
   `MOLIAI_CONFIRM_REQUIRED`（退出码 10）；带 `--yes` 时**只处理前 N 个**（`truncated: true` + `warnings` 提示）。
5. `--max-nodes` / `--yes` 只在批量模式有效（单节点传会 `MOLIAI_ARG_INVALID`）；`--dry-run` / `--diff` 两种模式都支持。
6. 输出 `{ dryRun, canvasId, matched, updated, failed[], nodes[], canvasVersion, truncated }`；
   `updated` 是**回读校验后**确认生效的数量，`failed[]` 列出回读不一致的节点与原因（不拿 `updatedCount` 冒充成功）。
7. `--dry-run` 多一个 `diff[]`（逐节点 `{ nodeId, name, before, after, changes }`），加 `--diff` 才展开 `changes`。

## 节点查询（`node list` 过滤 / 排序）

1. **全部是客户端过滤**（一次 `GET /api/canvases/{id}` 拉全量），多个条件 AND；参数：
   `--type` / `--name-like` / `--status <idle|generating|completed|failed>` / `--group <groupId或组名>` /
   `--has-result` / `--no-has-result` / `--edit-mode <direct|ai>` / `--model <provider::modelId>` /
   `--sort <name|type|status|x|y>` / `--limit <n>`。
2. `--status` 只接受后端值域四个值，写错（如 `uploading`）本地就拒（退出码 2），不会静默命中 0 条。
3. `--group` 读同一份 `groups[].memberNodeIds`；组名不唯一会列出候选，组不存在报错——别猜，直接用 groupId。
4. `--has-result` 判据是 `mediaUrl` 非空（`super_resolution` / `depth_capture` 也可能有产物）。
5. `--model` 与 `--where model=` 同规则：`modelKey` 优先，为空回退 `generationModel`（即「下一次生成会用的模型」）。
6. 输出 `{ nodes, total, matched, filters }`：`total`=过滤前总数，`matched`=**截断前**命中数（`nodes` 已被 `--limit` 截断），
   `filters` 回显生效条件。汇报「有几个」时用 `matched`，不要数 `nodes.length`。
7. `--sort` 单字段升序，空值排最后，同值按 `nodeId` 稳定排序；`--limit` 在排序之后截断。
8. `node list` 的专用参数与 `--where` 是**互补**关系：`node list` 用于只读查询（另有 `--sort` / `--limit`），
   `--where` 用于写/执行命令（`node update` / `node delete` / `run` / `group run`）。先用 `node list` 预览命中范围，
   再把等价表达式交给写命令。
9. `node update <nodeId>` / `node delete <nodeId>` / `task get` / `task cancel` **只接受 UUID**；
   传节点名等非 UUID 会本地报 `MOLIAI_ARG_INVALID`「不是合法的 UUID：xxx」（不再报「画布中找不到节点」/404）。
   接受节点引用的命令（`run` / `extract` / `derive` / `node delete --ids`）不受此限制。

## 画布体检（`diagnose`，只读、零扣费）

1. `moliai diagnose [canvasId] [--out report.json]`：**没有 `--fix`、没有 `--yes`、不自动重跑、不写任何业务数据**。
   `canvasId` 省略时用 `MOLIAI_CANVAS` / 目录绑定。
2. **先看 `data.source`**：`server` = 后端 Doctor 报告（`POST /canvases/{id}/doctor/reports`）；
   `local` = 后端没有该路由时的本地降级扫描。降级会在 `warnings` 第一条明确说明（不静默）。
3. `source=server` 时三类都有：`empty`（无内容且无任务）、`failed`（`status=failed` + `taskId`，后端已映射
   `failReason`）、`rerunnable`（失败但参数齐全、无运行中任务）；`refErrors` / `orderRisks` 由后端在
   `notImplemented` 中声明未实现，恒为空数组。
4. `source=local` 时只有 `empty` / `failed`（`remediation` 为 `moliai run "<节点名>"`），
   `rerunnable` / `refErrors` / `orderRisks` 恒为空数组，`notImplemented` = `["rerunnable","refError","orderRisk"]`。
   例外：**视频续写节点**（`derivationType=video_continuation`）不能用 `run` 重跑——CLI 会把 `remediation`
   覆盖为 `moliai derive video-continuation <源节点id> <canvasId> --from ... --to ... --duration ... --model ... --run`
   （原始值在 `remediationOriginal`；`--duration` 等取不到的参数是 `<占位符>`，不要照抄执行）。
5. 什么情况**不降级**（直接报错）：`POST` 404 但 `serverCode` 是业务码（`DOCTOR_*` / `CANVAS_*`）、
   5xx、401/403、网络错误——那是真实故障/业务拒绝，降级会把问题掩盖成「扫不到问题」。
6. 环境自检用 `moliai doctor`（本机 + 连接环境），**不要混用**：`doctor` 不看画布内容，`diagnose` 不看环境。

## 批量选择器（`--where`）与批量删除

1. 表达式 `'字段 运算符 值'`，多条件用 `&` 连接（**全部 AND**）；运算符只有 `=`（精确等于）与
   `~`（子串包含，忽略大小写）。值按第一个运算符切分后整体取值，`ark::doubao-seedance-2.0`、中文、`-` 都不用转义。
2. 字段白名单 7 个：`type` / `status` / `name` / `group` / `model` / `hasResult` / `editMode`；
   `hasResult` 只接受 `=true` / `=false`，其余字段都支持 `=` 与 `~`。
3. **`group` 是靠 `groups[].memberNodeIds` 反查的**（节点对象上没有组名字段）；不属于任何编组的节点组名为空串，
   不会被 `group=<非空>` 命中。后端返回 `group.name=null` 的默认组无法用 `group=` 选中。
4. `model` 取 `modelKey`，为空时回退 `generationModel`——所以「按模型筛」筛的是**下一次生成会用的模型**。
5. `node delete` 三个入口**互斥**：`<nodeId>` / `--where` / `--ids`；**批量删除用 `--canvas <canvasId>` 指定画布**，
   不要用位置参数（位置上写画布会被当成 `nodeId`，报「三种目标方式只能选一种」）。画布优先级：
   `--canvas` > 位置参数 `canvasId` > `MOLIAI_CANVAS` > `moliai canvas use` 绑定；两处同时给且不一致 → `MOLIAI_ARG_INVALID`。
   `node update --where` 同理（批量改参数用 `--canvas`）；`connection delete --ids a,b` 同理
   （批量删连线用 `--canvas <canvasId>`，画布写在位置上会被当成 `connectionId`）。
6. 命中数 > `--max-nodes`（缺省 20）且没有 `--yes` → `MOLIAI_CONFIRM_REQUIRED`（退出码 10，
   `details.candidateNodes` 列出前 N 个）；表达式语法/未知字段/非法 `hasResult` → `MOLIAI_SELECTOR_INVALID`（退出码 2）。
7. **先 `--dry-run` 看命中，再带 `--yes` 真删**。`--where` 命中 0 个会报 `MOLIAI_ARG_INVALID`（破坏性操作不静默成功）；
   `--ids` 里不存在的 id 只进 `warnings` 并跳过。
8. 输出 `{ dryRun, matched, deleted, deletionOperationId, nodes[], restoreHint }`：**后端一次请求只返回一个
   `deletionOperationId`（无逐节点 opId）**，`nodes[]` 回显 `deletedNodeIds`，恢复按整批执行。

## 复制节点（`node duplicate`）与加入资产中心（`node add-to-assets`）

### 复制（`node duplicate`）

1. **两个偏移都是必填**（`--offset-x` / `--offset-y`，整数可负）。后端 `positionOffset` 无默认值，而「偏移 0」
   等于副本与原节点完全重叠——看不到变化会被误判成命令失败。不要自己补 0。
2. 入口三选一：`<nodeId...>` / `--ids a,b` / `--where '<表达式>'`（位置参数与 `--ids` 也互斥）；
   `--max-nodes` / `--yes` **只在 `--where` 模式有效**（按 id 复制传了会 `MOLIAI_ARG_INVALID`）。
3. `--connections` 四模式：`none`（默认）/ `internal`（集合内两端）/ `incoming`（internal + 外部→内部）/
   `all`（再 + 内部→外部）。`all` 的出线强制 `manual`，出线端点若是派生节点会本地报错 → 改用 `incoming`。
4. **媒体文件不复制**：副本与原节点引用同一份 `mediaUrl` / `mediaId`。不要说「复制了一份视频」。
5. 副本名由**后端**追加「 - 副本」；派生节点必须把派生源一起复制（否则本地报错）。
6. 支持 11 种类型（`text` / `image` / `video` / `audio` / `super_resolution` / `panorama_image` /
   `portrait_texture` / `three_view` / `nine_grid` / `video_synthesis` / `voice`）；`depth_capture` 等报
   `MOLIAI_UNSUPPORTED`，不要试图绕过。
7. `nodeIdMap` 是**源 id → 新 id**，后续操作新副本用它；`--dry-run` 是变体形态（多 `wouldCreate`，无 operationId）。

### 加入资产中心（`node add-to-assets`）

1. **分流按节点类型，不是按参数**：`voice` / `audio` → `asset-exports`（新链路）；`image` / `video` /
   `depth_capture` / `super_resolution(video)` → `quick-add`（旧链路）；其余（`text` / `panorama_image` /
   `portrait_texture` / `three_view` / `nine_grid` / `video_synthesis` / `super_resolution(image)`）不支持。
2. **`--folder` 一律必填**（所有节点类型，含 `--dry-run`）：缺了或空串本地直接 `MOLIAI_ARG_INVALID`，
   且在画布查询与任何写请求之前判定。**先 `moliai folder list` 拿 folderId**，不要猜 id 或复用别的账号的 id；
   账号下没有合适目录时用 `moliai folder create <name>` 新建，取返回的 `data.folderId`（详见「查资产夹 / 新建资产夹」）。
   **没有「不传 = 未归档」这条路径**，也不要尝试绕过。
3. `--asset-type` **只在 quick-add 链路有效且必填**（含 image/video 节点的批次缺了就 `MOLIAI_ARG_INVALID`），
   整批单值且必须与节点媒体类型匹配（`character`/`location`/`item` → image 节点，`video` → video 类节点；
   不匹配 → `MOLIAI_ARG_INVALID`）。**不存在「省略类别只写自由创作」的用法**——要那类资产请直接用
   `asset-hub/free-creations` quick-add API。voice/audio 由节点类型决定，不接受指定。
   存量 video 节点规格不全时会自动走两阶段 `reference-media/prepare` 补登记实测宽高/时长（首阶 READY 不下载），
   409 直接失败不重试。
4. `--name` / `--description` / `--client-request-id` **只对 asset-exports（链路 A）有效**，`--name` 还只能单节点；
   批次含 quick-add 节点时给这些参数会 `MOLIAI_ARG_INVALID`。混批请拆成两次命令。
5. **部分成功不是成功**：输出 `{ requested, succeeded, failed, notAttempted, allGroupsSucceeded, groups[] }`，`failed` = 发过写请求但失败，
   `notAttempted` = 能力探测判定不可导出（如 `MEDIA_NOT_READY`）。`allGroupsSucceeded` 仅当
   `failed === 0 && notAttempted === 0 && succeeded > 0` 为 `true`（有节点「未尝试」也是 `false`），
   是判断「是否全部成功」的唯一机器可读字段（`--fields` 过滤时别漏掉它）。**有失败组时退出码是 6（`MOLIAI_TASK_FAILED`）**，
   但 `ok: true`、结果仍完整输出——汇报时按 `allGroupsSucceeded` / `failed` / `groups[].error` 说，不要说「全部成功」。
6. **旧链路（quick-add）没有幂等键**：同一命令重复执行会**重复创建资产**。不要重试；要补做先 `moliai node list` 核对。
   quick-add 返回的 `groups[].assets[]` 有**两个 id**：`id` 是自由创作（free-creation）资产 id，只能用于 free-creation 自身；
   **要后续操作资产（改名 / 搬夹 / 入画布 / 删）一律用 `assets[].assetId`**（typed 资产 id，`asset get` / `asset update` /
   `asset delete` 都传它）。`assetId` 为 `null` 表示本次没创建 typed 资产（没传 `--asset-type`），不要拿 `id` 代替。
7. 不支持的类型是**整批拒绝**（`MOLIAI_UNSUPPORTED`，列出 `[{nodeId,nodeType,reason}]`，零写请求），
   不是「跳过这个、继续其它」。去掉这些节点再执行。
8. 先 `--dry-run`：链路 A 显示 `capability`（`canExport` / `defaultName` 等），链路 B 显示分组计划，均不发写请求。
   `--dry-run` **同样要求 `--folder`**——预演也要反映真实调用形态。
9. **没有可用目录时先建，再归档**（不要跳过目录、也不要猜 id）：

   ```bash
   moliai folder list                              # 有合适目录就直接用它的 folderId
   moliai folder create "本集素材"                 # 没有就建一个（写操作）
   moliai folder create "主角" --parent <folderId> # 需要子目录时
   # 检查 ok === true，读 data.folderId
   moliai node add-to-assets <nodeId> --folder <data.folderId> --asset-type character
   ```

   `folder create` 回执不是 `success:true` + 有效 `folder` 时一律报「创建结果未知」，**不伪造 folderId、不自动重发**；
   先 `moliai folder list` 核对是否已经建出来。

## 资产中心（`asset`）与历史记录（`history`）

这两个命令组管理**已经存在的资产与生成记录**，不是生成入口；除 `asset delete`（软删）外都不扣费、不建任务。

### 资产中心：`asset`

1. **`--type` 是必填的 wire 值，7 类互斥、区分大小写、无别名**：`character` / `location` / `item` / `video` /
   `audio` / `voice` / `free-creation`。传错值本地直接报错并列出可选值，不会按前缀或复数名猜。
2. **两个 list 的页码基准不同**：`asset list` 的 `--page` **从 1 开始**（默认 1），`history list` 的 `--page`
   **从 0 开始**；`--page-size` 都是 1..100（默认 20）。别把一套翻页参数跨命令复用。
3. `asset list` 的 `--folder` / `--unfiled` / `--all` 三选一互斥，都不传等价于 `--all`（该类型全部归档范围，含未归档；`--unfiled` 只列未归档）；`--all` 也仍只返回
   **单页**（看 `hasMore` 决定要不要翻页，别当成全量）。`--keyword` 不能空白；`--media-type image|video|audio`
   只对 `--type free-creation` 有效，其它类型传了直接报错。
4. **媒体来源只能从 `asset get` 的 `mediaOptions[]` 里选**：`character` / `location` 入画布时必须显式
   `--media <mediaId>`，CLI **不猜主图、不猜当前选中图**。`mediaId` 是媒体对象 id——不要把 `assetId`、
   `storageKey`、网页 URL 里的前缀当媒体 id；`mediaUrl` 可能是相对路径或内部引用，不保证公网可访问。
5. **改名 / 搬目录用 `asset update`，不要重跑 `node add-to-assets`**：后者是 quick-add，会**复制出一个新资产**。
   `asset update` 至少给一项（`--name` / `--folder` / `--unfiled`），`--folder` 与 `--unfiled` 互斥；
   两项都不传时完全不发送 `folderId`，不会误把资产挪走。`--name` trim 后必须非空，不支持清空。
6. **`asset delete` 是软删且必须 `--yes`**：缺 `--yes` 以退出码 10（`MOLIAI_CONFIRM_REQUIRED`）拒绝且不发请求；
   删除只写 `deletedAt` 进回收站，不永久删除、不清理媒体文件，也没有恢复命令。汇报时不要说「永久删除」。
7. **`asset add-to-canvas` 的 `voice` 直接不支持**（`MOLIAI_UNSUPPORTED`）：音色绑定走
   `moliai voice catalog` → `moliai voice apply`；不要把音色试听音频当 TTS 节点导入。
   `item` / `video` / `audio` / `free-creation` 的媒体由服务端确认，CLI 不拼媒体 id / URL。
   成功回执必须带真实非空 `mediaId` 与 `mediaUrl`，`--x` / `--y` 默认 0（空串不当作 0）。
8. **写请求零重试**：超时 / 断连 / 5xx 时结果未知，不自动重发、不自动删节点。`nodeId` 是预生成、用于核对的
   标识，**不是幂等键**：先用它执行 `moliai node show <nodeId> --canvas <canvasId>` 核对，**未经核实不要重发，
   无论是否换新 `nodeId`**（换新 id 可能重复插入节点）。**404 只说明「按这个 id 找不到」，不能证明在途写入
   最终不生效**。`asset update` 结果未知则先 `asset get` 核对。媒体是复用引用，不会重新上传。

### 历史记录：`history`

9. **`history list --project` 必填，历史是项目级数据**：没有 `--canvas` 过滤；`sourceCanvasId` 是产出时所在画布，
   不是要加回的目标画布。`--type image|video|audio|voice` 省略 = 全部类型；非法值本地报错，不会退化成「不过滤」。
   `--type image` 只匹配普通图片，不是所有图片产物。只含**已写入历史记录**的产物，**不等于全部 task 结果**
   ——查任务与完整结果仍用 `moliai task get <taskId> --with-result`，下载用 `download --task`。
10. **`history add-to-canvas` 是同项目内新建节点，不是恢复**：原节点删除后记录仍可用，原记录 / 原媒体都保留；
    媒体地址、节点类型、项目归属由后端按记录读取，CLI 不伪造。`voice` 记录只导成普通 `audio` 试听，
    **不绑定音色**；全景图 / 深度图按普通 `image` / `video` 导入并在 `notices` 说明。
    源 `taskId` 只作来源信息，不会成为新节点的活动任务 id。
11. **它也是写请求，零重试**：`nodeId` 只是预生成用于核对的标识，**不是幂等键**——结果未知先用 `node show` 核对，
    未经核实不要重发（无论是否换新 `nodeId`；换新 id 可能重复插入，同一 `recordId` 允许被多次加入画布），
    404 不证明写入最终不生效；不要用「再发一次」当核对。

## 预设图派生（`derive panorama` / `three-view` / `nine-grid` / `portrait-texture`）

1. 四个场景共用一套实现：**默认只建节点 + 建 manual 连线（零扣费）**，加 `--run` 才提交生成（扣费）。
   用户没明确要求时不要传 `--run`。
2. 源节点必须是 `image`，或 `super_resolution` 且 `superResolutionType=image`（用 `node list` 的
   `superResolutionType` 确认，`null` 的超分节点会被拒）；`mediaUrl` 非空；
   `status` 不能是 `uploading`/`generating`。源节点的 `mediaUrl` 会作为 `referenceImages` 提交。
3. **`panorama` 的 taskType 是 `panorama_image`**（其余三个是 `image`）；模型只允许
   `tencent::gpt-image-2` / `openai::gpt-image-2` / `framefly::gpt-image-2` /
   `tencent::gpt-image-2-5` / `tencent::gpt-image-2-6`，其它模型本地即拒。
4. **`--run` 必须给 `--model`**（新节点没有可继承的 `modelKey`）；给了 `--model` 也会写进节点 `modelKey`。
5. **没有幂等键**：建节点与建连线后端都不支持幂等，重复执行会产生重复节点/重复连线，需要手工清理
   （`moliai node delete <id> --yes` / `moliai connection delete --ids <id> --yes`）。
   `--client-request-id` / `--operation-id` 只作用于最后的 `/generate` 提交。
6. 部分模型必须显式尺寸：`qwen-image-2.1` 不给 `aspectRatio` 会 `UNSUPPORTED_IMAGE_SIZE`，
   用 `--set aspectRatio=1:1`（它只支持 `1:1` / `16:9` / `9:16` / `4:3` / `3:4` / `16:10`，且只有 1K）。
   panorama 的 `aspectRatio` **固定为 `21:9`**：后端提交时**无条件**覆写
   （`CanvasGenerateSubmitService.PANORAMA_ASPECT_RATIO = "21:9"`）。`21:9` 是上面 5 条线路
   **唯一共同支持**的比例——`2:1` 只在 `gpt-image-2` 三条线路上存在，在
   `tencent::gpt-image-2-5` / `tencent::gpt-image-2-6` 上不可用（它们只声明 `21:9`）。
   因此 `--run`（含 `--dry-run --run`）时显式传非 `21:9` 的值（如 `--set aspectRatio=2:1`）
   会被 CLI 本地拒绝：`MOLIAI_ARG_INVALID`（退出码 2），文案
   「panorama 的 aspectRatio 固定为 21:9」，hint 提示删除该 `--set` 或改为 `21:9`；
   纯 `--dry-run` / `--explain` 不拦，不传则不报错，后端补 `21:9`。
   注意 `21:9` 是横版、`9:21` 是竖版，不可混用。
7. 三个 image 场景的预设（`layoutPreset`/`anglePreset`/`promptPreset`）会随请求提交，是后端认可的
   内容来源，因此**可以不给 `--prompt`**。
8. 报价：`--dry-run --run` 会先做一次预演（prepare，不建节点、不提交、不扣费）再报价，
   因此 `estimatedCost` 与真实扣费同口径，
   参数也与真实提交完全一致（含后端补齐的 quality/resolution 等）。
   实测 `tencent::gpt-image-2` + 4K 全景图约 **11 魔力值**；`tencent::gpt-image-2-6` + 4K
   （默认 `quality=medium`）约 **12.5 魔力值**，`tencent::gpt-image-2-5` + 4K（同默认档）约 **5.5 魔力值**
   （两者按后端价表的 4K/medium 档推导，非实测）；`qwen-image-2.1` 1K 约 **0.5**。
9. **`--set` 的取值在预演之后做参数契约校验**：不在模型合法档位内 → `MOLIAI_ARG_INVALID`（退出码 2）
   并列出可选档位；不存在的参数名同样被拒。走到这一步就不会产生报价、更不会提交，所以不必担心扣费。
   反例是 `--set quality=abc` 会被立刻拦下；正例如 `--set quality=max` 正常报价。
   这条校验只覆盖会真正预演的路径（`--dry-run --run` / 真实 `--run`）——纯 `--dry-run` 与 `--explain` 不做预演，
   因此也不做档位校验，只输出请求体预览。
   例外：后端会强制覆写的参数改由 CLI 提前拦——`panorama` 的 `aspectRatio` 固定 `21:9`，
   `--run`（含 `--dry-run --run`）时显式传非 `21:9` 会被本地直接拒绝（`MOLIAI_ARG_INVALID`，退出码 2，见第 6 条）；
   纯 `--dry-run` / `--explain` 不拦，不传则不报错，后端补 `21:9`。
10. **`--run` 的预检前移**：建节点之前依次完成 panorama 比例拦截、模型可见性、显式 `--set` 校验、
    参考素材装配、`prepare` 预检、参数契约校验、报价、预算闸门、余额预检，**预检拒绝时不新增节点或连线**。
    `--dry-run --run` 走同一段参考素材装配 / `prepare` / 契约校验 / 报价，但停在报价后输出并返回，
    不做 `--max-cost` 闸门与余额预检。它同样不单独跑「模型可见性」与「显式 `--set` 档位」这两道提前校验，
    但同样的判定会在预演之后的参数契约校验里执行（模型可见性是其中第一步），
    所以非法模型/档位仍会被拦，差别只在时机（一次 `POST prepare` 之后）与模型 key 口径（用归一化后的 key）。
    覆盖范围是「预检能发现的失败」（参数归一化冲突、模型无 schema 仅告警、能力缺失告警、超预算、余额不足）；
    **不覆盖**节点锁冲突、真实预扣失败、Worker 执行失败、预检后状态变化。建节点与建连线是两次独立 POST、
    都没有幂等键，建节点成功而建连线失败仍可能留下孤立节点，需 `node delete <id> --yes` 清理。
    另：`--dry-run --run` 是「不建节点、不建连线、不提交任务、不扣费」，**不是零写入**（源素材元数据缺失时
    `reference-media/prepare` 会登记一次 `media_objects`）。

## 超分（`derive super-resolution`：图片 / 视频）

1. **模式由源节点类型决定**：`image` → `super-resolution-image`；`video` → `super-resolution-video`；
   `super_resolution` 节点按 `superResolutionType` 判定。其它类型（text/audio/voice…）→ `MOLIAI_ARG_INVALID`。
2. 图片目标（二选一，必须给一组）：`--size 720p|1080p|2k|4k`（档位换算：目标短边取档位短边，
   长边按源宽高比换算，超 4096 等比缩到长边 4096），或 `--width`+`--height`（整数 1–4096）。
   `--size` 与 `--width/--height` 同时给 → `MOLIAI_ARG_INVALID`。
3. 视频目标：`--resolution 720P|1080P|2K|4K`，**大小写敏感**（写 `1080p` 本地即拒，退出码 2）；
   `--duration <秒>` 可选，只写节点 `duration`，**不改变计费时长**（后端自己解析源视频）。
4. **不降级校验必须由 CLI 做**：后端只校验 1–4096，**不校验目标大于源**，降级请求会正常受理并扣费。
   CLI 与网页端同口径：`min(target) > min(source)`，否则 `MOLIAI_ARG_INVALID`「目标分辨率必须高于源分辨率」。
   源节点缺 `mediaWidth`/`mediaHeight`（或 `mediaUrl` 为空、正在 uploading/generating）→ 直接拒绝。
5. **默认只建节点 + manual 连线（零扣费）**，`--run` 才提交生成。用户没明确要求时不要传 `--run`。
   视频超分按秒计费（720P 0.25 / 1080P 0.5 / 2K 1.0 / 4K 2.0 / 8K 8.0 每秒），**先 `--dry-run --run` 看价**。
6. **结果回写到 `targetNodeId`（不是新节点）**：`mediaUrl`/`mediaId`/`mediaWidth`/`mediaHeight`/
   `generationModel`/`superResolutionType`/`origin=ai_generated`。`--run` 完成后 CLI 从画布回读并输出
   `run.mediaWidth`/`run.mediaHeight`；`mediaUrl` 仍为空会有 warning（回写延迟），用 `node list --has-result` 核对。
7. **没有幂等键**（建节点/连线后端都不支持）：重复执行会产生重复节点/连线，需 `moliai node delete <id> --yes`。
   `--client-request-id`/`--operation-id` 只作用于 `/generate` 提交。
8. `--max-cost <n>` 在提交前拦（无法预估或超限 → `MOLIAI_BUDGET_EXCEEDED`，退出码 5，零提交）。
9. `moliai run <超分节点>` 仍然报 `MOLIAI_UNSUPPORTED`（run 的通用路径带不上 `sourceUrl`/目标尺寸）；
   要重跑超分就再执行一次 `derive super-resolution`（会产生新节点）。

## 涂鸦重绘（`derive image-edit`）

1. **`--doodle` 必须是「源图 + 涂鸦」的完整整图，不是 mask**。后端把它追加到参考图末尾，并在 prompt 前
   自动加固定前缀「对涂鸦区域重绘，涂鸦区域重绘后，去掉涂鸦。」；CLI 不重复加这段前缀。
2. `--doodle` 本地文件 → CLI 先按文件头解析宽高（PNG/JPEG/WebP）再走 multipart 上传
   `POST /canvases/{id}/upload-doodle`（后端对 image **强制要求 `width`/`height`**）；上限 200MB。
   `http(s)://` 开头的 `--doodle` 直接当完整 URL 用，不上传。
3. 源节点必须是 `image` 且有 `mediaUrl`；本地涂鸦图宽高与源 `mediaWidth`/`mediaHeight` 不一致时只给
   `DOODLE_SIZE_MISMATCH` 警告（**不阻断**，避免误伤「刻意改尺寸」的场景）。
4. **默认只建节点（`nodeType=image`）+ manual 连线（零扣费）**；`--run` 才提交，且 `--run` 必须给 `--model`。
   价格为模型定价（`wetoken::doubao-seedream-5-0-260128` = 2/张，`qwen-image::qwen-image-2.1` = 0.5/张）。
5. **结果回写到 CLI 预创建的 `targetNodeId`**（Worker 不另建节点）；`--dry-run` 时本地涂鸦图不会上传。
6. 建节点/连线/上传都没有幂等键：重复执行会产生重复节点/连线，需要手工清理。

## 视频编辑（`derive video-edit`）

1. **默认只预览 + 报价（零写入、零扣费）**：不加 `--run` 只打印 `estimatedCost` 与将要提交的请求摘要。
   **必须用户明确要求才加 `--run`**——720p 24 / 480p 12 魔力值每秒，10 秒 = 240 魔力值。
2. **永不传 `targetNodeId`**：传了 Worker 会走回写分支，结果节点没有 `derivationType=video_edit`。
   正确形态是 Worker 新建节点（`derivedFromNodeId=源节点`、`derivationType=video_edit`、
   `derivationOperationId=taskId`），CLI 提交后按 `derivationOperationId === taskId` 反查并输出 `resultNodeId`；
   找不到时如实告警返回 `null`（不伪造）。
3. `--ref <节点>`（可重复）+ `--ref-label <文本>`（可选，与 `--ref` 一一对应）→ `videoEdit.references[]`：
   `referenceId` 自动 `ref-1..N`，`mediaType` 按节点类型推导（image/video/audio），`url` 用节点 `mediaUrl`。
4. **`sourceExpectations` 必须与实际视频消费精确相等**：CLI 为「源视频 + 视频类 `--ref`」逐条
   `reference-media/prepare`（图片/音频 ref 不计入）；条数不对后端 409 `CANVAS_REFERENCE_SPEC_CONFLICT`。
5. `frameAnnotations` **恒为 `[]`**（CLI 不做帧标注，后端接受空数组）；`--duration` 不生效
   （后端 `remove("duration")`，输出与计费都跟随源视频），CLI 只回 `DURATION_IGNORED` 警告。
6. `--resolution` 只接受小写 `480p`/`720p`，`--run` 时必填；源视频时长必须 4–30.2 秒。
7. 报价口径：`generationMode=reference` + `ceil(源时长ms/1000)` 秒（与后端预扣同口径）；
   想只验证请求体合法而不花钱，用 `--run --max-cost 0.1`（走到 prepare 后被预算拦下，零提交零扣费）。

## 网格切图（`derive from-grid`）

1. **不扣费**：本地 ffmpeg 切图 → 逐张上传 → 建 N 个 `image` 节点 + N 条 `manual` 连线，没有 `--run`。
2. 源节点**必须是 `image`** 且 `mediaUrl` 非空；`--rows` / `--columns` 必填且 ≥1。
3. `--x/--y` 给**首个**结果节点坐标（都不给则按源节点右侧自动避让），其余按网格顺延（节点间距 40）。
4. `--gap <px>` 表示**源图格子之间本身有空隙**（不是结果节点间距）：CLI 先扣掉 `(count-1) * gap`
   再等分，间隔不进入产物。源图无间隔就别传（默认 0）。
5. 切图余数归最后一格（`gap=0` 时按边界取整），不丢像素也不重叠。
6. 节点/连线**没有幂等键**：重复执行会产生重复节点。中途失败时错误 `details.createdNodes` 列出已建节点
   （不自动回滚），核对后用 `moliai node delete --ids ... --yes` 清理。
7. 与分镜组的关系：切出来的图若要做分镜，再执行 `moliai storyboard create --from-nodes <切出的节点...>`；
   **没有** `storyboard create --from-grid`。

## 音视频分离 / 音频处理（`derive audio-separation` / `derive audio-process`）

1. **两个命令都不扣费**：本地 ffmpeg 处理完上传，只调事务端点创建节点 + 派生连线，
   后端没有计费分支，所以没有 `--run`、也不会提交生成任务。
2. **依赖本机 ffmpeg（CLI 不内置）**：解析顺序 `--ffmpeg` > `MOLIAI_FFMPEG` > PATH，都没有则显式报
   `MOLIAI_UNSUPPORTED` 并给出分平台安装命令。`moliai doctor` 的 `ffmpeg` 项能看到用的是哪一个（系统/指定）与版本；
   缺失时就别执行这两条命令（以及 `derive video-continuation --run`，它也要裁切视频），先让用户装系统 ffmpeg
   （macOS `brew install ffmpeg` / Ubuntu `sudo apt install ffmpeg` /
   Windows `winget install FFmpeg`，或从 https://ffmpeg.org/download.html 下载）。
3. `audio-separation <video节点>`：源必须是 `video` 或超分视频（`super_resolution` 且
   `superResolutionType=video`）且有 `mediaUrl`。一次产出**两个节点**（无声视频 + 分离音频）+ 两条派生连线。
4. `audio-process <audio节点>`：源必须是 `nodeType=audio`（`voice` 节点不是 `audio`，会被后端 400）。
   `--trim-start`/`--trim-end`（区间 ≥0.5 秒）与 `--speed`（0.1–4.0）**互斥且必须给一个**。
5. **变速是保调的**（`atempo` WSOLA）：只改时长、不改音高；倍率超出单级 0.5–2.0 时 CLI 自动串联多级。
   不要告诉用户「变速会变调」——实测 2 倍速后基频几乎不变。
6. **音频输出只能是 wav（PCM）**：后端上传白名单硬编码 `{wav, mp3}`，m4a/aac 会被 400 拒绝，
   而 mp3 编码器按许可证红线不使用。代价是体积大（约 1.4MB / 10 秒），大文件上传会更慢。
7. 分离音频的 `mediaId` 是后端硬校验（必须已登记为 `audio/*`），CLI 总是先上传再提交，不要手拼请求。
8. 幂等键 `--operation-id`（别名 `--client-request-id`），同键不同请求体 → 409；`--dry-run` 零写入，
   只输出下载/处理/上传/提交四步与坐标；`--keep-work-files` 保留本地中间产物便于排查。
9. 失败时本地工作目录会保留（成功才按 `--keep-work-files` 决定），`workDir` 字段回显路径。

### 遇到 ffmpeg 缺失（`MOLIAI_UNSUPPORTED` + 退出码 5）

音频派生、分镜拼接与网格切图都需要系统 ffmpeg，CLI 不内置。

1. 告诉用户具体缺什么（不要只说"失败了"）
2. 给对应平台的安装命令（错误 `hint` 里已有）：macOS `brew install ffmpeg` / Ubuntu `sudo apt update && sudo apt install -y ffmpeg` / Windows `winget install --id Gyan.FFmpeg`
3. 装完让用户跑 `moliai doctor` 验证（`ffmpeg` 项应为 `pass`）
4. **不要**跳过音频功能继续、**不要**自己下载二进制、**不要**自己编译

## 参数校验

- 有契约的模型：服务端严格校验。CLI 默认带 `X-Moliai-Strict-Validation: true`，缺必填参数或带未声明参数直接 400。
- 无契约的模型：CLI 用 `/api/user/models` 的 `capabilities` 本地校验；显式 `--set` 违规报 `MOLIAI_ARG_INVALID`（退出码 2），继承来的非法参数会被剔除并在 `warnings` 说明。
- **写错参数会报错并列出可选值**，例如 `参数 resolution 取值非法："4k"，可选值 "480p"/"720p"/"1080p"`。不要盲试组合；先 `moliai model <modelKey>` 看契约，或改 `--dry-run` 看 `parameters` 与 `paramValidation`。
- `count` 范围 1..4；`--wait` 上限 540 秒；`--deadline` 上限 86400 秒。
  **例外**：`voice design` / `voice clone` / `voice tts` 的 `--wait` 上限是 **90** 秒（缺省 90，`0` = 提交后立即返回）。

## 分镜组（`storyboard`：读 + 建组 + 改配置 + 成员操作 + 拼接输入 + 三种清理）

1. 读：`moliai storyboard list`（只列 `groupType=STORYBOARD`）/ `moliai storyboard show "<组名或 groupId>"`。
   输出里 `storyboard.rows` / `columns` 是网格，`slots[].index` 是槽位号（`members[].slotIndex` 才是成员序号），
   `slots[].nodeId=null` 表示空尾槽，`placeholder=true` 表示空图片占位（不参与拼接）。
2. 建：`--from-nodes <节点...>` 框选新建；`--from-group <普通组>` 原位转换（保留 groupId/名称/颜色/左上角）。
   两者互斥且必须给一个；`--add-nodes` 只能配 `--from-group`。
3. **先 `--dry-run`**：零改动预览成员顺序（`posY→posX→nodeId`）与自动布局推算（`columns=ceil(sqrt(n))`，
   `rows=ceil(n/columns)`，单成员固定 1×2）。确认后再去掉 `--dry-run`。
4. 建组端点**不接受名称/颜色**：`--name` / `--color` 会在建组成功后追加一次 PATCH，
   输出会带 `GROUP_LABEL_APPLIED_IN_SECOND_WRITE` 警告（属预期，不是错误）。
5. `expectedCanvasVersion` 必填，省略时 CLI 自动取当前画布版本；并发写入报 409 `MOLIAI_CONFLICT` 时重新读一次再试。
6. 成员准入：只接受 `image` / `nine_grid` / `three_view` / `portrait_texture` / `panorama_image`，
   以及 `super_resolution` 且 `superResolutionType=image`；已属任何编组的节点都不能再入组；上限 25。
7. 清理三选一（都**必须 `--yes`**，缺了是 `MOLIAI_CONFIRM_REQUIRED` 退出码 10，`details` 会列出成员与后果）：
   - `moliai storyboard dissolve "<组名>" --yes`：**解组** —— 组消失，**成员节点全部保留**为组外普通节点；
   - `moliai storyboard clear "<组名>" --yes`：**清空成员** —— 成员节点与组外关联连线**软删**，组与配置保留（空 STORYBOARD 组）；
   - `moliai storyboard to-normal "<组名>" --yes`：**转普通组** —— 槽位信息作废（`slotIndex` 置 NULL、9 个分镜配置清空），
     **成员节点仍在该组内**，之后可正常用 `group` 系列命令（含 `group delete`）。
8. **改配置用 `moliai storyboard config "<组名>"`**（`PATCH .../storyboard`）：
   - 网格 `--rows/--columns`（**必须成对**，`1..5`，`rows*columns >= 2`；1×1 直接拒绝）；
   - 单元格比例 `--ratio 16:9` 或 `--ratio-width 16 --ratio-height 9`（**二选一**）；
   - `--show-numbers` / `--no-show-numbers` / `--export 2K|4K` / `--bg "#RRGGBB"`；
   - `--move-to 100,200` = 组框**新原点**，组内全部成员同位移（不能单独缩放组框）。
   - **缩容会脱组**：容量 < 成员数时，后端按旧 `slotIndex` 保留前 N 个，其余变组外普通节点（**节点不删、图不丢**）。
     改网格前**先 `--dry-run`**，它会打印 `当前 N 个成员 → 新容量 M → 后 (N-M) 个会脱为普通节点：<名称…>`；
     真跑后在 `detachedNodeIds` 与 `warnings` 里同样能看到。把这条副作用如实告诉用户再执行。
   - **前后对照**：`--dry-run --diff` 的 `diff` 只含本次显式要改的配置项
     （`rows` / `columns` / `cellAspectRatio*` / `showNumbers` / `exportResolution` / `backgroundColor` / `frameX,frameY`），
     `changes` 只列真正变化的字段。`--diff` 不带 `--dry-run` → `MOLIAI_ARG_INVALID`。
9. **拼接前的基线用 `moliai storyboard stitch-inputs "<组名>"`**（只读、不推进画布版本）：
   `inputs` **只含有图成员**（零有图成员时是空列表，不是错误）；`config` 是冻结配置
   （拼接时原样回传 `inputSnapshot.config`，`inputCanvasVersion` 取输出的 `canvasVersion`）；
   `slots` 是全容量槽位（`nodeId=null` 空尾槽、`placeholder=true` 空图片占位不参与拼接）。
   `--out snapshot.json` 可把原始响应落盘。
   **真拼接是 `moliai storyboard stitch "<组名>" -o ./分镜.png`**：下载每格 → 本地 ffmpeg 合成
   （`contain` 缩放不拉伸 + 背景色 pad + 按 `cells[]` 的 `x/y` overlay）→ 上传 PNG → 登记结果节点。
   **只上传与登记、零扣费**。它依赖后端新增的 `cells[]` / `outputWidth` / `outputHeight`：
   旧构建返回空 → `MOLIAI_UNSUPPORTED`（不下载、不上传、不写画布）。空组 → 「分镜组没有可拼接的图」。
   后端输出尺寸是纯网格比例，与网页端观感可能有细微 gap/padding 偏差。
10. **成员操作（入组 / 补图 / 换位 / 拖出 / 跨组迁移 / 整组复制）**：
    - `add-node "<组名>" "<节点...>" --slot <n>`：**已有**图片节点入组（不复制节点、不写来源行、不建来源线）。
      满组自动扩容（优先加行，5×5 才拒）。多节点时逐个提交：每个节点**独立幂等键**、每次**重读画布版本**，
      所以多节点不能带 `--client-request-id` / `--expected-version`；节点依次落 `--slot, --slot+1, …`。
    - `fill "<组名>" --slot <n> -f <本地图片>`：上传后补到槽位（服务端**新建**成员节点，满组**不扩容**）。
      **先 `--dry-run`**：不上传、不调后端，只报插入位置 `finalIndex = min(slot, 成员数)` 与上传目标。
    - `move "<组名>" "<节点>" --from <n> --to <m>`：组内换位，**插入不是交换**：
      `[A,B,C,D]` 把 A 从 0 移到 2 → `[B,C,A,D]`（不是 `[C,B,A,D]`）。`--from` 必须等于真实槽位；
      传错本地直接报「该节点实际在 slot N（0 基）」。no-op 时输出 `changed=false`，画布版本不推进。
    - `detach "<组名>" "<节点>" --from <n> --x <n> --y <n>`：拖出组，**节点与连线保留**、后续槽位顺延压实。
    - `transfer "<来源组>" "<节点>" --from <n> --to-group "<目标组>" --slot <m>`：跨组迁移，两侧各自重排；
      目标组满自动扩容一格（5×5 才 409 且来源组零变更）。输出 `targetGroupId` 是**目标组**
      （后端 `result.groupId` 即目标组），并给出 `sourceMemberNodeIds` / `targetMemberNodeIds`。
    - `duplicate "<组名>" --offset-x <n> --offset-y <n> [--connections none|all] --yes`：整组复制。
      会新建 1 个组 + N 个节点，**必须 `--yes`**（缺失退出码 10）；`--connections` 默认 `none`。
      **`nodeIdMap` 方向是「新节点 ID → 源节点 ID」**（与普通组复制相反），CLI 会自校验方向。
    - 槽位语义提醒：`--slot` 对 `add-node`/`fill`/`transfer` 都是「插入位置」，**允许超过当前成员数但小于容量**
      （插到末尾）；`--from` 一律是 0 基真实槽位。
11. 分镜组不能用 `group delete`（本地 `MOLIAI_ARG_INVALID` 并指路 `storyboard dissolve`）；反过来
    `storyboard dissolve` 也不能删普通编组（指路 `group delete`）——不要互相替代。
12. 分镜组的拼接登记走 `storyboard stitch`（见第 9 条）；`storyboard create --from-grid` 不存在，
    网格切图属于画布派生：`moliai derive from-grid <image节点> --rows N --columns N`（见派生章节）。

## 声明式搭建（`apply`）

**一条命令把整张图搭好时的首选**：`moliai apply -f plan.json` 按计划文件幂等建节点 / 改参数 / 建编组 / 连线。
默认**不生成、不删除**；两个可选阶段各自有独立开关：

- `--run`（⚠️ **扣费**）：搭完按 `left` / `context` 依赖**拓扑顺序**提交生成，复用 `group run` 的骨架
  （6 秒节流 / `--max-cost` 预算闸门 / `--continue-on-error` / job 记录 / `--wait` 轮询）
- `--prune`（⚠️ **破坏性**）：删除**计划声明的编组内**、计划里没有的节点；必须 `--yes` 且计划必须有 `group`

```bash
moliai apply -f plan.json --dry-run --diff        # 只看差异（零写入、零扣费）
moliai apply -f plan.json --run --dry-run         # 搭建 + 生成报价（零扣费，先看总成本）
moliai apply -f plan.json --run --max-cost 10     # 搭建 + 生成（扣费；超预算整批零提交）
moliai apply -f plan.json --prune --dry-run       # 看会删哪些组内节点（零写入）
moliai apply -f plan.json --prune --yes           # 搭建 + 清理（删除，24h 可恢复）
```

1. **先 `--dry-run --diff`**：看 `diff.create` / `diff.update[].changes` / `diff.connect` / `diff.unchanged` / `diff.conflicts`。
   `conflicts` 非空时真实执行会直接 `MOLIAI_PLAN_INVALID`（整份拒绝、零写入），先把冲突清掉。
2. 计划格式：`{ "version": 1, "group": "组名"?, "nodes": [...] }`；节点字段
   `name`（必填，计划内唯一）/ `type`（必填）/ `x` / `y` / `upload`（相对计划文件目录）/ `prompt` /
   `content` / `set`（`model` 写 modelKey，其余合并进 modelParams）/ `left` / `context` /
   `editMode` / `fitMode` / `superResolutionType` / `promptPreset` / `layoutPreset` / `anglePreset` / `autoLink`。
   **未知字段会报错**，不要写计划里没定义的键。
3. **按名称对齐 + 幂等**：同名节点更新、缺失新建；同名多个 → 报错（不做任意择一）；`type` 不同 → 整份拒绝。
   重复执行同一份计划安全（不产生重复节点/连线、已有媒体的节点不重复上传、未声明字段不改动）。
4. `left` 与 `context` **都建 `manual` 连线**；想连上游的 text 节点必须 `"editMode": "ai"`（`direct` 文本不接受入线）。
   `{{Node "名称"}}` 占位符引用的节点必须能在计划内或画布上解析到，否则 `MOLIAI_PLAN_INVALID`。
5. 执行顺序固定：上传 → 建节点（含初始参数）→ 改已存在节点参数 → 建/复用编组 → 连线 →（`--run`）→（`--prune`）。
6. 中途失败**不自动回滚**：命令返回非 0，stdout 里 `executed` 是已完成步骤、`rollbackHints` 是可复制的撤销命令、
   `failed` 是失败步骤与原因。按 hints 逐条处理，并把 `failed` 与 traceId 原样报给用户，不要自行猜测已完成了多少。
7. `--run` 只生成「需要生成」的节点：`audio`/`super_resolution`/`depth_capture`/`voice`（`unsupported-type`）、
   计划声明 `upload`（`upload-node`）、正在生成（`already-generating`）、已有产出（`already-completed`/`has-media`）、
   直连文本（`direct-text`）都跳过，原因在 `run.skipped[].reason`。**看不到被跳过的节点就断言"已生成"是错的。**
8. `--run` 有依赖边时只能用 `--concurrency 1`；计划内依赖有环 → `MOLIAI_PLAN_INVALID`（在任何写入之前）。
9. `--prune` 的三重保护：`--yes` 必填（缺省退出码 10）、候选超过 `--max-nodes`（默认 20）**即使带 `--yes` 也拒绝**、
   `--dry-run` 只列清单。计划没有 `group` → 直接报错（**绝不默认整个画布**）。
   候选节点若被计划引用（`left`/`context`/占位符）会拒绝整次 prune——不要试图绕过。

## 破坏性操作

- `moliai node delete <nodeId>` **必须带 `--yes`**，否则 `MOLIAI_CONFIRM_REQUIRED`（退出码 10），`details` 里会列出将删除的节点。
- 批量删除用 `--where '<表达式>'` 或 `--ids a,b`（与位置参数三选一，混用 `MOLIAI_ARG_INVALID`）；命中数超
  `--max-nodes`（缺省 20）同样要 `--yes`。**先 `--dry-run` 确认命中范围**，`--where` 命中 0 个会报错而不是静默成功。
- 删除后 24 小时内可恢复：按输出里的 `restoreHint` 调 `POST /canvases/{canvasId}/node-deletions/{id}/restore`（CLI 无 `node restore` 子命令）。
- 向用户确认前，先把 `details` 里的节点名称/类型如实报出来。
- `moliai connection delete` 同样必须 `--yes`。要能恢复就用 `--ids`（批量端点幂等 + 返回 `deletionOperationId`，24 小时内 `moliai connection restore <opId>`）；单条 `DELETE` 非幂等且普通连线不返回恢复操作 id。
- `moliai task cancel <taskId>` **执行时必须带 `--yes`**；它不退预扣费，确认前先把 `details.status` 与退费说明报给用户。想看会取消什么先加 `--dry-run`（不需要 `--yes`）。
- `moliai group delete <groupId>` **默认只解组**（节点全部保留，无恢复入口）；`--with-members --yes` 才会连成员节点与连线一起删（24 小时内 `moliai group restore <restoreOperationId>`）。同样必须 `--yes`。
- 分镜组（`groupType=STORYBOARD`）三个破坏性操作**必须用 `storyboard` 子命令**，语义别混：
  - `dissolve` = **组没、节点留**；`clear` = **组在、节点软删**；`to-normal` = **组降级成普通组、节点留在组里**。
  - 三者都不需要网页端操作，也不要写临时脚本直接调 HTTP。
  - 普通编组的写操作对分镜组仍会被本地拒绝（`MOLIAI_UNSUPPORTED`），只有 `group update` 改名称/颜色可用。
- `group update` / `connection update` 支持 `--dry-run --diff`：本地算前后对照、零写入、零请求（除一次画布详情 GET），
  输出 `{ mode: "dry-run", ...ids, diff: { before, after, changes } }`；改名称/颜色/编组框/连线样式前先看 `changes`。

## 易错点

1. **续写要控制剧情就必须加 `--prompt`**：`moliai derive video-continuation` 省略 `--prompt` 时提交**空串**，
   模型自行接续——用户说「接着往下拍，人物要转身」这类需求，不传就实现不了。省略且 `--run` 只给 warning，
   不报错，很容易以为是模型没理解。反过来显式 `--prompt ""` 会报 `MOLIAI_ARG_INVALID`：要省略就整个不传。
2. **批量删连线用 `--ids ... --canvas <id>`，不要把画布写在位置上**：
   `moliai connection delete --ids a,b <canvasId> --yes` 会把画布当成 `connectionId`，报「目标方式只能选一种」。
   正确写法 `moliai connection delete --ids a,b --canvas <canvasId> --yes`。同一原因适用于所有变参命令
   （`node delete --ids` / `node duplicate <id...>` / `group create <节点...>` / `group merge <组...>` 等），
   画布一律用 `--canvas`；固定参数命令（`node list <canvasId>`）的位置参数写法照旧可用。
3. **`--prompt` 里不要手写 `<mention>`**：CLI 不自动插入也不展开，原样透传给后端；后端会把 `<mention>`
   编译成 `@视频N` 引用，定位不到直接 400。需要引用画布素材时写描述性文字，不要手拼 `<mention>` 标签。
4. **`--ref-*` 的素材必须先在画布上有节点承载**：`upload` 只返回 `storageKey` / `mediaId`，不建节点。
   直接 `moliai run ... --ref-image <storageKey>` 会在**任何 prepare 请求之前**报 `MOLIAI_ARG_INVALID`（退出码 2），
   `message` 列出全部未锚定的引用、`details.unanchored` 给 `{ kind, reference }`。正确做法：
   `moliai node create "<名>" -t image --x 0 --y 0 --media-url <storageKey> --media-id <mediaId>` 让节点承载该素材，
   之后 `--ref-*` **仍传同一个 `storageKey`**（参数取值是 storageKey / CDN 地址，不是节点名或节点 id）。
   没有跳过开关，`--dry-run` 同样失败。⚠️ 这条约束**只作用于 CLI，不是安全边界**：直接调后端生成接口仍可绕过。
5. **「没写 `duration` 也能跑」不等于免费**：video 生成缺 `duration` 时 CLI 按参数契约 `default` 补齐并给 warning，
   报价也按补齐后的值算（例如 seedance 从 2 变 10）。补的是计价与提交口径，不是「免费」；要别的时长显式
   `--set duration=<秒>`。契约没声明默认值时直接 `MOLIAI_ARG_INVALID`，不会给偏低报价。
6. **上报问题用 `moliai feedback`，不要手抄现场**：
   `moliai feedback --symptom "<现象>" --steps "..." --command "<当时执行的命令>" --yes` 会自动附带脱敏后的
   `doctor` 诊断、本机日志（最近 2MB）与 `traceId`。非 TTY 环境必须传 `--symptom` 与 `--yes`；
   `--no-logs` / `--no-diagnostics` 可关闭（`--no-logs` 与 `--log <path>` 互斥）。日志正文不会上屏，
   也不要把日志整段贴进聊天/工单。
7. **`canvas copy` 没有幂等键，`canvas rename` 的 409 也不会自己重试**：
   `moliai canvas copy` 每次执行都会在源项目里新建一张副本（无 `clientRequestId`、后端无持久化幂等），
   超时 / 断连 / 5xx / 成功但响应缺字段时**结果未知**——先 `moliai canvas list --project <源projectId>`
   核对有没有新副本（不知道 `projectId` 就先 `canvas show <源canvasId>` 取，不要猜），别直接重发；
   也不要把「命令报错」当成「没复制」。成功回执若 `sourceCanvasId` 与请求的源不一致、或新 `canvasId`
   等于源 id，同样按「回执不可信、结果未知」处理。
   `moliai canvas rename` 读到版本后被别人改过会报 409 `CANVAS_VERSION_CONFLICT`（退出码 9），
   CLI 不自动重读重发：先 `moliai canvas show <canvasId>` 看最新名称与版本，确认意图后再重新执行
   （本命令**没有** `--expected-version`，版本由 CLI 自己读）。2xx 但回执缺字段也是结果未知（`details.outcome = "unknown"`），
   同样先 `canvas show` 核对。
   两者都是写请求，全局 `--retry` 对它们无效。
   `canvas copy` 的明确拒绝不用重试：源画布正在生成（`generationStatus=generating` 或有待提交生成状态）时后端写守卫
   直接返回 **404**（CLI 报 `MOLIAI_NOT_FOUND`，不区分「不存在」与「生成中不可写」，也不会开始复制）；只读画布
   （`readOnly=true` 或主体画布）与没有归属项目的历史画布同样是 404；
   源画布含续写（video continuation）节点时返回 **409 `CANVAS_REFERENCE_MEDIA_CHANGED`**。等条件满足再提交。
   源数据本身结构引用破损（引用不存在的节点 / 编组）时后端**整笔失败（5xx）并回滚**，不是 409 / 422，别当「等条件满足再试」。
   副本里节点的 `taskId` 一律清空，voice 进行中的 operation 字段也重置；「最近一次语音结果」的 `latestSpeechTaskId`
   属于来源记录，保留但不代表副本有活动任务。副本的节点 / 连线 / 编组都是**全新 id**。
   `--name` 省略（或 `null`）才由后端生成「源名 + `- 副本`」；显式空白名 CLI 本地就拒（`MOLIAI_ARG_INVALID`），
   别用空白代替省略。
8. **`run` 受理成功不等于草稿已保存**：响应 `nodeConfigSync` 只有 `status="synced"` 才算保存成功；
   `conflict` 表示画布在你提交期间被改过，**用户的新值保留**、本次草稿没写入；`failed` / `unknown` 都**不影响已受理的任务**。
   `nodeConfigSync=null` 要结合 `data.deduped` 判断，不能一律当配置失败：`deduped=true` 且显式 `null` 是幂等重放不写草稿的
   **预期**（无 warning）；响应缺该字段、或 `deduped` 为 `false`/`null` 且显式 `null`，才报 `NODE_CONFIG_SYNC_NOT_REPORTED`
   （未报告、未保证保存，同样不影响任务）；回执结构不合法仍按 `unknown` + `NODE_CONFIG_SYNC_INVALID` 处理。
   继续正常 `wait` / 查结果，**不要重发 `run`（会重复扣费）**，也不要取消退款；出现未知或告警时先 `moliai task get` /
   `moliai jobs show` 核对，确认前不重发收费 POST。只有用户关心「下次打开节点是否还带这次的 prompt / 模型 / 参数」时
   才需要提示他手动核对。`run --where` / `group run` 的 `succeeded[]` 成员各自带 `nodeConfigSync` 与 `deduped`，`failed[]` 不补 `deduped`，汇总 warnings 不妨碍整组其余成员。
9. **分享有两个反直觉点**：`canvas share show` 的 `isOwner=true` 只说明你是项目 owner，**不代表分享开着**
   （关闭后 owner 自己仍可访问）；`enable` 新建链接**不会撤销旧链接**，旧链接继续有效到各自 `expiresAt`，
   `expiresAt` 是最近创建且仍有效的那条链接的截止（按 `createdAt DESC` / `id DESC`），不是全项目截止；`activeLinkCount` 是当前有效链接数量。验证码只在 `enable` 的写回执里出现一次，CLI 不保存，
   丢了只能重新生成；`disable` 是**项目级**撤销全部有效链接及授权，重复关闭返回 `revokedLinkCount=0`。

## 任务取消（`task cancel`）

1. `moliai task cancel <taskId> --yes`，端点 `DELETE /api/tasks/{taskId}`。**执行必须 `--yes`**（缺失退出码 10，`details` 给状态与退费说明）。
   先预演用 `--dry-run`：回显 `{ dryRun, taskId, status, cancellable, message }`，零写请求、不需要 `--yes`。
   批量用 `--where '<选择器>'`：同样支持 `--dry-run`；**命中 0 个是正常空集**（`matched: 0` + warning，退出码 0），不是参数错误。
2. 后端**只有 `queued` / `processing`** 会被真正取消；其它状态后端返回 200 + `cancelled=false`（no-op），
   CLI 视为失败 `MOLIAI_CONFLICT`（退出码 9）——已完成/已失败任务不能"取消"。
3. 取消成功后状态是 `failed` + `errorCode=TASK_CANCELLED`（**没有** `cancelled` 状态），`currentStatus` 如实回传。
4. **不退预扣费**：`refunded` 恒为 `null`（后端不返回退费信息，不要编造 true/false）。告诉用户钱不会自动退。
5. 不要为了验证而启动新任务再取消——取消不退费，等于白烧一次成本。

## 长任务

- `--wait` 默认 90 秒，**视频经常不够**（实测 268 秒）。正确做法是**提交即返回 + 分轮 wait**，不要提高 `--wait` 硬等——Agent 单条命令 120 秒会先把进程杀掉。
- `run` 拿到 taskId 的那一刻就把 `jobId`/`taskId` 写进 stderr（`[run] 已提交 taskId=... jobId=...`）和作业文件，之后被中断也能接续。
- 未完成时 `run` 返回 `done: false` + `next: moliai wait <jobId>`（退出码 0，不是失败）。
- 接续：`moliai wait <jobId> --max 60`，每轮至多 90 秒；`done:false` 时 `next` 指回自己，照它继续调。
  一次等所有活跃任务用 `moliai wait --all-active`；**没有活跃任务时是退出码 0 + 空集**（不是失败）。
- 跨会话找回：`moliai jobs --active`（当前画布）/ `moliai jobs --all`（=`--everywhere`）/ `moliai jobs show <jobId>`。目录没绑画布时 `moliai jobs` 会报 `MOLIAI_NOT_BOUND`，hint 会提示加 `--all`——不需要先绑画布。
- **提交结果未知时先 `moliai jobs recover`**（`run` 的 POST 已发出但回执没到手、进程被杀时记录停在 `submitting`）：省略 intentId 只列本地待恢复项（不联网）；`jobs recover <intentId>` 只按 `clientRequestId` 回查 `GET /tasks`，**零 POST、绝不重发**——唯一命中才转 `accepted` 并补建 job（之后 `wait` / `download --task` 可用），0 条 / 多条 / 查询失败保持 unknown 并给 `next`。记录的环境（`baseUrl`）与账户（`userId`）必须与本次一致，`account.source=none` / `userId=null` 直接拒绝；`-c <canvasId>` 只缩小查找范围，`--take-over-stale` 只在确认没有别的进程恢复时用。
- 并行 Agent 区分作业：提交时带 `--label <文本>`（或 `MOLIAI_AGENT_LABEL`），之后 `moliai jobs --label <文本>` 只看自己的。
  ⚠️ 这是**作业标签**（只写本地作业记录），与「连线标签」（`connection create --label`）和
  「参考素材别名」（`derive video-edit --ref-label`）不是一回事，别指望它出现在画布上。
- 提交/准备阶段就失败的尝试会落一条 `status=failed`、`taskId=null` 的作业记录（`jobs show` 给
  `SUBMIT_FAILED` 警告，`wait` 直接报 `MOLIAI_TASK_FAILED`）；这类节点用 `group run --rerun-failed` 重跑。
- 任务失败退出码 6；超过 `--deadline`（默认 3600）退出码 7；被中断退出码 130/143。
- 轮询要有上限与间隔（2 秒间隔，上限 90 秒一轮），不要无限重试；收到用户中断立即停止并如实汇报当前阶段与 jobId。

## 完成通知（`--notify`）

作业到达终态时通知一次，两种粒度：

- **单节点**（`run <node>` / `wait` / `extract` / `derive * --run`）：该作业到达终态时通知一次
- **批量**（`group run` / `run --where --execute` / `apply --run`）：**整批结束发一条汇总**
  （20 个节点 = 1 条，正文如 `[group run] 18 成功 / 2 失败（耗时 320 秒）`）。逐节点明细看命令输出的
  `succeeded[]` / `failed[]` / `skipped[]`，事后用 `moliai jobs` / `jobs show <jobId>`

`--dry-run` 或未加 `--run`（如 `derive video-edit` 默认只预览）时不会触发，只给 `warnings` 说明。

形态：

- `--notify desktop`：系统通知（Windows Toast / macOS / Linux `notify-send`）
- `--notify 'cmd:<本地命令>'`：执行本地命令，作业事实由环境变量提供（**不要**把值拼进命令字符串）

单节点变量：

| 变量 | 含义 |
|---|---|
| `MOLIAI_JOB_ID` / `MOLIAI_TASK_ID` / `MOLIAI_NODE_ID` | 作业 / 任务 / 节点 id（缺失为空串） |
| `MOLIAI_STATUS` | 终态：`completed` / `failed` / `paused` / `dismissed`（批量：有失败=`failed`，否则 `completed`） |
| `MOLIAI_MEDIA_URL` | 产物地址（无产物为空串） |
| `MOLIAI_ELAPSED_SECONDS` | 耗时（秒；批量=整批耗时） |
| `MOLIAI_JOB_LABEL` | 作业标签（`--label` / `MOLIAI_AGENT_LABEL`） |

批量汇总额外变量（`MOLIAI_BATCH_*`）：

| 变量 | 含义 |
|---|---|
| `MOLIAI_BATCH_SCOPE` | 命令标识：`group run` / `run --where` / `apply --run` |
| `MOLIAI_BATCH_SUCCEEDED` / `MOLIAI_BATCH_FAILED` / `MOLIAI_BATCH_SKIPPED` | 成功 / 失败 / 跳过节点数 |
| `MOLIAI_BATCH_ELAPSED_SECONDS` | 整批耗时（秒，与 `MOLIAI_ELAPSED_SECONDS` 同值） |
| `MOLIAI_BATCH_JOB_IDS` | 本次提交的 jobId，逗号分隔 |
| `MOLIAI_BATCH_FAILED_NODES` | `nodeId:errorCode` 逗号分隔 |

- 批量模式下 `MOLIAI_JOB_ID` / `MOLIAI_TASK_ID` / `MOLIAI_NODE_ID` / `MOLIAI_MEDIA_URL` **恒为空串**
  （不是「不设置」：空串能让你用 `-n` / `-z` 稳定判断，也不会把 shell 里的旧值误读成本次作业）
- **只在终态触发一次**：`run --wait 0` 时作业还在跑，输出里会是 `NOTIFY_SKIPPED`；改用 `moliai wait <jobId> --notify ...` 接续
- 通知失败/超时（10 秒）只给 `NOTIFY_FAILED` / `BATCH_NOTIFY_FAILED` / `NOTIFY_DESKTOP_UNAVAILABLE` 警告，
  **不改作业结果与退出码**；遇到这个警告不要当作业失败
- 不做第三方 webhook（飞书等由服务端统一实现），**不要让用户在 CLI 里塞 webhook 凭据**

## 失败处理

- 先读 stderr 错误信封的 `error.code` 与 `error.hint`，不要只看退出码。
- 退出码：2 参数/绑定/模型选择，3 认证授权，4 网络或限流，5 配额与本地环境，6 任务失败，7 超时，8 登录超时，9 状态冲突（409），10 需确认。
- 409 报 `MOLIAI_CONFLICT`：按 hint 重新读取最新数据后重试（支持 `--expected-version` 的命令可省略该参数；`canvas rename` 没有该选项，版本由命令内部读取），**不要**当成 bug 去反馈。
  **例外一：`run` / 批量 `run` 的 `CANVAS_TARGET_NODE_GENERATION_IN_PROGRESS`（目标节点有生成保护）不要直接重发。**
  CLI 已按 `details.taskId` 只读查过一次任务状态（`details.conflictTask`；查询失败时是 `details.conflictTaskLookupError`，
  原始 `serverCode` / `traceId` 保留）。该任务可能是**本次请求已被受理**——`conflictTask` 非空就先 `moliai task get <taskId>`
  核对归属，一致就 `moliai task watch <taskId>` 等到终态、`moliai download --task <taskId>` 取产物（批量模式落的是
  `taskId=null` 的失败尝试，`moliai wait` 对它直接报错，用不上）；只有确认是别人的任务占着节点才等它结束/取消后换新
  `--client-request-id` 再提交。
  409 本身**不能**证明本次任务已创建或未创建；`details.taskId` 为空时不要执行 `task get`，只有本次请求侧确实带了
  `clientRequestId` 才用它配合 `traceId` 核对（`moliai task list --client-request-id <id>`）；`details` 里没有
  `clientRequestId` 不能反推「请求没带幂等键」（服务端可能未回填），两边都没记录时保留 `taskId` / `traceId`
  请服务端核对，确认前不重发、不手工补建任务。
  `extract` 撞同一互斥时是 `MOLIAI_ARG_INVALID`（退出码 2）+ `details.runningTaskId`，语义相同：先核查再重试。
  **例外二：`voice design` / `voice clone` / `voice tts` 的 409 不要直接重提**——上一次提交可能已经建了任务、预扣了费，
  先 `moliai task list` / `moliai voice state` 核查再决定（见「音色」节第 6 条）。
- 参数与环境类错误不重试，按 hint 修正后重跑；网络/限流可有限次退避重试。
- 不静默兜底：不换模型、不删参数、不跳过失败步骤来"让它跑通"。未知错误码直接停止并向用户说明。
- 需要上报给后端时用 `moliai feedback --symptom "<现象>" --yes`：自动附带脱敏后的 `doctor` 诊断与本机日志（`~/.moliai/logs/`，只写文件不污染 stdout）。不要在反馈或聊天里贴 token / KEY / `credentials.json` 内容。

## 环境变量

`MOLIAI_BASE_URL`（后端地址覆盖，优先级低于 `--base-url`）、`MOLIAI_TOKEN`（覆盖本地凭据，必须同时设 `MOLIAI_BASE_URL`）、`MOLIAI_ACCOUNT`（本次进程使用的账号：userId / 昵称 / 账号 id；优先级低于 `--account`、高于凭据文件里的 defaultAccount；匹配不到直接报错并列出可用账号，不回退默认）、`MOLIAI_CANVAS`（当前画布）、`MOLIAI_CONFIG_DIR`（配置目录）、`MOLIAI_CDN_DOMAIN`（受信 CDN 域名）、`MOLIAI_AGENT_LABEL`（作业标签默认值，优先级低于 `--label`）、`MOLIAI_MAX_COST`（成本上限，优先级低于 `--max-cost`）、`MOLIAI_JOBS_DIR`（作业记录目录）、`MOLIAI_WEB_URL`（前端站点地址，`login web` 的授权页与 `canvas share` 的分享链接共用；优先级低于 `--web-url`；只接受 https 或 loopback http；未设置时 `login web` 打印待访问地址、分享命令的 `shareUrl=null`，`enable` 写前必须先有合法地址）、`MOLIAI_JSON_NO_ESCAPE`（`1`/`true` = 关闭 Windows 下 JSON 的 `\uXXXX` 转义；`0`/`false`/不设 = 转义；其它取值报 `MOLIAI_ARG_INVALID`）。

`MOLIAI_ACCOUNT` 与 `MOLIAI_TOKEN` **互斥**：同时设置会直接报 `MOLIAI_ARG_INVALID`（直接给的令牌无法对应本地账号）——要指定账号就别设 `MOLIAI_TOKEN`，要直接用令牌就别指定账号。

切环境优先用 `moliai env use <url>`，不要长期依赖 `MOLIAI_BASE_URL`——环境变量会盖过默认环境，容易让人误判当前用的是哪个环境。

**没有 `MOLIAI_PROJECT`**：项目 id 只能来自 `-w/--workspace` 或 `canvas use` 写入的目录绑定。
