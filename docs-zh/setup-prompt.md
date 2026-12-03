---
description: Setup Dev：让你的 bot 读取一个仓库，并提议为它打开 dev 的设置。
---

# Setup Dev {#setup-dev}

Setup Dev（配置开发流程）为一个仓库打开 operad 的 dev。新 home 中 `dev`、`shell` 和 `pool` 是开启的（之前创建的 home 可能没有）；Setup Dev 让你的 bot 读取仓库的 CI 和脚本，并提议设置以及要打开什么。在你批准之前什么都不会改变。

可以用下面任意一种方式启动它：

- 在仓库的文件夹中运行 `operad`，对默认 bot 说 "set up dev for this folder"（给这个文件夹配置开发流程）。终端客户端会告诉那个 bot 你是在哪里启动它的。
- 在 bot chat 中说出来："set up dev for ~/code/myrepo"。bot 的 agent 知道如何提议。在 app 中、在另一个 bot 的 chat 中，以及你在自己的 home 目录或 operad home 中运行 `operad` 时，用这种方式指明文件夹。
- 在 bot chat 中输入 `/setup dev ~/code/myrepo`。每个带有设置指南的插件都以这种方式拥有自己的 Setup <name>：`dev`，harness `claude`、`codex` 和 `pi`（例如为一个没有设置好的 agent 输入 `/setup codex`），以及包还没安装时的 `terminal`。
- 从新建对象的入口运行 bot 的 Setup Dev action，并给出仓库的目录，这会打开一个 bot chat，它的第一条消息只显示标题 `Setup Dev (<folder>)`；agent 随这条消息收到下面准备好的 prompt。在命令行上：`operad bot:setup-dev <bot> --path <repository directory>`。

bot 在 chat 的访问级别之下读取仓库并运行它的检查，所以它和任何 chat 一样会询问（见 [access](access.md)）；Setup Dev 不给它额外的权限。它自己不写 `.operad/dev.json`。它提出提议，你会看到该仓库的一个 pending 项。`Review` 显示将要打开的插件（`dev`、`shell` 和 `pool` 中处于关闭状态的那些）、将要写入的 `.operad/dev.json`，以及它所替换的文件（如果有的话）。`approve` 打开这些插件、写入文件并注册仓库，所以稍后在 `serve` reload 之后，`operad dev repo list` 就会显示它。`reject` 不改变任何东西。

