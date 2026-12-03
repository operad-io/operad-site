---
description: dev.json 和 dev 插件：它的命令、reviewer、worker 与 pool、用量和结束结果。
---

# dev.json 和 dev 插件 {#devjson-and-the-dev-plugin}

`dev` 插件在仓库上运行计划和任务。它的项目设置在 `.operad/dev.json` 中；它的命令及作用见下面各节。客户端可以修改的设置见 [config.json](config.md#settings-from-a-client)。

## 一个任务如何从需求走到合并 {#how-a-task-goes-from-request-to-merge}

一个需求变成一个计划，计划里有若干任务，每个任务都走同一条路径。你在两处参与：确认计划时，以及合并时。

```text
plan -> tasks (draft) -> confirm -> ready -> code -> test -> review -> you merge -> main
                                               ^       |        |
                                               +-------+--------+  rework
```

1. **计划和任务。** 计划是一个需求（`operad dev plan add`，或者[在 bot chat 中请求这项修改](chats-and-bots.md#ask-for-a-change)，确认随后会在那里显示）。其中每个任务有一份 brief，也就是给 worker 的说明（`operad dev task add`）。任务可以用 `--after` 等另一个任务。`operad dev:confirm <plan>` 把计划里处于草稿的任务变成 ready；`operad serve` 调度的就是已确认的计划。新计划的 auto 级别是 `run`：确认之后，`serve` 不需要别的步骤就会启动其中的任务，每个任务在合并时仍然会等你。想手动启动任务的仓库，在 `.operad/dev.json` 中设置 `"autoDefault": "off"`。
2. **启动。** `serve` 启动 ready 的任务，数量受仓库的 `concurrency` 和各个 pool 的上限限制。在默认的 `workIn` 为 `worktree` 时，每个任务有自己的 git worktree 和分支，所以任务之间、任务与你自己的检出之间互不影响；设为 `branch` 时，它在你的文件夹中得到一个分支（见[任务在哪里工作](#where-a-task-works)）。
3. **编码。** 一个 worker 通过 pool 从 `workers` 中选出，带着 brief 在任务的 worktree 里运行并提交。worker 的模型不可用时，可以把工作交给它的 `fallback`。
4. **测试。** `gate.commands` 里的命令在这次提交上运行。失败的测试会先单独再跑一次，用来区分不稳定的测试和真正的失败。
5. **评审。** reviewer 读改动并写一份报告。达到 `reviewer.fixLevel`（默认 `major`）的意见会让评审不通过。如果某次 attempt 的 work 留下了 `changed the main checkout: <files>` 这一行，dev 自己会对其中指名的每个文件给出一条 major 发现，不论 reviewer 是否报告了它。
6. **返工。** 测试失败或评审不通过，任务会被退回给 worker，最多 `maxAutoRework` 次（默认 `2`）。超过之后任务就等你处理。
7. **等你处理。** 通过测试和评审的任务会在 `operad pending` 里以 `ready to merge` 等待，可用的操作有 `dev:merge`、`dev:reject`、`dev:rework`、`dev:reverify` 和 `dev:cancel`。需要人介入的情况下任务也会等待：评审有意见、gate 失败、达到返工上限、worker 没有新增提交。worker 自己的提问，例如它的 harness 发出的权限请求，也是一个 pending 项；`allow_once` 或 `reject_once` 回答它，同一个 worker 继续。
8. **合并和清理。** `dev:merge` 把验证过的提交放到 main 上（按 `integration.style`），运行 `integration.keyCommands`，然后推送到 remote（没有 remote 的仓库改为移动它本地的 main 分支）。接着清理会删除任务的 worktree 和分支。同一个仓库的任务一次只集成一个。如果 remote 拒绝推送，什么都不会写入，任务带着一条说明继续等待。

每一步都有记录：`operad history <task>` 显示运行了什么、测试或评审发现了什么、你选了什么。进程已死的运行会从它最后记录的步骤重新开始。计划可以在没有你的情况下走得更远：`operad dev:auto <plan> --level merge` 会在测试通过后合并已评审的工作，`--level run` 不需要你就会启动计划里的任务，但每个任务在合并时仍然会停下来等你，`--level off` 则在每次启动和合并时都等你。`autoDefault` 为新计划设置这个级别（默认 `run`）；已经创建的计划保留它的级别。

各部分的键见下面几节：[仓库和它的 worker](#the-repository-and-its-workers)、[gate 和它的检查](#the-gate-and-its-checks)、[开发、评审、集成和清理](#work-review-integration-and-cleanup)，以及 [flow 和它们的 stage](#flows-and-their-stages)。

## 从命令行 {#from-the-command-line}

同样的路径也可以在仓库中的终端里输入完成。`request.md` 存放需求，`task.md` 存放任务的 brief。

```sh
operad init                 # create the home and check the plugins; quiet about those not set up
operad plugin enable dev    # only for a home made earlier with dev off; also turns on pool and shell
operad dev repo add .       # register this repository
operad dev plan add --slug hello --title "Add a greeting" < request.md
operad dev task add --plan P-0001-hello --slug greet --title "Print the greeting" < task.md
operad dev:confirm P-0001-hello   # its tasks may start now
operad serve                # run the loop; it starts them, and each one waits for you at the merge

operad pending              # what waits for you
operad dev:merge T-0001-greet --yes
```

不确定 `.operad/dev.json` 里该写什么？让你的 bot 运行 [Setup Dev](setup-prompt.md)：它读取仓库、提议这个文件，在你批准之前什么也不写。

## 任务在哪里工作 {#where-a-task-works}

`.operad/dev.json` 中的 `workIn`（“Work in”）设置工作在哪里进行。两个值是 `branch`（“A branch in this folder”）和 `worktree`（“A separate worktree”，默认值）。它和 `concurrency` 一起构成四个台阶；你一次上一个台阶，`dev.json` 中的检查命令保持不变。

| Step | `workIn` | `concurrency` | What you do |
|---|---|---|---|
| 1 | `branch` | 1 | 只 chat：仓库上的 chat 在你的文件夹中、在当前检出的分支上工作，不打开 `work/chat-<id>` 分支。 |
| 2 | `branch` | 1 | 启动任务。每个任务在你的文件夹中得到一个新分支；flow 在那里运行，一次一个任务。 |
| 3 | `worktree` | 1 | 把 `workIn` 设为 `worktree`。每个任务有自己的文件夹，一次一个。 |
| 4 | `worktree` | 2 或更多 | 提高 `concurrency`：同时运行几个任务，如本页其余部分所述。 |

设为 `branch` 时：

- 你的文件夹有未提交的改动时，任务拒绝启动，并指出这些文件。请先提交或把它们放到一边。
- 任务的分支在你的文件夹中创建，worker 的改动提交在它上面。检查和评审仍然在一个单独的 gate 文件夹中针对该提交运行，评审报告写在那里，而不是写在你的文件夹中。是否进行评审只取决于 flow 有没有评审 stage。检查失败不会在你开始时所在的分支上留下提交；merge 把提交带到该分支上，并把你的文件夹切换回去。
- `dev.json` 在一次 attempt 开始时读取一次，这次读取的内容在整个 attempt 中保留，因为在此期间文件夹处在任务的分支上。
- 等你处理、可以 merge 或已暂停的任务会一直占用你的文件夹，直到它被 merge、取消或拒绝，所以不会启动第二个任务。被拒绝或取消的任务会把你的文件夹放回你开始时所在的分支，并保留任务的分支。
- 当任务占用你的文件夹时，仓库上的 chat 以只读方式回复，并说明原因。任务工作期间不要自己编辑这个文件夹：它是一个共用的文件夹，没有什么能把你的改动和 agent 的改动区分开。
- 设为 `branch` 时，大于 1 的 `concurrency` 会被拒绝；消息会说明该改哪一个。

要从 `branch` 升到 `worktree`，等到没有任务在运行或占用该文件夹，再修改 `workIn`。要退回，等到没有任务在运行、也没有任务的文件夹留下，再重新设为 `branch`。`Setup Dev` 不会问：已有 `dev.json` 的 git 文件夹保持它现在的工作方式（没有设置 `workIn` 的文件按 `worktree` 工作），没有 `dev.json` 的文件夹得到 `branch`，并且它会说明怎样切换。在你批准之前，在那个 chat 里要求 bot 用另一种方式，就会改变这份提议。两种方式下 `pool` 插件都保持打开。

## 没有 git 的文件夹 {#a-folder-without-git}

文件夹不需要 git，电脑也不需要 git 程序，就可以被添加（`operad dev repo add`、app 或 [Setup Dev](setup-prompt.md)）或在其中 chat。这样的文件夹按原样添加：`.operad/dev.json` 就地工作，不指定 remote。chat 在文件夹本身中回答，可以修改它的文件；它不打开单独的文件夹，因为那需要 git。此时 bot 不会问任何关于 git 的事。

只有创建任务才需要 git。当你在没有 git 的文件夹中、在没有 git 的电脑上，或在还没有 commit 的 git 文件夹中要求创建任务时，创建会被拒绝，并用一行说明缺了什么，bot 会提出[在这里设置 git](chats-and-bots.md#set-up-git-here)：需要时它帮你安装 git，先显示 `.gitignore` 和文件列表，经你批准后做第一个 commit。之后该文件夹有了 git，处在一个没有 remote 的分支上，如上面的 `branch` 台阶所述，任务继续进行。位于另一个 git 仓库内的文件夹不能单独添加：拒绝时会指出应改为添加的那个仓库的文件夹。你的 home 文件夹和磁盘根目录不能做第一个 commit。

## 创建计划或任务 {#creating-a-plan-or-a-task}

客户端在仓库上用 `dev:plan` 操作创建计划，在计划上用 `dev:task` 操作创建任务，方式与 `dev:chat` 创建 chat 相同。`dev:plan` 接受一个 `title`、一个可选的 `slug`、作为其备注的需求，以及从仓库的 flow 中选出的 `flow`，`default` 排在最前；它在创建计划之前要求确认。`dev:task` 接受一个 `title`、一个可选的 `slug`、作为其备注的 brief、同样的 `flow`，以及 `after`，即该计划中任意数量的任务。省略的 slug 取自标题。两者运行的代码与 `operad dev plan add` 和 `operad dev task add` 相同，所以它们用命令自己的话进行校验和拒绝；命令行仍然用这些命令创建它们。

## `.operad/dev.json` 的所有键 {#every-operaddevjson-key}

仓库的 `dev.json` 是 JSON；schema 是 `packages/dev/dev.schema.json`。
文件缺失时使用下面的默认值。每个 step 和每次 scheduler 轮询都会重新读取该文件；当文件变得无效时，最后一份有效的设置继续生效，`operad pending` 会为该仓库显示一项（见 [当 `dev.json` 无效时](#when-devjson-is-not-valid)）。错误的值会被拒绝，并在前面带上字段路径，例如 `workers.claude.fallback: ...`。

既没有写 `worker` 也没有写 `workers` 的文件使用一个 worker，它的 `use` 是 home 的 `config.json` 中启用、且它的 agent 在这台机器上的第一个 harness，顺序为 `claude`、`pi`、`codex`（agent 在机器上指它的命令在 `PATH` 上或写在它的设置中，或 home 中有 operad 自己的 pi；只写了 agent 自己名字的 `claude` 或 `pi` 的 `command` 不算）；一个都没有时，用启用的第一个。省略 `reviewer.use` 的文件使用同一个 harness。没有启用任何 harness 时，两者都是 `pi/agent`。

### 仓库和它的 worker {#the-repository-and-its-workers}

| 键 | 类型 | 默认值 | 允许的值 | 何时生效 | 错误的值 |
|---|---|---|---|---|---|
| `dev.$schema` | string | 不存在 | `https://operad.io/schemas/dev.schema.json` 或其他 schema URL | 只有编辑器会读取 | 忽略 |
| `dev.name` | string | 未设置 | 非空文本 | 读取文件时；它与设置一起保存，但不会为已注册的仓库改名 | 拒绝：`name: must be a non-empty string` |
| `dev.remote` | string | 仓库有名为 `"origin"` 的 remote 时为它，否则没有 | 一个 git remote 名称；没有 remote 的仓库不写它，这时它以本地的 main 分支为基础，不抓取也不推送任何东西 | 抓取、推送或清理任务分支时 | 拒绝：`remote: must be a non-empty string` |
| `dev.mainBranch` | string | `"main"` | 一个分支名 | 任务分支开始以及合并 main 时 | 拒绝：`mainBranch: must be a non-empty string` |
| `dev.worktreeRoot` | string | `".operad-worktrees"` | 仓库内的相对路径 | 创建或读取 worktree 时 | 拒绝：`worktreeRoot: must be relative to the repository` 或 `worktreeRoot: must stay inside the repository` |
| `dev.worktrees` | string | 未设置 | `worktreeRoot` 的旧名称；`worktreeRoot` 不存在时读取 | 读取文件时 | 拒绝，使用相同的两条消息，其中指明 `worktrees` |
| `dev.concurrency` | integer | 未设置：只由各 pool 的数量决定其上限 | `1` 或更大 | 下一次 scheduler 轮询；正在运行的任务不会被停止 | 拒绝：`concurrency: must be a positive integer` |
| `dev.sandbox` | string | 未设置 | 任意字符串；保留它是为了让旧文件仍然有效 | 从不；该值被忽略 | 忽略 |
| `dev.worker` | object | 既没有写 `worker` 也没有写 `workers` 时为 `{ "use": <default harness>, "args": [] }` | 下面的键；不允许与 `workers` 同时出现 | 读取文件时 | 拒绝：`worker: cannot be set together with workers; use one or the other` |
| `dev.worker.use` | string | 上面所说的默认 harness（没有启用时为 `pi/agent`） | step 名称 `<plugin>/<step>` | worker step 开始时 | 拒绝：`worker.use: must be a non-empty string` |
| `dev.worker.args` | array of strings | `[]` | 传给该 step 的参数 | worker step 开始时 | 拒绝：`worker.args: must be an array of strings` |
| `dev.worker.wallTimeSecs` | number | 未设置 | 大于 `0` | worker step 开始时 | 拒绝：`worker.wallTimeSecs: must be a positive number of seconds` |
| `dev.worker.stallSecs` | number | 未设置 | 大于 `0` | worker step 开始时 | 拒绝：`worker.stallSecs: must be a positive number of seconds` |
| `dev.workers` | object | 不存在：即上面的那一个 `worker` | worker 名称到 worker 对象；至少一个 | 读取文件时 | 拒绝：`workers: must be an object`、`workers: must define at least one worker`，或该 worker 自己的字段错误 |
| `dev.workers.<name>` | object | 无 | 下面的键；`use` 必填 | worker step 开始时 | 拒绝：`workers.<name>: must be an object` 或 `workers.<name>: is not a worker field` |
| `dev.workers.<name>.use` | string | 必填 | `<plugin>/<step>`，例如 `claude/agent` | worker step 开始时 | 拒绝：`workers.<name>.use: must be a step name such as claude/agent` |
| `dev.workers.<name>.args` | array of strings | `[]` | 传给该 step 的参数 | worker step 开始时 | 拒绝：`workers.<name>.args: must be an array of strings` |
| `dev.workers.<name>.count` | integer | `1` | `1` 或更大 | 下一次 scheduler 轮询；正在运行的任务保留它们的位置 | 拒绝：`workers.<name>.count: must be an integer of 1 or more` |
| `dev.workers.<name>.wallTimeSecs` | number | 未设置：harness 自己的限制 | 大于 `0` | worker step 开始时 | 拒绝：`workers.<name>.wallTimeSecs: must be a positive number of seconds` |
| `dev.workers.<name>.stallSecs` | number | 未设置：harness 自己的限制 | 大于 `0` | worker step 开始时 | 拒绝：`workers.<name>.stallSecs: must be a positive number of seconds` |
| `dev.workers.<name>.fallback` | string | 未设置 | `workers` 中的另一个 worker；不能是它自己，也不能是已有自己 fallback 的 worker | worker 的模型不可用时 | 拒绝：`workers.<name>.fallback: "<name>" cannot fall back to itself`、`... is not a worker in workers` 或 `... already has a fallback` |
| `dev.pools` | object | 一个名为 `default` 的 pool，按书写顺序包含所有 worker | pool 名称到非空的 worker 名称列表 | 读取文件时；`dev` 需要名为 `default` 的 pool | 拒绝：`pools: must be an object`、`pools: must define at least one pool`、`pools.<name>: must be a non-empty list of worker names` 或 `pools: needs a pool named "default", the one the dev flow uses` |
| `dev.pools.<name>` | array of strings，或 object | `pools` 不存在时为一个 `default` pool | worker 名称；每个都必须存在于 `workers`；或 `{ "workers": [...], "concurrency": n }` | 下一次 scheduler 轮询 | 拒绝：`pools.<name>[<i>]: "<worker>" is not a worker in workers`、`pools.<name>.workers[<i>]: ...`、`pools.<name>.concurrency: must be an integer of at least 1` 或 `pools.<name>.<key>: is not a pool setting` |
| `dev.pools.<name>.workers` | array of strings | 对象形式下必填 | worker 名称，按选取空闲 worker 的顺序排列 | 下一次 scheduler 轮询 | 拒绝：`pools.<name>.workers: must be a non-empty list of worker names` |
| `dev.pools.<name>.concurrency` | integer | 未设置：各 worker 的 `count` 之和 | `1` 或更大；把该 pool 正在运行的任务数限制在该总和以下 | 下一次 scheduler 轮询 | 拒绝：`pools.<name>.concurrency: must be an integer of at least 1` |
| `dev.workerBrief` | string | `".operad/worker-brief.md"` | 一个 Markdown 文件的路径；文件缺失时使用内置的四行 brief | work step 构建 worker 提示时 | 拒绝：`workerBrief: must be a non-empty string` |
| `dev.skills` | array of strings | `[".agents/skills"]` | 该仓库的 chat 使用的 skill 目录：每个路径相对于仓库且在仓库之内，可以是带有 `SKILL.md` 的目录、其直接子目录各带有一个这种文件的目录，或一个 `.agents` 目录，它的 `skills` 目录按后一种方式读取；直接位于其中的每个 skill 都会被读取，包括之后添加的；`[]` 关闭它们 | 仓库 chat 的每次回复时；chat 只读时从主克隆读取，有了 worktree 之后从它的 worktree 读取；任务的 worker 得不到它们 | 拒绝：`skills[<i>]: must be relative to the repository` 或 `skills[<i>]: must stay inside the repository` |
| `dev.prepare` | array of strings | `[]` | shell 行，在每个 checkout 创建或移到新提交之后、step 使用它之前运行，并在合并移动了主克隆之后于主克隆中运行 | 创建或移动 checkout 时 | 拒绝：`prepare: must be an array of command lines` 或 `prepare[<i>]: must be a non-empty string`；失败的行会让该 step 以 `prepare failed` 失败（在主克隆中则记录在任务的 Changes 里，合并保持有效） |

### gate 和它的检查 {#the-gate-and-its-checks}

| 键 | 类型 | 默认值 | 允许的值 | 何时生效 | 错误的值 |
|---|---|---|---|---|---|
| `dev.gate` | object | `{ "commands": [], "commandTimeoutSecs": 1800 }` | 下面的键 | 检查开始时 | 拒绝：`gate: must be an object` 或 `gate.<key>: is not a gate setting` |
| `dev.gate.commands` | array | `[]`：不运行任何检查 | 一行 shell，或一个检查命令对象 | 检查 step 开始时 | 拒绝：`gate.commands: must be an array of commands` 或该命令自己的错误 |
| `dev.gate.commandTimeoutSecs` | number | `1800` | 大于 `0` 秒 | gate 命令开始时 | 拒绝：`gate.commandTimeoutSecs: must be a positive number of seconds` |
| `dev.gate.stallSecs` | number | 未设置：没有停滞限制 | 大于 `0` 秒 | gate 或 integration 关键命令运行期间 | 拒绝：`gate.stallSecs: must be a positive number of seconds`；命令在这么长时间内没有任何输出就会被停止，并以原因 `stall` 失败，它的最后几行交给 worker |
| `dev.gate.places` | integer | 未设置：该仓库没有限制 | `1` 或更大 | 检查寻找位置时 | 拒绝：`gate.places: must be an integer of 1 or more` |
| `dev.check` | object | `{ "rerun": 1, "flakyTask": 2 }` | 下面的键 | 判定失败的检查时 | 拒绝：`check: must be an object` 或 `check.<key>: is not a check setting` |
| `dev.check.rerun` | integer | `1` | `0` 或更大；`0` 表示关闭 rerun | 检查行列表失败时；超时从不 rerun | 拒绝：`check.rerun: must be zero or a positive integer` |
| `dev.check.flakyTask` | integer | `2` | `0` 或更大；`0` 表示关闭该提议 | 某个测试仅在 rerun 时通过时 | 拒绝：`check.flakyTask: must be zero or a positive integer` |
| `dev.check.flakyPlan` | string | 未设置：dev 使用计划 `flaky-tests`（标题 `Flaky tests`） | 一个计划 id | 提议 flaky-test 任务时 | 拒绝：`check.flakyPlan: must be a plan id`；已完成或已取消的计划会让 dev 改用 `flaky-tests` |
| `dev.check.loadLimit` | number | 未设置：核心数 | 大于 `0`，一个 1 分钟平均负载 | 检查超时或被外部杀掉时 | 拒绝：`check.loadLimit: must be a positive number` |
| `dev.check.flakyLoadLimit` | number | 未设置：核心数的两倍 | 大于 `0`，一个 1 分钟平均负载 | 某个测试失败后在 rerun 时通过时 | 拒绝：`check.flakyLoadLimit: must be a positive number` |

测试主机是 home 的设置，不是 `dev.json` 的：`dev.testHost`（一个 ssh 目标）和 `dev.testSlots`（在它上面同时运行多少个检查），在 [config.json](config.md#dev) 中。gate、integration 或 rerun 命令以 `OPERAD_CHECK_HOST` 和 `OPERAD_CHECK_SLOTS` 的形式得到它们；`serve` 自己的环境中显式设置的变量优先。当某个仓库的检查命令使用 `scripts/remote-check.sh`，而 `dev.testHost` 和 `serve` 环境中的 `OPERAD_CHECK_HOST` 都没有指明主机时，`serve` 在启动时向日志写入一行，该仓库得到一个 pending 项，它的 Overview 会说明这些命令在本机运行。见 [Checks](checks.md)。

### 检查命令 {#a-check-command}

同样的对象可以出现在 `gate.commands`、`integration.keyCommands` 和 flow 的 `test` stage 中。

| 键 | 类型 | 默认值 | 允许的值 | 何时生效 | 错误的值 |
|---|---|---|---|---|---|
| `gate.commands`, `integration.keyCommands`, `flows.<name>.stages.commands` | string 或 object | 写出的地方必填 | 一行 shell，或带有 `run` 和可选 `failed` 的对象 | 该检查运行时 | 拒绝：`<path>[<i>]: must be a string or an object` 或 `<path>[<i>].<key>: is not a command setting` |
| `gate.commands.run`, `integration.keyCommands.run`, `flows.<name>.stages.commands.run` | string | 必填 | 非空的 shell 行 | 该检查运行时 | 拒绝：`<path>[<i>].run: must be a non-empty string` |
| `gate.commands.failed`, `integration.keyCommands.failed`, `flows.<name>.stages.commands.failed` | object | 不存在：适用顶层的 `check.rerun` | 下面的键 | 仅当该行以非零状态退出时 | 拒绝：`<path>[<i>].failed: must be an object` |
| `gate.commands.failed.match`, `integration.keyCommands.failed.match`, `flows.<name>.stages.commands.failed.match` | string | 在 `failed` 中必填 | 恰好带一个捕获组的正则表达式，逐条日志行匹配 | 该检查行失败时 | 拒绝：`<path>[<i>].failed.match: must be a valid regular expression` 或 `... must have exactly one capture group` |
| `gate.commands.failed.rerun`, `integration.keyCommands.failed.rerun`, `flows.<name>.stages.commands.failed.rerun` | string | 在 `failed` 中必填 | 含有 `{name}` 或 `{pattern}` 的命令 | 该检查行失败时 | 拒绝：`<path>[<i>].failed.rerun: must contain {name} or {pattern}` |
| `gate.commands.failed.max`, `integration.keyCommands.failed.max`, `flows.<name>.stages.commands.failed.max` | integer | `10` | `1` 或更大 | 该检查行失败时 | 拒绝：`<path>[<i>].failed.max: must be a positive integer`；失败数超过 `max` 时，检查不经 rerun 直接失败 |
| `gate.commands.failed.stress`, `integration.keyCommands.failed.stress`, `flows.<name>.stages.commands.failed.stress` | string | 不存在：flaky-test 任务的 brief 中没有命令 | 一个命令；`{name}`、`{pattern}` 和 `{file}` 会被替换 | dev 为仅在 rerun 时通过的测试提议任务时 | 拒绝：`<path>[<i>].failed.stress: must be a non-empty string` |
| `gate.commands.failed.rule`, `integration.keyCommands.failed.rule`, `flows.<name>.stages.commands.failed.rule` | string | 不存在：使用 dev 自己的那句话 | 仓库内一个文本文件的路径 | dev 为仅在 rerun 时通过的测试提议任务时 | 拒绝：`<path>[<i>].failed.rule: must be a path inside the repository` |

`{name}` 会被替换为经 shell 引用的测试名，`{pattern}` 会被替换为它的经 shell 引用的锚定正则表达式。在 `stress` 中，`{file}` 是经 shell 引用的测试文件，dev 不知道时则为空。使用 `failed` 的检查，对那一行不使用 `check.rerun`。

当某个测试仅在 rerun 时通过的次数足够多（`check.flakyTask`）时，dev 提议的任务的 brief 使用其 `match` 找到该失败的那一行的 `failed` 设置：摘录是 `match` 找到的那一行以及它之前的行（日志中的第一处匹配）；`stress` 给出“Reproduce it”命令，brief 还会要求给出运行次数来代替 `<N>`；`rule` 指向一个文件，其文本就是仓库对 flaky 测试的规则。没有 `stress` 时，brief 中没有命令。没有 `rule`，或文件缺失或为空时，brief 写的是："A test that failed and then passed on rerun is a bug until shown otherwise. Do not raise a timeout or add a retry inside a test to make it pass."。该任务没有 area。见 [Checking a change](checks.md)。

仅因测试运行到超时而失败的检查，通常会等待机器空闲，再次运行，如果发生两次就等待人处理。有一个例外：当失败的测试单独运行（它的 `failed.rerun` 命令）时再次超时，并且该次运行期间的负载低于 `check.flakyLoadLimit`（默认是核心数的两倍），责任就不在机器。改动会作为失败退回给 worker，其说明中写明该测试，说它 "timed out at 30 s when run alone under load 3 on 10 cores"，并给出日志路径。在测试主机上运行的检查使用该主机的负载并写出主机，例如 "under load 3 on 16 cores on hai@host"；读不到主机的负载时，按机器空闲来判定。只在高于该限制的负载下出现的超时，或单独运行时能通过的测试，仍按原来的方式处理。

### work、review、integration 和清理 {#work-review-integration-and-cleanup}

| 键 | 类型 | 默认值 | 允许的值 | 何时生效 | 错误的值 |
|---|---|---|---|---|---|
| `dev.work` | object | `{ "wrapUpAt": 0.85 }` | 下面的键 | work step 开始时 | 拒绝：`work: must be an object` 或 `work.<key>: is not a work setting` |
| `dev.work.wrapUpAt` | number | `0.85` | 大于 `0` 且小于 `1` | work step 用掉其时间限制的这一比例时 | 拒绝：`work.wrapUpAt: must be a number above 0 and below 1` |
| `dev.reviewer` | object | 下面的 reviewer 默认值 | 下面的键 | review step 开始时 | 拒绝：`reviewer: must be an object` 或 `reviewer.<key>: is not a reviewer setting` |
| `dev.reviewer.use` | string | 上面所说的默认 harness（没有启用时为 `pi/agent`） | step 名称 `<plugin>/<step>` | 评审开始时 | 拒绝：`reviewer.use: must be a non-empty string` |
| `dev.reviewer.args` | array of strings | `[]` | 传给该 step 的参数 | 评审开始时 | 拒绝：`reviewer.args: must be an array of strings` |
| `dev.reviewer.firstArgs` | array of strings | 未设置 | 一次 attempt 的首次评审的参数 | 一次 attempt 的首次评审开始时 | 拒绝：`reviewer.firstArgs: must be an array of strings` |
| `dev.reviewer.first` | object | 未设置 | 下面的键；设置的值在首次评审中取代 reviewer 自己的值 | 一次 attempt 的首次评审开始时 | 拒绝：`reviewer.first: must be an object` 或 `reviewer.first.<key>: is not a first review setting` |
| `dev.reviewer.first.use` | string | `reviewer.use` | 一个 step 名称 | 首次评审开始时 | 拒绝：`reviewer.first.use: must be a non-empty string` |
| `dev.reviewer.first.args` | array of strings | `reviewer.args` | 传给该 step 的参数 | 首次评审开始时 | 拒绝：`reviewer.first.args: must be an array of strings` |
| `dev.reviewer.first.timeoutSecs` | number | `reviewer.timeoutSecs` | 大于 `0` 秒 | 首次评审开始时 | 拒绝：`reviewer.first.timeoutSecs: must be a positive number of seconds` |
| `dev.reviewer.first.stallSecs` | number | `reviewer.stallSecs` | 大于 `0` 秒 | 首次评审开始时 | 拒绝：`reviewer.first.stallSecs: must be a positive number of seconds` |
| `dev.reviewer.fallback` | object 或 object 列表 | 未设置 | `use` 和可选的 `args`，或按顺序尝试的一组这样的对象；主 reviewer 不可用时使用。某个 fallback 不可用或没有写出报告时，运行列表中的下一个 | 评审发现主 reviewer 不可用时 | 拒绝：`reviewer.fallback: must be an object`、`reviewer.fallback: must not be an empty list`、`reviewer.fallback.use: must be a non-empty string`（列表时为 `reviewer.fallback[1].use`）或 `reviewer.fallback.<key>: is not a fallback setting` |
| `dev.reviewer.fallback.use`、`dev.reviewer.fallback[i].use` | string | 必填 | 一个 step 名称 | fallback 评审开始时 | 拒绝：`reviewer.fallback.use: must be a non-empty string`（列表的第 `i` 项为 `reviewer.fallback[i].use`） |
| `dev.reviewer.fallback.args`、`dev.reviewer.fallback[i].args` | array of strings | `[]` | 传给该 step 的参数 | fallback 评审开始时 | 拒绝：`reviewer.fallback.args: must be an array of strings`（列表的第 `i` 项为 `reviewer.fallback[i].args`） |
| `dev.reviewer.timeoutSecs` | number | `600` | 大于 `0` 秒 | 评审开始时 | 拒绝：`reviewer.timeoutSecs: must be a positive number of seconds` |
| `dev.reviewer.stallSecs` | number | 未设置：harness 自己的限制 | 大于 `0` 秒 | 评审开始时 | 拒绝：`reviewer.stallSecs: must be a positive number of seconds` |
| `dev.reviewer.fixLevel` | string | `"major"` | `critical`, `major`, `minor` | 评审被评级时 | 拒绝：`reviewer.fixLevel: must be "critical", "major" or "minor"`；`review.json` 中的值优先 |
| `dev.reviewer.followups` | boolean | `true` | `true` 或 `false` | 评审通过但带有未使其失败的发现时 | 拒绝：`reviewer.followups: must be true or false` |
| `dev.reviewer.retrySecs` | number | `120` | 大于 `0` 秒 | 模型不可用后，评审或 worker 的 run 等待再次运行时；这个设置以 reviewer 命名，但 work step 也使用它 | 拒绝：`reviewer.retrySecs: must be a positive number of seconds` |
| `dev.reviewer.maxFileDiffBytes` | integer | `200000` | `1` 或更大 | 构建评审提示时 | 拒绝：`reviewer.maxFileDiffBytes: must be a positive integer`；更大的文件会被省略并列出 |
| `dev.reviewer.maxDiffBytes` | integer | `1000000` | `1` 或更大 | 构建评审提示时 | 拒绝：`reviewer.maxDiffBytes: must be a positive integer`；整个被删除的文件按名称和行数列出，更大的改动会在 reviewer 启动之前使评审失败 |
| `dev.integration` | object | `{ "style": "merge", "keyCommands": [], "batch": 1 }` | 下面的键 | integrate step 开始时 | 拒绝：`integration: must be an object` 或 `integration.<key>: is not an integration setting` |
| `dev.integration.style` | string | `"merge"` | `merge`, `squash` | 已验证的提交被放到 main 上时 | 拒绝：`integration.style: must be "merge" or "squash"` |
| `dev.integration.keyCommands` | array | `[]` | 检查命令 | 构建 integration 候选时 | 拒绝：`integration.keyCommands: must be an array of commands` 或该命令自己的错误；失败会把任务退回给 worker |
| `dev.integration.batch` | integer | `1`：一次一个任务 | `1` 或更大 | 下一个 integration 轮次开始时 | 拒绝：`integration.batch: must be a positive integer` |
| `dev.hooks` | object | 下面的清理命令 | 下面的键 | 清理运行时 | 拒绝：`hooks: must be an object` 或 `hooks.<key>: is not a hook setting` |
| `dev.hooks.afterMerge` | array of strings | 五条命令：移除 worktree、prune、删除本地分支、删除远程分支 | 在仓库根目录运行的 shell 行，已设置 `OPERAD_TASK` 和 `OPERAD_WORKTREE` | 合并之后运行清理时 | 拒绝：`hooks.afterMerge: must be an array of strings` 或 `hooks.afterMerge[<i>]: must be a non-empty string`；失败会被记录，但不会让任务失败 |
| `dev.maxAutoRework` | integer | `2` | `0` 或更大 | 自动 rework 即将开始时 | 拒绝：`maxAutoRework: must be zero or a positive integer`；超过则等待人处理 |
| `dev.workIn` | string | `"worktree"` | `branch`（A branch in this folder）、`worktree`（A separate worktree） | 任务开始时 | 拒绝：`workIn: must be "branch" or "worktree"`；`"branch"` 与大于 1 的 `concurrency` 或合计超过 1 的 worker 一起出现时会被拒绝，消息会说明该改哪一个。`branch` 仓库一次只运行一个任务 |
| `dev.autoDefault` | string | `"run"` | `off`, `run`, `merge` | 新建计划时 | 拒绝：`autoDefault: must be "off", "run" or "merge"` |
| `dev.retry` | object | `{ "environmentWaitMinutes": 60 }` | 下面的键 | 某个 step 因任务自身工作之外的原因失败时 | 拒绝：`retry: must be an object` 或 `retry.<key>: is not a retry setting` |
| `dev.retry.environmentWaitMinutes` | integer | `60` | `1` 或更大的分钟数 | step 等待缺少的东西时 | 拒绝：`retry.environmentWaitMinutes: must be a positive integer` |

### flow 和它们的 stage {#flows-and-their-stages}

仓库自己的 flow 在 [flow 和它们的 stage](#flows-and-their-stages) 中说明。`flows` 不存在时使用内置的 `default` flow。

客户端不用碰这个文件就能读取和修改这些 flow：`operad settings --repo <name>` 列出 `dev.flowList`，即仓库的每个 flow，带有它的来源（`dev.json`、`typescript` 或 `built-in`）、它的 stage（`dev.json` flow 或内置的 `default`，后者的 stage 带着仓库的 `worker`、`reviewer` 和 `gate` 设置）或它的 step（TypeScript flow），或者 dev 拒绝某个 TypeScript 文件时给出的原因。当 `dev.json` 完全无法读取时，列表保留一个 `dev.json` 条目，它的 `refused` 就是原因，与 TypeScript flow 和内置 flow 并列。`operad settings set dev.flows.<name> '<flow JSON>' --repo <name>` 保存一个 `dev.json` flow（`null` 移除它；`dev.flows` 一次设置全部）。dev 会先检查整个文件：它的 schema、下面的规则，以及是否与 `.operad/flows` 中某个 TypeScript flow 重名。拒绝时会打印 dev 的原因，文件保持不变。同样的名称也可以通过 HTTP 使用（[Settings](http.md#settings)）。

| 键 | 类型 | 默认值 | 允许的值 | 何时生效 | 错误的值 |
|---|---|---|---|---|---|
| `dev.flows` | object | 不存在：内置的 `default` flow | flow 名称到 flow 对象 | 计划或任务开始该 flow 的一次 run 时 | 拒绝：`flows: must be a JSON object`、`flows: a flow needs a non-empty name` 或该 flow 自己的错误 |
| `dev.flows.<name>` | object | 无 | 只有 `stages` | 该 flow 的任务开始时 | 拒绝：`flows.<name>: must be a JSON object` 或 `flows.<name>.<key>: is not a flow setting` |
| `dev.flows.<name>.stages` | array | 必填 | 至少一个 stage；其中至少一个必须是 `test`、`review` 或 `human` | 该 flow 的任务开始时 | 拒绝：`flows.<name>.stages: must be an array of stages` 或 `flows.<name>.stages: needs at least one test, review or human stage` |
| `dev.flows.<name>.stages.stage` | string | 必填 | `code`, `test`, `review`, `human`（旧的 `work` 和 `check` 仍可加载） | 到达该 stage 时 | 拒绝：`flows.<name>.stages[<i>].stage: must be "code", "test", "review" or "human"` |
| `dev.flows.<name>.stages.use` | string | `code` 用仓库的 worker，`review` 用 `reviewer.use` | 一个 step 名称 | 该 stage 开始时 | 拒绝：`flows.<name>.stages[<i>].use: must be a non-empty string` |
| `dev.flows.<name>.stages.args` | array of strings | worker 或 reviewer 自己的参数 | 传给该 step 的参数 | 该 stage 开始时 | 拒绝：`flows.<name>.stages[<i>].args: must be an array of strings` |
| `dev.flows.<name>.stages.pool` | string | `default` | `pools` 中的一个 pool 名称（仅限 `code` stage） | code stage 开始时，以及用于运行中任务的上限 | 拒绝：`flows.<name>.stages[<i>].pool: no pool named "<pool>" in pools` |
| `dev.flows.<name>.stages.workerBrief` | string | 未设置：仓库的 `workerBrief` | 相对于仓库的文件路径（绝对路径或仓库之外的路径会被拒绝），从主克隆读取；其文本为该 stage 取代仓库的 worker brief（`brief` 仍会追加） | code stage 开始时 | 文件缺失时拒绝：`flows.<name>.stages[<i>].workerBrief: <path> does not exist` |
| `dev.flows.<name>.stages.commit` | boolean | `false`：worker 自己提交 | `true`：worker 以 done 结束后，dev 把 worktree 中留下的所有改动（已跟踪和未跟踪的，遵守 `.gitignore`）提交到任务分支，提交信息为 `<task id>: <task title>`；没有可提交的内容也没关系。它在测试之前运行。用于其 sandbox 不能写 `.git` 的 worker | code stage 结束时 | 拒绝：`flows.<name>.stages[<i>].commit: must be true or false` |
| `dev.flows.<name>.stages.brief` | string | 未设置 | 追加到 worker 提示之后的额外指示 | code stage 开始时 | 拒绝：`flows.<name>.stages[<i>].brief: must be a non-empty string` |
| `dev.flows.<name>.stages.beforeAttempt` | string | 未设置：worktree step 的 merge 继续有效 | `merge-main`, `none` | code stage 运行之前 | 拒绝：`flows.<name>.stages[<i>].beforeAttempt: must be "merge-main" or "none"` |
| `dev.flows.<name>.stages.commands` | array | `gate.commands` | 检查命令 | test stage 开始时 | 拒绝：`flows.<name>.stages[<i>].commands: must be an array of commands` 或该命令自己的错误 |
| `dev.flows.<name>.stages.rerun` | integer | `check.rerun` | `0` 或更大 | 检查行列表失败时 | 拒绝：`flows.<name>.stages[<i>].rerun: must be zero or a positive integer` |
| `dev.flows.<name>.stages.later` | array of strings | 未设置：`reviewer` 的参数 | 一次 attempt 中首次之后每次评审的参数 | 之后的评审开始时 | 拒绝：`flows.<name>.stages[<i>].later: must be an array of strings` |
| `dev.flows.<name>.stages.grading` | string | 未设置：该 flow 自己的名称 | `.operad/review.json` 中的一项 | 评审被评级时 | 拒绝：`flows.<name>.stages[<i>].grading: must be a non-empty string`；缺失的项回退到 `default` |

一个 image flow：使用另一个 worker pool，有自己的 brief，由 dev 替它们提交，有一次测试，没有 review stage。

```json
{
  "flows": {
    "image": {
      "stages": [
        { "stage": "code", "pool": "image", "workerBrief": ".operad/image-brief.md", "commit": true },
        { "stage": "test" },
        { "stage": "human" }
      ]
    }
  }
}
```

某种 stage 不允许的字段会被拒绝，消息为 `flows.<name>.stages[<i>].<key>: is not a stage setting`。`human` stage 除 `stage` 之外没有其他字段。

## `review.json` {#reviewjson}

### 为什么需要 `review.json` {#why-reviewjson-exists}

reviewer 会报告发现，每条发现有一个严重程度：`critical`、`major` 或 `minor`。当某条发现达到所选级别时，评审失败。`review.json` 是仓库写下这些内容的地方：三个级别各自的含义、reviewer 评级时遵循的额外规则，以及使评审失败的最低级别，可以针对某一个 flow，也可以针对全部 flow。它不改变 reviewer 被要求查看的内容，也不会启动评审；`dev` 插件在评审需要时读取它。没有该文件的仓库不会得到评级文本，级别由 `dev.reviewer.fixLevel`（默认 `major`）设定。

### `review.json` 的评级如何工作 {#how-reviewjson-grading-works}

1. review stage 用 `grading` 指定自己的条目；没有指定时，条目就是该 flow 自己的名字。该条目逐字段合并到 `default` 之上：`levels` 按级别合并，`rules` 整体替换。
2. `dev` 读取仓库中的 `.operad/review.json` 并检查它。无效的文件会使 review step 失败，并指明该文件；不会去猜一个评级。
3. 评审 prompt 带有一个 "Grading" 部分，逐字包含 `levels` 的文本和 `rules`，让 reviewer 用仓库自己的说法评级。
4. reviewer 把报告写到 gate worktree 中 `.operad/review/` 下的一个新文件（见 [reviewer 在哪里写它的报告](#where-the-reviewer-writes-its-report)）。`dev` 检查该报告，并在 store 中保留自己的副本。
5. 报告中的每条发现都有一个严重程度。修复级别是该 flow 条目的 `fixLevel`，没有则取 `default` 的。两者都没有设置时，取 `dev.reviewer.fixLevel` 与 `review.json` 中为任何 flow 设置的每一个 `fixLevel` 之中最严格的那个，这样评审的评级绝不会比仓库在任何地方提出的要求更宽松。
6. 当一条发现的严重程度等于或高于修复级别时，它才计数，顺序为 `critical`、`major`、`minor`。
7. 没有计数发现的评审通过。有计数发现的评审失败，失败信息把每一条列为 `<file>:<line> <severity>: <summary>`；任务回到 worker 或进入等待，如[从需求到合并的路径](#how-a-task-goes-from-request-to-merge)中所述。
8. 低于修复级别的发现不会使评审失败；它作为一条备注保留在任务上。

`.operad/review.json` 保存 reviewer 读取的评级，以及使评审失败的最低级别的发现。它逐字段回退到 `default`。该文件在 review step 需要时读取；[评审一节](#reviewjson)说明 reviewer 如何使用它。

<!-- schema: review.schema.json -->
```json
{
  "default": {
    "levels": {
      "critical": "A wrong result, data loss, a security hole or a broken build.",
      "major": "A defect a person would notice, or a missed requirement.",
      "minor": "A style or naming problem."
    },
    "rules": ["Do not ask for changes the task did not ask for."],
    "fixLevel": "major"
  },
  "flows": {
    "quick": { "fixLevel": "critical" }
  }
}
```

| 键 | 类型 | 默认值 | 允许的值 | 何时生效 | 错误的值 |
|---|---|---|---|---|---|
| `review.$schema` | string | 不存在 | 一个 schema URL | 只有编辑器会读取 | 不是 string 时拒绝：`review.json: invalid <path>: $schema must be a string` |
| `review.default` | object | `{}` | 下面的键 | 评审没有 flow 条目时 | 拒绝：`review.json: invalid <path>: default must be a JSON object` |
| `review.default.levels` | object | `{}` | `critical`、`major`、`minor` 到给 reviewer 的文本 | 构建评审提示时 | 拒绝：`review.json: invalid <path>: default.levels must be a JSON object` 或 `default.levels.<level> must be a string` |
| `review.default.levels.critical` | string | 未设置 | critical 发现的含义 | 构建评审提示时 | 拒绝：`... default.levels.critical must be a string` |
| `review.default.levels.major` | string | 未设置 | major 发现的含义 | 构建评审提示时 | 拒绝：`... default.levels.major must be a string` |
| `review.default.levels.minor` | string | 未设置 | minor 发现的含义 | 构建评审提示时 | 拒绝：`... default.levels.minor must be a string` |
| `review.default.rules` | array of strings | 未设置 | 额外的评级规则 | 构建评审提示时 | 拒绝：`... default.rules must be an array of strings` 或 `default.rules[<i>] must be a string` |
| `review.default.fixLevel` | string | 未设置：`dev.reviewer.fixLevel` | `critical`, `major`, `minor` | 评审被评级时 | 拒绝：`... default.fixLevel must be "critical", "major" or "minor"` |
| `review.flows` | object | `{}` | flow 名称到评级对象 | 该 flow 的评审被评级时 | 拒绝：`... flows must be a JSON object` |
| `review.flows.<name>` | object | 未设置：`default` | 下面的键 | 该 flow 的评审被评级时 | 拒绝：`... flows.<name> must be a JSON object` 或 `flows.<name>.<key> is not a known field` |
| `review.flows.<name>.levels` | object | `review.default.levels` | `critical`、`major`、`minor` 到文本 | 该 flow 的评审被评级时；按级别合并 | 拒绝：`... flows.<name>.levels must be a JSON object` |
| `review.flows.<name>.levels.critical` | string | `review.default.levels.critical` | critical 发现对该 flow 意味着什么 | 该 flow 的评审被评级时 | 拒绝：`... flows.<name>.levels.critical must be a string` |
| `review.flows.<name>.levels.major` | string | `review.default.levels.major` | major 发现对该 flow 意味着什么 | 该 flow 的评审被评级时 | 拒绝：`... flows.<name>.levels.major must be a string` |
| `review.flows.<name>.levels.minor` | string | `review.default.levels.minor` | minor 发现对该 flow 意味着什么 | 该 flow 的评审被评级时 | 拒绝：`... flows.<name>.levels.minor must be a string` |
| `review.flows.<name>.rules` | array of strings | `review.default.rules` | 该 flow 的额外评级规则 | 该 flow 的评审被评级时 | 拒绝：`... flows.<name>.rules must be an array of strings` |
| `review.flows.<name>.fixLevel` | string | `review.default.fixLevel`，否则 `dev.reviewer.fixLevel` | `critical`, `major`, `minor` | 该 flow 的评审被评级时；优先于 `dev.reviewer.fixLevel` | 拒绝：`... flows.<name>.fixLevel must be "critical", "major" or "minor"` |

schema 没有列出的字段会被拒绝，消息为 `... <path> is not a known
field`。无效的文件会整个被拒绝，并指明该文件；review step 随后失败，而不是去猜一个评级。

## reverify 和没有新增提交的 attempt {#reverify-and-an-attempt-that-adds-no-commit}

`dev:reverify` 先把当前的 main 合并到任务分支，然后在没有 worker 的情况下再次运行 verify 和评审。干净的合并直接进入 verify；main 有冲突时，任务交给 worker。

当 worker 没有新增提交时，如果分支上没有超出 main 的内容，或它的最新提交已经通过了 verify，任务就以 `work did nothing` 等待。如果分支上已有不在 main 上的提交，而它的最新提交没有通过 verify（较早的一次 run 在 verify 结束之前就停止了），任务不会等待：history 写 `the branch already has unchecked work; checking it`，任务继续进入 verify。

worker 启动之前，work step 会记录主检出的 `git status`，以及其中已被标为改动的文件的内容。step 结束时，那里出现的、worktree 解释不了的改动，会在任务的 Changes、该 step 的 history 和 worker 的回答中写作 `changed the main checkout: <files>`：一个新的 status 条目，或对那里本已改动的文件的进一步编辑。`dev` 不会撤销它。比较的范围是该 step 自己的时间窗口，而 `dev` 无法分辨是哪个进程写了文件，所以 worker 运行期间另一个会话在主检出中做的改动也会被写出。该 attempt 的评审会得到一条来自 `dev` 自己的 major 发现，针对每个被指名的文件，出现在它的报告和评审 prompt 中；任务进入 rework，由 worker 改在自己的 worktree 中做这些改动。

如果 worker 在主检出中做了一个不在 remote 的 main 上的 commit，即使之后工作树是干净的，这也算在内（快进到 remote 已有的内容，或别人推送的 commit，不会被报告）：这时那一行写作 `changed the main checkout: <branch> (moved <old>..<new>)`，评审会得到一条 major 发现，说明工作在那里做了提交，而带着 `work did nothing` 等待的任务会说明 worker 没有改动自己 worktree 中的任何东西，但改动了主检出。worker 的写权限并不被它的访问 profile 限制在它的 worktree 内，所以是这项检查让每个 harness 都遵守这一点。

## 移动仓库的文件夹 {#moving-a-repositorys-folder}

已注册的仓库在文件夹移动之后保留它的名称、计划和任务。先移除它，移动文件夹，再用同一个名称重新注册：

```sh
operad dev repo remove operad-ios
mv ~/Code/ios ~/Code/operad-ios
operad dev repo add ~/Code/operad-ios --name operad-ios
```

添加一个其仓库已被移除的名称，会在新路径上重新注册它；该名称下的计划和任务保留，它们的 worktree、主克隆和 `.operad/dev.json` 使用的就是新路径。已注册且未被移除的名称仍然会被拒绝。`.operad/dev.json` 和 exclude 行缺失时会写到新路径，与新仓库一样。`dev:repo-add` 操作做的是同样的事。

## 从客户端添加仓库 {#adding-a-repository-from-a-client}

与远程 `operad serve` 通信的客户端无法在那台机器上运行 `operad dev repo add`，所以 `dev` 还声明了操作 `dev:repo-add`。它接受仓库在运行 `serve` 的那台机器上的 `path`，以及可选的 `name`，并要求确认。该操作和该命令调用同一份代码：操作添加的就是命令添加的，写入同样的 `.operad/dev.json`，并用命令的话拒绝（inside another git repository、already registered）。没有 git 的文件夹可以添加：只有创建任务才需要 git，那时 bot 会提出[在这里设置 git](chats-and-bots.md#set-up-git-here)。它的回答是命令的那一行 `added <name> (<path>)`，新仓库随后出现在 `GET /v1/objects?type=repo` 中。

```json
{ "action": "dev:repo-add", "args": { "path": "/srv/operad" }, "confirmed": true }
```

## `dev` 命令在哪里运行 {#where-dev-commands-run}

`dev` 命令从所在目录、从 `--repo <name>`，或从限定 id（例如 `operad/T-0045-shell-hang-guards`）确定它的仓库；在仓库之外，裸 id 只在只有一个仓库拥有它时有效。规则见 [packages/dev/REFERENCE.md](../../packages/dev/REFERENCE.md#where-a-command-runs-and-ids)。

## 当 reviewer 不可用时 {#when-the-reviewer-is-unavailable}

harness 报告模型错误（`unavailable` 或 `usage_limit`），或其错误输出中有 `HTTP 429` 的评审，不会丢掉这次 attempt。`.operad/dev.json` 设置了 `reviewer.fallback` 时，同一轮评审会在它上面运行一次。没有 fallback，或 fallback 也不可用时，如果模型给出了 `retry_after_secs`，任务从模型报告它的时刻起等待这么久，否则等待 `reviewer.retrySecs`（默认 120 秒；之后每次等待加倍，最多 30 分钟），然后再次运行评审。它不会启动 worker，也不计入 rework。一轮最多使用一次 fallback，所以重试时若发现主 reviewer 又不可用，就继续等待，而不是第二次调用 fallback。用量上限，或超过半小时的 retry-after，不会等它过去：任务立即等待人处理，那一行带有模型的消息和它重置的时间。

一轮最多等待 6 次（按默认值约 90 分钟）。之后任务带着说明 `review did not finish (model unavailable)` 等待人处理。如果评审在三小时的 step 时间内放不下再一次运行，也会这样处理，说明为 `review did not finish (out of time)`。等待期间不提供 merge、reject、rework 和 reverify。超时的评审会用相同的参数重试一次；第二次超时则带着说明 `review timed out twice` 等待人处理。评审期间发生崩溃时，会恢复同一轮，并复用 reviewer 已经给出的答案，所以 fallback 不会被调用两次。`operad history <task>` 会写出每一轮由哪个模型评审，以及为什么发生了 fallback 或重试。

## 当任务在等待或卡住时 {#when-a-task-waits-or-is-stuck}

1. `operad pending`：它在等你吗？需要人处理的任务会一直留在那里，直到你 merge、reject 或取消它。
2. `operad running`：run 还在推进吗？没有存活进程的 run 会在 `serve` 的下一次轮询中被重新启动。
3. `operad show <task>`：阅读它的各节，尤其是 `changes` 和各次 attempt，了解所处的阶段和最后记录的失败。`operad show <task> --section brief` 显示 brief。
4. `operad history <task>`（或用 `operad history <run id>` 查看某一次 run）：读最后几行，了解 step 和原因。失败的检查或评审会写出命令、日志文件和发现。
5. 如果 `serve` 没有运行，用 `operad serve` 重新启动它。不要杀掉 run 进程：被中断的 run 会在下一次轮询中恢复，没有被中断的 run 则不会被动。
6. 如果 `operad init` 报告了失败的检查，修好它指出的问题，再运行一次。
7. 一个任务反复在同一个 step 失败，会在多次 attempt 之后停下来等人处理。`operad dev:cancel <task> --yes` 会让它彻底停止；`operad dev:reject <task> --note "what to change"` 会把它退回给 worker。
8. 因检查失败，或因 worker 什么也没返回或失败（模型 429，检查被外部杀掉）而等待的任务：
   - `operad dev:reverify <task>` 先把当前的 main 合并到分支，然后在没有 worker 的情况下再次运行检查和评审。失败是不稳定造成的时候用它。
   - `operad dev:rework <task> --note "what to do"` 会把你自己的 `## Rework <n> (lead)` 写进 brief，并再次运行 worker。两者都不计入 `maxAutoRework`。
9. `operad dev:pause <task> --yes` 让任务停一段时间：它保留自己的分支、提交和 attempt，不占用位置，也不会被启动。`operad dev:resume <task> --yes` 让它变为 ready；下次启动时在它的分支上继续。

操作需要 `--yes`，因为这是你的决定；在终端中不带 `--yes` 时，它会先询问。不要手动删除 `.operad-worktrees` 下的任何内容：合并之后，清理会移除任务的 worktree 和分支。如果清理报告了失败，任务仍然已经合并；用该行指出的命令移除遗留的内容。

## reviewer 在哪里写它的报告 {#where-the-reviewer-writes-its-report}

reviewer 在任务的 gate worktree 中运行，而有些 agent 不能写到它们所运行的文件夹之外。因此每次 reviewer 调用都被告知，把报告写到该 worktree 内的 `.operad/review/<run>-attempt-<n>-review-<round>-try-<k>.json`，这个路径在每次调用中都是新的（`k` 是这一轮中在它之前的调用次数）。`dev` 在那里读取报告并检查它，在 store 的 `dev/reviews/<run>/` 下保留自己的副本；那份副本才是记录。`dev` 从不删除、截断或覆盖 review 工作区中的文件：它在 `.operad/review` 缺失时创建它，并拒绝通过链接或覆盖已有文件来写入，而是让评审失败并给出该路径。gate worktree 是可丢弃的，会被下一个 gate step 替换，报告随之被移除。没有写报告就结束的 reviewer 显示为 `could not write the report` 及其最后一条消息；没有通过检查的文件显示为 `wrote an invalid report`。

## harness 插件：claude、codex 和 pi {#the-harness-plugins-claude-codex-and-pi}

### 为什么需要它们 {#why-they-exist}

operad 不自带 agent。它驱动你已经安装的那些：你的 `claude`、`codex` 和 `pi`。每个 agent 的登录、更新和额度都留在你自己的安装里：operad 不替任何 agent 登录，它唯一会下载的 agent 是 pi，而且只在你没有自己的 `pi` 时。harness 插件让 flow 能用同一种方式启动其中任何一个，即名为 `<plugin>/agent` 的 step，并读取同一种结果，不论运行的是哪个 agent。任务用哪个 agent 不由 harness 选择，而是由 flow 的 worker 和 pool 决定。

### 它们如何工作 {#how-they-work}

一个 `<plugin>/agent` step 依次：

1. 在 step 的工作目录中启动你的 agent（`dev` 任务的工作目录是它的 worktree），启动方式见下面的说明。
2. 把 prompt 交给它，模型取自 step 的 `--model` 参数（或插件的 `model` 设置，如果有的话）。
3. 监视这次 run：当达到 wall time（`wallTimeSecs`）或静默上限（`stallSecs`），或 step 被停止时，run 结束。
4. 在 agent 让 harness 看到调用的地方，按这次 run 拿到的 access profile 判断每次工具调用（见 [access](access.md)）。
5. 把工具调用和消息写入 step 日志。
6. 读取 agent 的最终结果，并以 `done`、`failed` 或 `interrupted` 结束。
7. 把这次 run 的用量记录在 `usage` 中（见[用量和结束结果](#usage-and-end-results)）。

这四个的不同之处：

- `claude`：通过 Claude Agent SDK 运行你自己的 `claude`，使用 `claude` 已有的登录。一个 step 是一个前台回合。
- `pi`：使用你安装的 pi 库（从 `PATH` 上的 `pi` 找到），没有时使用 operad 安装在 home 中的固定版本，并在子进程中加载它。它需要 1.5.0 或更新版本的 pi。
- `codex`：启动你的 `codex app-server`，并使用 Codex 自己的 JSON-RPC，用的是你的 Codex 登录。新 home 中它是开启的；之前创建的 home 需要 `operad plugin enable codex`。Codex 自己的 sandbox 保持开启，只允许写入 worktree，并且 Codex 被设置为就离开 sandbox 的操作询问 operad；access profile 回答这些命令和文件改动请求。订阅登录给不出费用，所以 `costMicros` 是 `null`。

时间上限和按模型的上限见后面的几节。

## 限制同一模型的 run {#limiting-runs-of-one-model}

当多个 run 同时使用同一个模型时，provider 可能返回 HTTP 429。`pi`、`claude` 和 `codex` 插件可以对此加以限制。在插件的 `settings` 中设置 `concurrency`：

```json
{
  "plugins": {
    "pi": {
      "module": "@operad-io/harness-pi",
      "settings": { "concurrency": { "opencode-go/deepseek-v4.1-flash": 2 } }
    }
  }
}
```

| 设置 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `concurrency` | object，模型名到 integer | `{}` | 在这个 home 中，所有 run 合计，该模型的 agent run 可以同时进行多少个。每个数必须是 1 或更大的整数；`0`、字符串或小数会使 `config.json` 加载时该插件被拒绝，日志会指明 `settings.concurrency`。未列出的模型没有限制。 |

这个数量涵盖 home 中的每个 agent run，包括 `dev` 启动的那些。改动随下一个启动的 agent step 生效；已经在运行的 step 保留它们的位置。

限制作用在一个键上，插件根据 step 的 `args` 构造它：

| 插件 | 键 | 模型的来源 |
|---|---|---|
| `pi` | `pi:<model>` | `--model` 参数，否则是插件的 `model` 设置；两者都没有时，该 step 不受限制 |
| `claude` | `claude:<model>` | `--model` 参数，否则是插件的 `model` 设置；两者都没有时，该 step 不受限制 |
| `codex` | `codex:<model>` | `--model` 参数，否则是插件的 `model` 设置；两者都没有时，该 step 不受限制 |

模型从 step 自己的 `args` 中读取，`--model value` 或 `--model=value` 两种形式都可以；标志重复时以最后一个为准。只在 flow 的 `args` 中指明的模型不会被看到。

超过限制的 step 在队列中等待，先到先得，`operad running` 每个 run 打印一行：对象 id（没有时用 run id）、step、step 时间、标题，以及末尾的 `run <age>`，例如 `operad/T-0048-type-filters  review  3m 10s  Object type filters  run 4h 09m`。它（以及 `GET /v1/running`）把该 step 显示为 `<step> queued (<key>, <n> ahead)`，其中 `<n>` 是排在它前面的等待 step 的数量。`operad history` 显示 `<step> is queued`。如果该 step 在等待时被停止（run 被取消），它会离开队列，从不运行，并以 failed 结束，原因是它被取消了。

### `codex` 的设置 {#the-codex-settings}

`codex` 通过 `codex app-server`（Codex 自己的 JSON-RPC 接口）运行用户自己的 Codex。新 home 中它是开启的；在之前创建的 home 中，用 `operad plugin enable codex` 打开它。operad 自己不带 Codex：把 `codex` 放进 `PATH`（客户端是针对 codex-cli `0.166.0` 构建的），再运行一次 `codex login`；operad 使用你自己的 Codex 登录。`operad init` 运行的检查会报告 Codex 版本、app-server 命令和登录方式。太旧或没有登录的 Codex 没有设置好：`operad doctor` 会说明该怎么做。已安装的 Codex 没有 app-server，或它的版本或登录信息读不出来时，检查会失败。它的设置在 `config.json` 的 `codex` 一节中：

| 设置 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `codex.model` | string | Codex 自己的 | 模型；step 的 `--model` 优先。chat 可以从 app-server 自己的模型列表中选取。 |
| `codex.effort` | `minimal`, `low`, `medium`, `high`, `xhigh` | Codex 自己的 | 推理强度；step 的 `--effort` 优先。 |
| `codex.command` | array of strings | `PATH` 中的 `bun` 和 `codex`，然后是 `app-server` | 启动 app-server 的程序和参数。 |
| `codex.wallTimeSecs` | number，1 到 28500 | `3600` | 一次 run 最长可以用多久。 |
| `codex.stallSecs` | number，1 或更大 | `600` | 没有打开的 tool call 时，一次 run 可以沉默多久。图像生成算作打开的 tool call。 |
| `codex.concurrency` | object，模型名到 integer | `{}` | 上面描述的限制。 |
| `codex.concurrency.<name>` | integer，1 或更大 | 无 | 模型 `<name>` 的 run 可以同时进行多少个。 |

Codex 自己的 sandbox 保持开启（`workspace-write`），它的 approval policy 是询问而不是自行决定（`on-request`，reviewer `user`）。离开 sandbox 的命令或文件改动会交到 operad，operad 用与其他 harness 相同的 access profile 和提问来回答。在 sandbox 内运行的命令不会被询问，所以 deny 规则看不到它；在那里，边界就是 sandbox。

### `pi` 的设置 {#the-pi-settings}

`pi` 运行 pi coding agent。新的 home 会启用它。`PATH` 上没有 `pi` 命令时，不管你还有哪些别的 agent，operad 都会安装它自己的 pi。如果也没有 `claude`，`operad init`（以及不带命令的 `operad`）会立即安装它。有 `claude` 时，`operad serve` 在开始服务后安装它并重新加载，这样你第一次启动不用等。你关掉了 `pi` 的 home 会保持关闭，什么也不下载。operad 自己的 pi 已经装过或装失败过的地方，`operad init` 会把它更新到这个 operad 固定的版本（或者再试一次）；有 `claude` 时，不带命令的 `operad` 把这件事留给 `operad serve`。

**安装 pi。** `pi` 在 `PATH` 上时，operad 使用你安装的 pi，用 bun（`bun add -g @earendil-works/pi-coding-agent`）或 npm（`npm i -g @earendil-works/pi-coding-agent`）安装。没有时，operad 按上面所说把 `@earendil-works/pi-coding-agent` `1.7.0` 安装到 home 的插件项目中；这需要联网一次。下载失败时会说明原因（`operad serve` 把它写进 pi 的安装日志），但不会让 `operad init` 或 `serve` 停下；下次启动会再试，`operad plugin enable pi` 也会。安装因为等 home 中另一次安装等得太久，或者结束时库并不完整，也是这样处理。你机器上的问题，例如无效的 `plugins/package.json` 或被拒绝的权限，会让 `operad init` 失败。它接受的最旧的 pi 是 `1.5.0`。`PATH` 上没有 `pi`，home 中也没有 operad 安装的那一份时，`pi` 就没有设置好：它不会作为 agent 提供，`operad doctor` 会说明 operad 启动时会安装它，或者让你重新打开 `pi` 插件。你的 pi 更旧时，它同样没有设置好，`operad doctor` 会同时指出两个版本。要使用另一个 pi，把 `config.json` 的 `pi` 一节中的 `command` 设为它的路径。是 shell 包装脚本的 `pi` 会被拒绝，并指出它的路径；请把 `command` 指向该包的 bin（`.../@earendil-works/pi-coding-agent/dist/bundle/cli.js`）。

**登录 pi。** 要用你的 ChatGPT 套餐，运行 pi 自己的登录 `pi auth login openai-codex`；operad 不运行这个登录。`pi` 不在你的 `PATH` 上时，用 operad 安装的那个 pi 的完整路径运行同一条命令（登录提问会给出它，`operad pending` 会把它单独打印在一行，终端 UI、Telegram 和 MCP 的 `pending` 工具也一样）。`serve` 在运行时，`operad bot login <bot>` 会等这个提问出现，最多 30 秒，并以同样的方式打印这条命令。登录完成后 operad 就会用上它，不需要重启 `serve`。要用 API key，回答 operad 的登录提问，或者运行 `pi` 并输入 `/login`。这个提问先列出 Anthropic、OpenAI、Google 和 OpenRouter，再按名称列出其他 provider。operad 知道 provider 创建 key 的页面时，key 的提问会链接到那里。provider 对 API key 的计费与 Claude 或 ChatGPT 订阅是分开的；订阅或套餐的 token，例如 GitHub Copilot 的，用的则是那个套餐。选择 provider 有五分钟，从 key 的提问打开起有十分钟（`config.json` 中的 `ask.graceSecs` 可以把两者都缩短）。登录失败时，bot 的 Log in 项留在 Pending 中；原因在 bot 的 history 里，客户端从 `GET /v1/objects/bot:<name>` 的 `lastRun.reason` 读取它。pi 可能不经试用就保存一个 key，所以错误的 key 可能直到第一次回复才显现出来。operad 使用你自己的 pi 登录，即凭据文件 `~/.pi/agent/auth.json`（`authPath` 可指定另一个文件）。operad 从不读取该文件，只把路径交给 pi。pi 和 operad 可能同时刷新同一个登录；pi 会为此给文件加锁。

**用哪个模型。** 模型是 pi 自己的默认值，即 `pi` 为你启动时用的那个，除非 `model` 设置（`provider/id`）指名了一个。`thinkingLevel` 的作用方式相同。pi 的自定义模型在 `~/.pi/agent/models.json`（`modelsPath`）中。

**session 在哪里。** session 文件在 `~/.operad/harness/pi/sessions` 中，与你自己的 pi session 分开，所以 `pi --continue` 看不到它们。

| 设置 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `pi.model` | string `provider/id` | pi 自己的默认值 | 模型；step 的 `--model` 优先。 |
| `pi.models` | `provider/id` 的列表 | `pi --list-models` 打印的每个模型 | chat 可以选用的模型。 |
| `pi.thinkingLevel` | `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max` | pi 自己的默认值 | 推理级别；step 的 `--thinking` 优先。 |
| `pi.command` | string | `pi` | `PATH` 上的命令名或一个路径；它必须通向已安装的 `1.5.0` 或更新版本的 `@earendil-works/pi-coding-agent`。默认的 `pi` 使用 `PATH` 上的那一份，否则使用 operad 安装在 home 中的那一份。 |
| `pi.authPath` | string | `~/.pi/agent/auth.json` | pi 的凭据文件。 |
| `pi.modelsPath` | string | `~/.pi/agent/models.json` | pi 的自定义模型文件。 |
| `pi.wallTimeSecs` | number，1 到 28500 | `3600` | 一次 run 最长可以用多久。 |
| `pi.stallSecs` | number，1 或更大 | `600` | 没有打开的 tool call 时，一次 run 可以沉默多久。 |
| `pi.bashTimeoutSecs` | integer，1 或更大 | `1800` | 一次 bash 调用最长可以运行多久；见 [pi 下的长命令](#long-commands-under-pi)。 |
| `pi.concurrency` | object，模型名到 integer | `{}` | 上面描述的限制。 |

**切换 worker 和 reviewer。** 在 `.operad/dev.json` 中把某个 worker（或 `reviewer`）的 `use` 设为 `pi/agent`。pi 只从 `args` 中读取 `--model <provider/id>` 和 `--thinking <level>`，其中的标志优先于含义相同的设置。任何其他条目都会使该 step 以 `invalid_args` 失败。例如，worker 用一个模型，reviewer 用另一个：

```json
{
  "worker":   { "use": "pi/agent", "args": ["--model", "opencode-go/deepseek-v4.1-flash"] },
  "reviewer": { "use": "pi/agent", "args": ["--model", "openai-codex/gpt-5.6-terra", "--thinking", "medium"] }
}
```

当它们的 harness 是 pi 时，`reviewer.fallback.args` 和 `reviewer.firstArgs` 遵循同样的规则。

**切换回去。** 把 `use` 改回它之前写的 step，并带上那个 step 的 `args`。不需要停用 `pi`；`operad plugin disable pi` 会移除它。

该 step 的结果和模型错误的规则见 [pi 参考](../../packages/harness/pi/REFERENCE.md)。

### `claude` 的设置 {#the-claude-settings}

`claude` 运行 `claude`，即 Anthropic 的 coding agent。只有找到 `claude` 时，新的 home 才会启用它。之后安装了它时，正在运行的 `operad serve` 会自己启用它，除非 `config.json` 中已经写了它；`operad plugin enable claude` 手动做同样的事。

在 workspace checkout 之外，启用时会把 `@operad-io/harness-claude` 和它需要的 Agent SDK 客户端安装到 `~/.operad/plugins` 下的一个 Bun 项目中，跳过 SDK 的可选平台包；`operad init` 在创建启用了 `claude` 的 home 时会做这件事。它不会安装 `claude` 本身。第一次启用需要能访问 npm registry 的网络。当该包没有安装时，`operad plugin check claude` 会指出安装它的命令。

**安装 claude 并登录。** operad 自己不带 claude：它使用你安装的那一个（见 https://code.claude.com），所以 `PATH` 上必须有 `claude` 命令。运行一次 `claude` 并登录。operad 使用你自己的登录，不传入任何自己的凭据。`operad init` 运行的检查会询问 `claude --version` 和 `claude auth status`，并报告 claude 版本、Agent SDK 版本和登录方式（例如 `claude.ai (max)`）。没有 `claude`、claude 比 `2.1.319` 更旧或没有登录时，`claude` 没有设置好：`operad doctor` 会说明该怎么做。你设置的 `command` 找不到 claude，或 claude 的版本或登录信息读不出来时，检查会失败。SDK 版本只做报告。要使用另一个 claude，把 `config.json` 的 `claude` 一节中的 `command` 设为它的路径。

**没有浏览器的机器。** 在可以登录的机器上运行 `claude setup-token`；它会打印一个代表你的 claude 订阅的 token，有效期一年。在没有浏览器的机器上，把它作为 `CLAUDE_CODE_OAUTH_TOKEN` 放进 `operad serve` 的环境中。operad 把整个环境原样交给 claude，从不读取、记录或保存该 token。把它当作密码对待，不要放进 `config.json`。

**谁的订阅。** operad 在你自己的机器上用你自己的 claude 登录运行你自己的工具。除非得到批准，Anthropic 不允许产品向其他人提供 claude.ai 登录或它的速率限制，所以分发给他人的 operad 副本不会提供 claude.ai 登录，而会使用 API key。

**计费的是哪个凭据。** claude 会先使用环境中的 `ANTHROPIC_API_KEY`，然后才使用你的订阅登录。因为 operad 把整个环境交给 claude，在 `operad serve` 的环境中设置的 `ANTHROPIC_API_KEY` 会让 claude 对该 key 计费，而不是对订阅计费。要检查一次 run 用了哪一个，读 step 日志开头的 `session` 行：订阅登录时 `apiKeySource` 是 `none`，设置了该变量时是 `ANTHROPIC_API_KEY`（其他值指的是其他 key 来源）。`operad plugin check` 也会报告登录方式；请在与 `operad serve` 相同的环境中运行它。step 记录的成本，订阅登录时是 `estimated`（按 API 费率算出的 token 价格，不是你被收取的费用），key 时是 `exact`。

**用哪个模型。** 模型是 claude 自己的默认值，除非 `model` 设置或 step 的 `--model` 指名了一个（claude 接受的名称，例如 `opus` 或 `sonnet`）。

**设置、参数和环境。** 它们是 `config.json` 的 `claude` 一节、step 的 `args` 以及环境的输入。完整的表见 [claude 参考](../../packages/harness/claude/REFERENCE.md)。

| 输入 | 类型 | 默认值 | 值 |
|---|---|---|---|
| `command`（设置） | string | `claude` | `PATH` 上的命令名或一个路径 |
| `model`（设置） | string | 未设置：claude 的默认值 | claude 接受的模型名 |
| `effort`（设置） | string | 未设置：claude 的默认值 | `low`, `medium`, `high`, `xhigh`, `max` |
| `maxTurns`（设置） | integer | 未设置：没有限制 | 1 或更大 |
| `budgetUsd`（设置） | number | 未设置：没有限制 | 0.01 或更大，单位为美元；用于 API key 登录 |
| `bashTimeoutSecs`（设置） | integer | `1800` | 1 或更大；一次 Bash 调用最长可以运行多少秒；没有任何东西在后台运行 |
| `wallTimeSecs`（设置） | number | `3600` | 1 到 28500；一次 run 最长可以用多久 |
| `stallSecs`（设置） | number | `600` | 1 或更大；没有打开的 tool call 时，一次 run 可以沉默多久 |
| `concurrency`（设置） | object | `{}` | 模型名到 1 或更大的数量 |
| `--model <name>`（参数） | string | `model` 设置 | 优先于设置 |
| `--effort <level>`（参数） | string | `effort` 设置 | `low`, `medium`, `high`, `xhigh`, `max`；优先于设置 |
| `CLAUDE_CODE_OAUTH_TOKEN`（环境） | string | 未设置 | `claude setup-token` 打印的 token |
| `ANTHROPIC_API_KEY`（环境） | string | 未设置 | 一个 API key；设置后 claude 对它计费 |

**session 在哪里。** claude 把它的 session 文件保存在 `~/.claude/projects/` 下，放在以工作目录命名的文件夹中，所以它们与你自己的 `claude` 使用的是同一批文件。step 记录的 `sessionId` 就是 session 的 id；在同一个工作目录中运行 `claude --resume <id>`，可以手动继续该 session。

**claude 被告知什么。** 在仓库 chat、任务或评审中，claude 在没有你的设置、hooks、插件、skills 或 `CLAUDE.md` 文件，也没有它的自动记忆的情况下运行。access profile（`denyPaths`、`denyCommands` 和一次性权限）会应用到它的 tool call 上，`askCommands` 匹配的调用会先询问人。bot 可以打开 `useOwnSettings`（见 [Chats and bots](chats-and-bots.md#using-your-own-agent-settings)）；它的 claude 随后会读取你自己的设置、`CLAUDE.md` 文件、记忆、skills、命令、subagent、插件和 MCP server，但仍然先按 bot 的 access profile 判断，telemetry、错误报告和后台任务保持关闭。

**切换 worker 和 reviewer。** 在 `.operad/dev.json` 中把某个 worker（或 `reviewer`）的 `use` 设为 `claude/agent`。claude 只从 `args` 中读取 `--model <name>` 和 `--effort <level>`；任何其他条目都会使该 step 以 `invalid_args` 失败。例如：

```json
{
  "worker":   { "use": "claude/agent", "args": ["--model", "sonnet"] },
  "reviewer": { "use": "claude/agent", "args": ["--model", "opus", "--effort", "medium"] }
}
```

**切换回去。** 把 `use` 改回它之前写的 step，并带上那个 step 的 `args`。不需要停用 `claude`；`operad plugin disable claude` 会移除它。

### claude 下的长命令 {#long-commands-under-claude}

`claude` 把每个 step 作为一个前台 turn 运行。没有任何东西移到后台，只等待后台工作的工具也被关闭，所以像 gate 这样的长命令会在该 turn 内一直运行到结束。设置 `bashTimeoutSecs`（integer，1 或更大，默认 `1800`）是一次 Bash 调用最长可以运行的秒数。如果 claude 在给出结果之后仍然启动了第二个 session，该 step 以 `failed` 结束，并附带说明此事的消息。

### pi 下的长命令 {#long-commands-under-pi}

`pi` 为 pi 的 bash 工具的每次调用设置时间限制，这样永不结束的命令（例如读取一个没人写入的 FIFO）就不能把 run 一直占到它的 wall time。设置 `bashTimeoutSecs`（integer，1 或更大，默认 `1800`）是一次 bash 调用最长可以运行的秒数。它既是默认值也是最大值：模型没有给出 timeout 的调用在它之下运行，模型请求的高于它的 timeout 会被降到它。调用达到限制时，pi 会停止该命令及其子进程，模型得到一个说明命令超时的错误；run 继续，所以模型可以尝试别的办法。不是 1 或更大整数的值（0、负数、字符串）会在插件加载时被拒绝，并附带字段路径。该设置在 step 开始时读取，所以改动随下一个 agent step 生效。

默认值是 1800 s（30 分钟），与 `claude` 相同，因为像 `bash scripts/verify.sh`（安装、类型检查和整个测试套件）这样的 gate 在一次调用内于前台运行，不能被中途截断。gate 更快的项目可以设置较低的值，以便更早发现卡住的命令。

`stallSecs` 没有变化：它衡量的是没有打开的 tool call 时的沉默，打开的 tool call 不算停滞（见 `packages/harness/pi/REFERENCE.md`）。上面的时间限制是约束单次 tool call 的。

### agent 的 shell 和用户的 alias {#the-agents-shell-and-the-users-aliases}

用户自己 shell 配置中的 alias 或函数，例如把 `ls` 定义为 `eza --git --hyperlink`，不得改变 agent run 中命令的行为。

- `pi`：pi 以 `bash -c` 运行每条命令（非交互式 shell，没有 rc 文件，因此没有 alias 或函数）。worker 还会从其环境中移除 `BASH_ENV` 和 `ENV`，这两个变量会让非交互式 shell 读取一个文件。
- `claude`：claude 的 Bash 工具在每条命令之前 source 用户的 `~/.zshrc` 或 `~/.bashrc` 的一份快照，而 claude 没有受支持的开关（环境变量或设置）可以关闭该快照。`CLAUDE_CODE_SHELL` 只决定使用 zsh 还是 bash；快照是从主目录读取的。operad 不绕过这一点：如果用户的 rc 文件定义了会卡住（或改变输出）常用命令的 alias，应当在那里加以防护，例如在 alias 外面加 `[[ -o interactive ]]`，或者只在 agent 不读取的文件中定义它。上面的 `bashTimeoutSecs` 限制仍会在时间到后停止被卡住的命令。

## 在 flow 之间共享 agent：`pool` 插件 {#sharing-agents-between-flows-the-pool-plugin}

### 为什么需要 pool 插件 {#why-the-pool-plugin-exists}

agent run 花的是账号的钱，而不是仓库的：一个 Claude 或 Codex 登录服务于机器上的每个仓库。两个仓库各自允许同时三个 Claude run，就没有任何东西限制总数；而 harness 按模型的 `concurrency`（见[限制同一模型的 run](#limiting-runs-of-one-model)）限制的是一个模型，不是机器上同一个 harness 的 run 数。`pool` 插件给每个仓库和 flow 一组命名的 worker，并给 home 为每个 harness 定一个总上限。它不统计直接调用 harness step 的 run，在新的 home 中是开启的；之前创建的 home 需要 `operad plugin enable pool`。

### pool 插件如何工作 {#how-the-pool-plugin-works}

1. home 设置 `settings.harnesses`，即一个 harness 在所有仓库和 flow 中同时最多有多少个 run。
2. flow 的设置定义 `workers`（一个 harness step、它的 `args` 和一个 `count`），并可以把它们分组为 `pools`；使用 `pool/agent` 的 flow（`dev` flow 就是）为每次 agent run 调用它。
3. 调用方按顺序传入该 pool 的 worker，以及一个键 `<repository>/<pool>`，flow 的计数就记在这个键下。
4. `pool/agent` 取第一个 worker：它在该键下自己的 `count` 有空位，且它的 harness 在 home 的上限也有空位。
5. 占用的位置保存在 home 下的一个文件 `pool/places.json` 中，在锁文件的保护下修改，所以 home 里每个线程和进程看到的计数都相同。
6. 没有 worker 有空位时，step 等待，并对每种原因各发送一次 `pool.waiting`：flow 的计数已满，或某个 harness 的 home 上限已满。
7. 它用 params 以及该 worker 的 `args`、`wallTimeSecs` 和 `stallSecs` 运行该 worker 的 harness step。
8. 它原样返回 harness 的结果，并在 `data` 中加上 `worker` 和 `harness`。
9. 当模型不可用或其用量上限已到，或 harness 进程无法启动（它以 `failed` 结束，原因为 `missing` 或 `spawn`），并且该 worker 有 `fallback` 时，它只运行那个 worker 一次。超时从不触发 fallback，抛出异常的 step 也不会。

下面是各部分的参考。

### home：`settings.harnesses` {#home-settingsharnesses}

```json
{
  "plugins": {
    "pool": {
      "module": "@operad-io/pool",
      "settings": { "harnesses": { "pi": 2, "claude": 1 } }
    }
  }
}
```

| 设置 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `harnesses` | object，harness 插件名到 integer | `{}` | 在这个 home 中，所有仓库和 flow 合计，通过 `pool/agent` 的该 harness 的 run 可以同时进行多少个。`claude/agent` 的一次 run 计入 `claude`。每个数必须是 1 或更大的整数；`0`、字符串或小数会使 `config.json` 加载时该插件被拒绝，日志会指明 `settings.harnesses`。未列出的 harness 没有上限。 |

改动随下一个启动的 `pool/agent` step 生效；已经在运行的 step 保留它们的位置。只有通过 `pool/agent` 的 run 才会计数：直接调用 harness step 的 flow 不计，而 harness 的按模型 `concurrency` 限制仍然适用于每个 run。

### flow：`workers` 和 `pools` {#a-flow-workers-and-pools}

flow 的设置，在它可以设置的每一层，都可以定义 worker 并把它们分成 pool。这些是相应的字段；其背后的解析器是共享的，所以每个 flow 都会用相同的话拒绝相同的错误。

| 字段 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `workers` | object，worker 名称到 worker | 必填 | 这个 flow 运行 agent 的各种方式。至少一个 worker。 |
| `pools` | object，pool 名称到 worker 名称列表 | 一个名为 `default` 的 pool，按书写顺序包含所有 worker | step 从中选取的 worker 组。每个列表非空，并且只写 `workers` 中的 worker。 |

worker 有这些字段；任何其他字段都会被拒绝。

| 字段 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `use` | string | 必填 | 要运行的 harness step，写作 `<plugin>/<step>`，例如 `claude/agent`。 |
| `args` | array of strings | `[]` | 传给该 step 的参数，例如 `["--model", "sonnet"]`。 |
| `count` | integer，1 或更大 | `1` | 这个 worker 为该 flow 可以同时进行多少个 run。 |
| `wallTimeSecs` | number，大于 0 | 未设置 | 传给 harness step 的 wall-time 限制。 |
| `stallSecs` | number，大于 0 | 未设置 | 传给 harness step 的 stall 限制。 |
| `fallback` | string | 未设置 | 当这个 worker 的模型不可用时，运行一次的 `workers` 中的另一个 worker。 |

两个 worker 可以用同一个 harness 但参数不同（`pi-flash` 和 `pi-pro`）；它们合起来计入该 harness 的 home 上限。

每个拒绝都会指明错误值的路径，例如 `workers.claude.fallback`：

- `workers` 或 `pools` 不是 object，`workers` 为空，`pools` 为空。
- worker 不是 object，有表中没有的字段，`use` 不是 `<plugin>/<step>`，`args` 不是字符串列表，`count` 不是 1 或更大的整数，或者 `wallTimeSecs` 或 `stallSecs` 不大于 0。
- pool 不是非空列表，或者写了 `workers` 中没有的 worker（`pools.default[1]`）。
- `fallback` 指向未知的 worker、worker 自己、自己已有 `fallback` 的 worker（链只有一步；两个互相指名的 worker 构成环），或者不是 string。

### step `pool/agent` {#the-step-poolagent}

它的参数是 `prompt`、`cwd`、`prefix`（flow 的计数所用的键；调用方传入 `<repository>/<pool>`）、`workers`（pool 的定义，按顺序，每个带有它的 `name`），可选的 `fallbacks`（成员的 `fallback` 所指名的、不在 pool 内的 worker）和 `worker`（调用方要求使用的 worker，例如完成首次 attempt 的那一个），以及 harness step 接受的其他任何参数。

1. 它按顺序选取第一个这样的 worker：它在 `prefix` 下自己的计数还有空位，并且它的 harness 在 `settings.harnesses` 下还有空位。设置了 `worker` 时，只有该 worker 可以运行；不在 `workers` 中的名称会让该 step 以 `failed` 结束，`data.reason` 为 `unknown_worker`。
2. 没有任何一个有空位时，它等待，不报错，直到某个 run 结束。每种原因它发送一次事件 `pool.waiting`：flow 的计数满时 `data.full` 是 `flow`，某个 harness 的 home 上限满时是 `home`。被停止的 step 离开队列并以 `interrupted` 结束。
3. 它用这些参数、该 worker 的 `args`、`wallTimeSecs` 和 `stallSecs` 运行该 worker 的 `use`，原样返回结果，并向 `data` 添加：`worker`、`harness`，以及在 fallback 之后的 `fallbackFrom`（失败的那个 worker）。`waiting` 结果保留它的提问；之后的回答用 `resumeSession` 和 `askAnswer` 让同一个 worker 继续。
4. 当结果的 `data.modelError.kind` 是 `unavailable` 或 `usage_limit`，或者 harness 进程无法启动（该 step 以 `failed` 结束且 `data.reason` 为 `missing` 或 `spawn`），并且该 worker 有 `fallback` 时，它在交还第一个 worker 的位置并等待 fallback 自己的空位之后，把那个 worker 运行一次。超时（wall time 或 stall）从不 fallback，抛出异常的 step 也不会：它让这次 work 失败，与没有 fallback 时一样。fallback 自己的失败原样返回。

计数存放在哪里：每个 step 都在自己的 worker 线程中运行，所以位置保存在 home 下的一个文件 `pool/places.json` 中，通过锁文件来修改。home 中任何线程或进程里的 step 看到的是同样的计数。一个位置记录持有它的进程；当该进程不在了（崩溃的 serve），该位置会在下一次 `pool/agent` step 查看时被丢弃。

## `dev.json`：workers 和 pools {#devjson-workers-and-pools}

`dev` 插件的 work step 通过 `pool/agent` 运行每个任务，所以 `dev` 需要启用 `pool` 插件。新的 home 两者都是开启的；在之前创建的 home 中，`operad plugin enable dev` 会连同 `dev` 一起打开 `pool` 和 `shell`，并说明它打开了哪些。仓库在 `<repository>/.operad/dev.json` 中选择它的 worker；`dev` 读取已注册仓库的主克隆中的该文件，从不读取任务 worktree 中的副本，后者带的是任务分支开始时的内容。

| 字段 | 类型 | 作用 |
|---|---|---|
| `workers` | object | 仓库的 worker。字段与 [flow：`workers` 和 `pools`](#a-flow-workers-and-pools) 中相同；那张表是列出 worker 字段、默认值和拒绝情形的唯一位置。 |
| `pools` | object | pool 分组。pool 是 worker 名称的列表，或对象 `{ "workers": [...], "concurrency": n }`。code stage 从它的 `pool` 字段所指名的 pool 中取 worker；没有指名时使用 `default`，所以 `pools` 设置必须定义 `default`。没有 `pools` 时，`default` 按书写顺序包含所有 worker。 |
| `concurrency` | integer，1 或更大 | 对运行中任务的额外上限；见下文。 |

<!-- schema: dev.schema.json -->
```json
{
  "name": "operad",
  "remote": "origin",
  "mainBranch": "main",
  "concurrency": 2,
  "workers": {
    "claude": { "use": "claude/agent", "args": ["--model", "sonnet"], "fallback": "pi" },
    "pi": { "use": "pi/agent", "args": ["--model", "opencode-go/deepseek-v4.1-flash"] }
  },
  "pools": { "default": ["claude", "pi"] },
  "gate": { "commands": ["bash scripts/verify.sh"], "commandTimeoutSecs": 1800 },
  "check": { "rerun": 1, "flakyTask": 2 },
  "reviewer": { "use": "claude/agent", "fixLevel": "major" },
  "integration": { "style": "merge", "batch": 1 },
  "maxAutoRework": 2,
  "autoDefault": "run"
}
```

`workers` 和 `pools` 中的错误会指明字段路径，例如 `workers.claude.fallback` 或 `pools.default[1]`。

**旧的 `worker` 形式。** `worker`（`use`、`args`、`wallTimeSecs`、`stallSecs`）仍然有效，表示一个以其 harness 插件命名的 worker（`claude/agent` 对应 `claude`），其 `count` 等于 `concurrency`，单独在 pool `default` 中。它的 run 像任何 worker 的一样计入其 harness 的 home 上限。同时有 `worker` 和 `workers` 的文件，或有 `pools` 而没有 `workers` 的文件，在读取时会被拒绝。

**同时运行多少个任务。** 每个 pool 有自己的上限：其 worker 的 `count` 之和，或在更小时取它的 `concurrency`。任务计入它所运行的 flow 的 pool：它的第一个 `code` stage 的 `pool`，或 `default`。已满的代码 pool 不会阻止使用另一个 pool 的 flow 的任务启动，反之亦然。文件设置了 `concurrency` 时，它为所有 pool 合计设上限，并且从不提高某个 pool 的上限。计划自己的 `concurrency` 仍然在此之上适用。超过上限的任务等待空位，当仓库有多个 pool 时，它的行会说明哪个 pool 满了（`waiting for the image pool's slot (T-0007)`）；超过某个 worker 自己的 `count` 或 home 上限的任务在 `pool/agent` 中等待。

出现在两个 pool 中的 worker 只有一个 `count`：它的位置由两个 pool 共享。任务始终计入它开始时所在 flow 的 pool，即使 `dev.json` 在它运行期间发生了变化。

worker 没有 `fallback` 的 pool 从不把它的工作交给另一个 pool 的 worker：当模型不可用时，如果模型给出了 `retry_after_secs`，工作从模型报告它的时刻起等待这么久，否则等待 `dev.reviewer.retrySecs`（唯一的等待设置，与评审共用；见[当 reviewer 不可用时](#when-the-reviewer-is-unavailable)），用完允许的等待次数之后交给人处理。用量上限，或超过半小时的 retry-after，会立即交给人处理，并带上模型的消息和它重置的时间。用 `task add --flow <name>`（MCP 的 `command` 工具像 CLI 一样传递它）或 `task update <id> --flow <name>` 选择任务的 flow；任务一旦开始了它的第一次 attempt，该更新就会被拒绝。

**用哪个 worker。** work step 把该 stage 的 pool（`default`，除非该 stage 指名了另一个）和键 `<repository>/<pool>` 传给 `pool/agent`。attempt 记录运行的 `worker`（fallback 之后，是 fallback 的 worker，`fallbackFrom` 指名失败的那个），work 结果写 `work: claude` 或 `work: pi (fallback from claude)`。在 rework 或 reject 之后，下一次 work attempt 请求上一次 attempt 的 worker，所以在 harness 支持时它会恢复该 worker 的 session。如果那个 worker 忙，work 会等它；不会由另一个 worker 接手。如果该 worker 已不在该 stage 的 pool 中，pool 会选任何有空位的 worker，结果写 `work: pi; claude is no longer in the pool`。

### 一次只有一个 integration {#one-integration-at-a-time}

同一个仓库的任务一次只 integrate 一个，按它们的 merge 被选定的顺序。等待轮到自己的任务在 `operad running` 和它的 step 日志中显示 `waiting to integrate: T-0025 is integrating`；它不占用检查位置，并且等待没有时间限制。integration 以任何方式结束时，包括它的进程死亡，轮次都会交还。

`dev.json` 中的 `integration.batch`（默认 `1`，一次一个）让一个轮次合并排在它后面的任务：最多这么多个已验证的提交按队列顺序作为一个候选放到 main 上，key commands 运行一次，一次 push 让它们落地。每个任务保留自己的 merge 提交，它的 history 写 `integrated in a batch with <tasks>`。它们之间的冲突或失败的 key command 会回退为逐个处理，这样只有出错的任务退回给它的 worker。

### 当 `dev.json` 无效时 {#when-devjson-is-not-valid}

仓库的 `dev.json` 由每个 step 和每次 scheduler 轮询重新读取。当文件变得无效（拼写错误，或者正在运行的 `serve` 尚不认识的形状，例如某次合并改变了 `dev.json` 可以包含的内容之后）：

- 该仓库最后一份有效的设置继续生效。正在运行的 step 带着它们完成，run 的下一个 step 也读取它们，scheduler 继续在该仓库中启动和修复任务。在文件无效时启动的 `serve` 或 step，读取保存在 `$OPERAD_HOME/dev/settings/` 中的最后一份有效设置的副本。其他仓库不受影响。
- 文件每次变为一个不同的无效状态时，`serve` 向它的日志写一行 `dev: repository "<name>": <reason>`，而不是每次轮询写一次。
- `operad pending` 和 `GET /v1/pending` 为该仓库显示一项（它的 id 是 `dev:settings:<name>`，没有操作）：`the repository settings are not valid: <reason>; the last valid settings are in use`。文件再次有效时该项消失，下一次出错会再次记入日志。
- 从未有过有效设置的仓库没有可回退的内容：该项会这样说明，并且在文件修好之前，该仓库中不会启动任何任务。它正在运行的 step 同样不受影响。

### 当合并改变了 `serve` 运行的代码时 {#when-a-merge-changes-the-code-serve-runs}

主克隆在可能时会跟随合并（干净克隆上的 fast-forward），但已经在运行的 `serve` 会保持它加载的代码，直到它重新加载。这是内核自己的监视，不是 `dev` 的：见命令行指南中的 Changed code。当磁盘上的代码与 `serve` 运行的不同，而它尚未采用时，`operad pending` 显示 `serve runs older code than the files on disk`，无论改动来自哪个插件或仓库。

`dev` 还需要它的 step 所经过的插件。当 home 没有加载 `pool` 时，`operad pending` 显示 `plugin pool is not loaded and dev runs its
workers through it: run `operad plugin enable pool` and restart serve; until
then no new work starts`，就绪的任务保持就绪，而不是失败。`pool` 加载之后该项消失。

### 视图中关于 worker 的内容 {#what-the-views-say-about-the-worker}

- `operad list task` 和 `operad show` 的前几行，在该行的备注末尾给出该任务最后一次 attempt 的 worker，只有名称。超过 16 个字符的名称用 `…` 截断；Metrics 中有完整名称。
- `operad history` 有上面的 work 行：`work: claude` 或 `work: pi (fallback from claude)`。
- 评审过的任务有一个 Review section：最新的一轮在最前（结果、dev.json 中的 fix level、reviewer 的 agent 和 model、按严重程度列出的发现，以及 reviewer 检查了什么），更早的轮次在后面的页上。被访问 profile 拦下的工具调用在 Log 中显示为 `blocked by the access profile: <rule>`；它是一道防护，不是失败。
- 任务的 Metrics 一节在 attempt 之下增加一张表，每个 worker 一行，对该 worker 运行过的 attempt 求和：attempt 数、成本、时间和 first pass（首轮评审通过的 attempt，相对于被评审的 attempt）。
- 在有 pool 之前的任务没有 worker：该行显示 none，Metrics 中没有 worker 表。`dev` 没有仓库级的 metrics，所以那里没有可拆分的东西。

```
$ operad list task
T-0044-views   Worker views   running   $0.35  pi
$ operad show T-0044-views --section metrics
| worker | attempts | cost | time | first pass |
| --- | --- | --- | --- | --- |
| claude | 2 | $0.30 | 4m10s | 1/2 |
| pi | 1 | $0.05 | 1m02s | 0/1 |
```

## 用量和结束结果 {#usage-and-end-results}

每个 agent step 在它数据的一个字段 `usage` 中记录该 run 用了什么，并以一组固定结果之一结束。成本、metrics 和预算读取的都是这一种形式，无论哪个 harness 运行。

`usage` 有这些字段：

| 字段 | 类型 | 含义 |
|---|---|---|
| `harness` | string | 运行的 harness 插件，例如 `pi`。 |
| `model` | string 或 `null` | step 指名了模型时，为 `provider/id` 形式的模型；没有指名时为 `null`。 |
| `tokens.input` | integer，0 或更大 | 输入 token。 |
| `tokens.output` | integer，0 或更大 | 输出 token。 |
| `tokens.cacheread` | integer，0 或更大 | 从 provider 缓存读取的 token。 |
| `tokens.cachewrite` | integer，0 或更大 | 写入 provider 缓存的 token。 |
| `costMicros` | integer，0 或更大，或 `null` | 成本，单位是百万分之一美元。`null` 表示成本未知；`0` 表示该 run 是免费的。 |
| `costQuality` | `exact`、`estimated`、`incomplete` 或 `null` | `costMicros` 可以信任到什么程度。`exact` 是 provider 计费的价格；`estimated` 是根据价目表算出的；`incomplete` 只给 run 的一部分定了价（某些消息没有价格），所以实际成本更高。恰在 `costMicros` 为 `null` 时为 `null`。 |

harness 不报告的计数为 `0`。在这个字段出现之前写下的记录保留它们的旧字段（`usage` 带 `input`、`output`、`cache_read` 和 `cache_write`，`cost` 带 `micros`、`incomplete` 和 `estimated`）；它们仍会被读取，但不再有任何东西写入它们。形状不标准的 `usage` 会被忽略，run 的日志里会有一行，指明该 run 和该字段。

`dev` 用一个符号在任务的行和它的 metrics 中显示成本的质量：`$0.31` 是 exact，`~$0.31` 是 estimated，`≥$0.31` 是 incomplete（至少这么多）。

计划的行备注读作 `1/8 · ~$4.20 · P2 // 2`：已合并的任务数除以任务数（已取消的不计），计划的任务的总成本，取其中最弱的质量（没有任务有成本时省略），优先级，以及 `//` 之后该计划的任务可以同时运行多少个。计划的徽章带有它的 auto 级别。任务的备注读作 `$0.31 · claude · area: app-core`：成本（在还没有时为 `$0.00`）、worker、area（或 `waiting for area
app-core (T-0023-action-numbers)`），最后是被拒绝的 push 的消息。仓库的备注读作 `1 plan · 4 tasks open`（没有时为 `0 plans · 0 tasks open`）。

step 以下列结果之一结束：

| 结果 | 含义 |
|---|---|
| `done` | 工作完成了。 |
| `nothing` | 没有可做的事。 |
| `failed` | 该 step 无法完成它的工作。 |
| `needs_decision` | 该 step 需要人来选择。 |
| `waiting` | 该 step 停下来等待，之后会继续。 |
| `interrupted` | 该 step 在完成之前被停止。 |

结束结果适用于 `harness` 类型的插件：它们运行 agent，flow 以同样的方式读取任何 agent。`operad plugin check` 会拒绝声明了其他名称的 harness step，并指明该名称。`pi`、`claude` 和 `codex` 的 agent step 声明 `done`、`failed`、`interrupted`，并在 harness 能恢复提问时声明 `waiting`。其他类型的插件自己命名其结果。`shell` 是 `stage`，不是 harness：它的 step 运行一个命令或一次检查并给出结论，所以它们以 `pass` 和 `fail`（检查还有 `ready` 或 `waiting`）结束，结束结果不适用于它们。
