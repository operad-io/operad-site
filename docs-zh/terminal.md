---
description: 由 operad serve 保留的终端：在任何文件夹中运行任何命令或 shell，只能从这台 Mac 使用。
---

# 终端 {#terminals}

终端在一个文件夹中运行一条命令，由 `operad serve` 保留，所以关掉显示它的窗口之后它还在运行。可以用它在任务的 worktree 中跑开发服务器，在项目文件夹中开一个 shell，或者显示 agent 自己的界面。这一页讲终端做什么；它的路由和事件见 [HTTP 页](http.md#terminals)。

## 打开它 {#turn-it-on}

新 home 中 `terminal` 插件是开启的。在之前创建的 home 中，启用它：

```sh
operad plugin enable terminal
```

如果 `serve` 没有自己重新加载，就重启它。在安装版的 operad 中，插件的包会下载到 home 中：`operad serve` 在开始服务后于后台下载，然后重新加载，所以任何一次启动都不用等它。在那之前 `terminal` 没有设置好（`/setup terminal`，Setup Terminal）。下载失败会写进 `<home>/store/logs/terminal/install.log`，并在 `serve` 下次启动时再试；`operad plugin enable terminal` 会立即尝试，并说明失败的原因；批准 bot 再次开启 `terminal` 的 proposal 时也是如此。无论包是怎样安装的，它一到达，正在运行的 `serve` 就会重新加载。要关闭终端：`operad plugin disable terminal`。客户端通过 HTTP 打开终端，所以 [`http.enabled`](http.md#the-http-section) 必须为 true。没有打开终端的 `operad` 命令。

## 可以启动什么 {#what-you-can-start}

- **任何命令行。** 它在你的登录 shell 中以 `$SHELL -ilc <command>` 运行，所以能看到你的 shell 设置的 `PATH` 和变量。`TERM` 是 `xterm-256color`。
- **一个 shell。** 空的命令行会打开登录 shell 本身。
- **一个 agent。** 对 `claude`、`codex` 和 `pi` 中每个已启用、且 agent 在这台机器上的 harness，客户端可以提供一条预先填好的命令行：harness 的 `command` 设置中的那条；你的 `PATH` 上没有 pi 时，是 operad 安装的 pi；否则是 agent 的名字。它是一条普通命令：用的是 agent 自己的界面和登录，而不是访问 profile。flow 和 chat 不使用终端。

文件夹可以是运行 `serve` 的机器上任何已存在的文件夹，包括你的 home 文件夹，以绝对路径给出（`~` 不展开）。不存在的文件夹和文件会被拒绝。当它是你用 `dev` 注册的仓库，或它的某个 git worktree（例如任务的 worktree）时，终端会说明是哪个仓库，这样客户端可以按项目给终端分组。在其他任何文件夹中的终端，包括仓库内部的文件夹，都没有仓库。

两个 worktree 跑同一个开发服务器时，会争抢它的端口。

## 终端如何结束 {#how-a-terminal-ends}

没有客户端连接时，终端照样运行。它在以下情况下结束：

| 发生了什么 | 你看到什么 |
|---|---|
| 它的命令结束 | 终端带着退出码留在列表中（被信号结束时是 128 加上信号编号），直到你关闭它 |
| 你关闭它 | 它启动的一切都被停止，它离开列表 |
| 它的文件夹被删除 | 它被停止，并显示 `stopped because its folder was removed` |
| `serve` 停止或重启 | 每个终端都结束，新的 `serve` 一个也不列出，`serve` 为加载变更的代码而自己重启时也是这样 |

命令留下还在运行的东西，例如后台任务，在终端结束之后继续运行。关闭已结束的终端、删除它的文件夹或停止 `serve` 会停止它。把自己变成守护进程的程序不受影响；在 macOS 上，只由系统自带程序组成的任务找不到。

`dev` 在 merge 之后清理任务时，任务 worktree 中的终端会在 worktree 被删除之前停止。任务的检查 worktree 中的终端，在 `dev` 重新创建那个 worktree 时也会被停止。被取消或被拒绝的任务保留它的 worktree，它的终端继续运行。你自己删除的文件夹大约一秒内就会被察觉。

你自己写在 [`dev.hooks.afterMerge`](dev.md#work-review-integration-and-cleanup) 中的清理命令，如果写到了 `$OPERAD_WORKTREE` 或运行 `git worktree remove`，会先停止它们。

## 重新连上 {#coming-back}

再次连接的客户端会得到当前屏幕和它上方最多 5000 行，然后是新的输出。当程序打印的速度远远快过读取的速度时，它的部分输出会被略去，`serve` 的 `terminal` 插件的日志会说明这一点。

## 只限这台 Mac {#this-mac-only}

终端就是你机器上的一个 shell。启动终端、在其中输入、调整大小、关闭、任何其他改动，以及读取它的屏幕，都只能从运行 `serve` 的机器上通过 loopback（`http://127.0.0.1:<port>`）进行。来自你的网络或 tailnet 的请求，包括经你机器上的代理转发的请求，都会被拒绝。其他设备仍然可以读取列表，其中有每个终端的命令行、文件夹和状态。和任何请求一样，它需要 token。