bot 不会问你想怎样工作。git 文件夹已经有 `.operad/dev.json` 时，提议保持它现在的工作方式，不管 bot 写了什么：用文件中的 `workIn`，文件没有设置时则是每项工作一个单独的文件夹（`worktree`）。没有 `dev.json` 的文件夹得到 `branch`：agent 在你的文件夹里新建一个分支，在那里一次做一件事（期间最好不要编辑这个文件夹）。想在批准之前换成另一种方式，选 "Change something" 并说明；bot 会按它重新提议，`Review` 会显示文件修改前后的样子。在你的文件夹里工作一次只做一件事，所以这种提议中某个 pool 的 worker 加起来超过 1 时会被拒绝；bot 会问你保留哪一个。bot 的结果会用一句话说明在用哪种方式以及如何切换：在没有任务在运行或占用该文件夹时（要回到你的文件夹，还需要没有任务的文件夹留下），让 bot 修改仓库 `.operad/dev.json` 中的 `workIn`（见 [dev](dev.md#where-a-task-works)）。没有 git 的文件夹只能就地工作。

文件夹不需要 git：没有 git，或者在没有 git 程序的机器上，它按原样设置，就地工作，也不会被问到 git；只有在创建任务时才需要 git。它可以是没有 remote 的 git 仓库：那样 merge 留在本地的 main 分支中。位于另一个 git 仓库内的文件夹会被拒绝，回答中会指出应改用的那个仓库的文件夹。bot 可能写入的每个键都在 [dev](dev.md) 中说明。批准之前请先阅读它的提议：`gate.commands` 中的检查用来判断一项变更是否好到可以进入评审，所以它们应当是你信任的那些。之后请 commit `.operad/dev.json`；operad 从主 clone 读取它。每个指南都在 chat 中以选项的形式提问，从不让你运行 `operad` 命令。

这是交给 bot 的 prompt，其中的 bot 和目录已经填好：

```text
Set up operad's dev for the repository at <repository directory>. dev is operad's way of running coding
agents through verified flows (plan, work, verify, review, merge). Your job is to write a
correct `.operad/dev.json` for this repo and propose it. Do not change source code, do not
write the file yourself, do not commit, push or start anything. Reply in the language I write
to you in.

How to talk to me:

- Ask every question that has choices with your question form (`AskUserQuestion` in claude,
  `request_user_input` in codex, `operad_ask` in pi), never as a list in your reply for me to
  type an answer to. Only when you have no such tool, ask one short question that names the
  choices.
- When something is mine to do outside this chat, say exactly what to do, then ask with the
  form, with the choices "Done" and "I need help". On "Done", check again.
- Never tell me to run an `operad` command.
- Start by saying how many steps are left for me: two (approve the proposal, commit the
  file), or only approving it when <repository directory> is not a git repository.
  After each one, check it and say how many are left.

Reference, if you need a key's details: https://operad.io/docs/dev/ (the full key table)
and https://operad.io/llms.txt.

1. Look at the folder. If <repository directory> has a `.git` entry, run `git remote -v` and find the
   main branch name there. A folder with no git, a machine without the git program, and a
   repository with no git remote are all fine: do not run `git` in a folder that is not a
   repository, do not ask me about git, and leave `remote` out of the file. If <repository directory> is
   inside another git repository, tell me that repository's folder and stop. Check which
   agents are on PATH: `claude`, `pi`. When none is, operad's own pi is the agent.

2. Find this repo's checks. Read CI config (.github/workflows, .gitlab-ci.yml, ...), the
   Makefile, package.json scripts, pyproject, Cargo.toml or whatever applies. Choose the
   commands that CI runs to judge whether a change is good: tests, typecheck, lint, build.
   Each must exit non-zero on failure. Order them fast to slow. Run each once on the
   current checkout; if one already fails on main, tell me instead of hiding it. If the
   repo has no checks, say so and leave `gate.commands` empty.

3. Find what a fresh checkout needs. Each task runs in a fresh checkout, so dependencies
   are not there. Put the install step in `prepare` (for example
   `bun install --frozen-lockfile` or `npm ci`), only if the repo needs one.

4. Write the `.operad/dev.json` text. Use only keys that matter; keep it small. Use the
   `workers` form, never the old `worker` form:

   {
     "name": "<repo name>",
     "remote": "<remote, left out when the repository has none>",
     "mainBranch": "<main branch>",
     "workIn": "branch",
     "workers": { "<agent>": { "use": "<agent>/agent", "args": [] } },
     "prepare": [ ... ],
     "gate": { "commands": [ ... ], "commandTimeoutSecs": 1800 },
     "reviewer": { "use": "<agent>/agent", "args": [] }
   }

   - Workers and reviewer: use agents that are actually installed. If two or more are
     installed, use a different one for the reviewer than for the worker. `use` is
     `<plugin>/<step>`, such as `claude/agent`, `pi/agent`, `codex/agent`.
   - `workIn`: when <repository directory> is a git repository that has a `.operad/dev.json`, keep how it
     works now: the file's value, or `"worktree"` when the file sets none, and the file's
     `concurrency`. Only when there is no such file, it is `"branch"`: the agent makes a new
     branch in my folder and works there, one thing at a time. Do not ask me which way to
     work. With `"branch"`, leave out `concurrency`.
   - Leave `autoDefault` out: a task starts once I confirm it, and nothing merges without me.
   - Do not invent model names or flags. Leave `args` empty unless I give you some.

5. Propose it. Call the operad `command` tool with plugin `bot`, verb `setup-dev`,
   arguments `default` and `<repository directory>`, and the `.operad/dev.json` text as its input. It makes
   a pending item that shows in this chat and in Pending; nothing is turned on or written
   until I approve it. If it refuses, fix what it names and call it again.
   Only when I asked in this chat to work the other way, add the arguments `--work-in` and
   `branch` or `worktree` after `<repository directory>`, on this and every later proposal; without them a
   folder that has a `.operad/dev.json` keeps how it works now. With `branch`, the workers of
   each pool must add up to 1: when they add up to more, ask me which one to keep, and leave
   it with no `count` above 1.

6. Report. Show me the `.operad/dev.json` you proposed, say in one line why you chose each
   check command, worker and reviewer, and list anything you were unsure about. Say in one
   sentence, in plain words, which way of working is in use and how to switch later. With
   `"branch"`: work happens on a new branch in my folder, one thing at a time (best not to
   edit the folder meanwhile), and when no task is running or holding the folder I can ask you
   to change `workIn` in `.operad/dev.json` so that each piece of work gets its own separate
   folder. With the other value: each piece of work gets its own separate folder, and when no
   task is running and no task's folder is left I can ask you to change `workIn` in
   `.operad/dev.json` so that work happens in my folder, one thing at a time. Do not use the
   words clone, worktree or concurrency. When <repository directory> is not a git repository, say only which
   way it works.

7. Ask me with the form to approve it, with the choices "Done" (I approved it), "Change
   something" and "I rejected it". On "Change something", ask what, then propose again. On "I
   rejected it", stop. On "Done", check: call the operad `command` tool with plugin `bot`, verb
   `setup` and the arguments `default`, `dev` and `<repository directory>`, and with plugin `dev`, verb `repo`
   and the argument `list`. It is registered when the list names <repository directory>; that can take a
   moment. If it is not there, say what you found, point me to Pending, and ask again.

8. When <repository directory> is a git repository, ask me to commit `.operad/dev.json` (operad reads it
   from the main clone): in a terminal in <repository directory>, `git add .operad/dev.json`, then
   `git commit -m "Set up dev for operad" .operad/dev.json`, or the same in the git app I
   use. Ask with "Done" and "I need help". On "Done", check that
   `git ls-files --error-unmatch .operad/dev.json >/dev/null && git diff --quiet HEAD -- .operad/dev.json`
   exits 0: the file is tracked, and neither staged nor changed after the commit. It fails for
   an ignored file, a file only added, or a tracked file with uncommitted changes.
```

准备好之后，回到 chat，说出你想做的事，例如 "add a greeting to <repository>"。你不需要输入 `operad serve` 或 dev 命令。
