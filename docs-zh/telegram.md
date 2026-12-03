---
description: Telegram 插件：从 Telegram 与 bot 的 chat 对话，并在那里回答等待你的事项。
---

# Telegram {#telegram}

`telegram` 插件让你从 Telegram 给 bot 写消息，并在那里回答等待人处理的事项。你发的消息会在某个 bot 上打开一个 [chat](chats-and-bots.md)；bot 的回复回到 Telegram；agent 提出的问题会作为一条消息送达，每个选项对应一个按钮。新 home 中它是开启的；在[设置好](#set-it-up)之前它什么也不做，并且只在 `operad serve` 运行时工作。

## 为什么需要它 {#why-it-exists}

手机 app 和终端不一定随手可用，而 Telegram 总是在手边。这个插件把同样的 chat 和同样的 pending 项放进你本来就开着的对话里。没有任何东西是副本：chat 就是 app 里显示的那个 chat，在 Telegram 里回答的事项，在所有地方都算已回答。

## 设置 {#set-it-up}

在与 bot 的 chat 中，按 **Connect Telegram**（在还没有消息的 chat 中），写下你想连接 Telegram，或者输入 `/setup telegram`。bot 会一步步带你完成，你的每个回答都在那个 chat 里完成：

1. 在 Telegram 里与 [BotFather](https://t.me/BotFather) 对话，用 `/newbot` 为 operad 创建一个**新的 bot**。不要复用其他程序已经在用的 bot：Telegram 只允许一个客户端为某个 token 拉取更新，所以两个程序共用一个 token 会互相抢走消息，其中一个会停止工作。
2. 把 BotFather 给你的 token 粘贴到 chat 中出现的隐藏输入框里（Pending 中也有）。这个输入框最多保留十分钟；过了之后再向 bot 要一次。operad 会向 Telegram 核对 token，Telegram 不接受时会再问一次。token 不会进入 chat、agent 的上下文、history、日志行或错误信息。不要把它作为 chat 消息发出。
3. 在 Telegram 里给你的新 bot 发任意一条消息。回到 chat，按名字选出你的账户；你不需要知道自己的 user id。
4. 批准把你的账户加入 `telegram.users` 的 proposal。
5. 再给 bot 发一条消息：第一条没有被转交。chat 会在 `telegram.bot` 指定的 bot（默认是 `default`）上打开，回复会到达同一个 Telegram 对话。

不需要重启。正在运行的 `operad serve` 会在几秒内用上新的或改过的 token，批准会让它重新读取设置。

第 3 步中提供的账户，是 `telegram.users` 为空期间给 bot 写过消息的账户。任何找到这个 bot 的人都可以给它写消息，所以只选你自己的。之后要允许另一个账户，把它的 id 加到 `config.json` 的 `telegram.users` 中：发送者的名字只在没有列出任何人时保留，所以 proposal 这条路是用来设置第一个账户的。`telegram.users` 只能由人修改：唯一能修改它的 proposal 只会加入设置期间保留的一个发送者，别的什么都不做。

要改为手动设置，运行 `operad secret set telegram token`，并把你的 user id 写进 `config.json`。要查到你的 id，给 Telegram 账户 @userinfobot 发 `/start`；它会回复你的数字 id：

```json
{
  "plugins": {
    "telegram": {
      "settings": {
        "users": [123456789],
        "bot": "default",
        "pending": ["dev"]
      }
    }
  }
}
```

## 设置项 {#settings}

| 键 | 类型 | 默认值 | 允许的值 | 何时生效 | 错误的值 |
|---|---|---|---|---|---|
| `telegram.users` | integer 数组 | `[]` | Telegram user id | `operad serve` 重新读取 `config.json` 时，修改这个文件就会触发 | 被 schema 拒绝；未列出的用户会被记录，且不会启动任何东西 |
| `telegram.bot` | string | `"default"` | `bot` 部分中的 bot 名称 | `operad serve` 启动时；在已列出的用户首次写消息时使用，其 chat 关闭后再次使用 | 被 schema 拒绝；未写出的 bot 会在消息打开 chat 时被拒绝 |
| `telegram.pending` | string 数组 | `[]` | 插件名称，例如 `dev` | `operad serve` 启动时 | 被 schema 拒绝 |

密钥是 `token`，在 chat 中设置（见[设置](#set-it-up)），或用 `operad secret set telegram token` 设置。`serve` 运行时，修改会在几秒内生效。

## 已列出的用户能做什么 {#what-a-listed-user-can-do}

id 在 `telegram.users` 中的用户，在与 bot 的私聊中：

- 向 chat 写消息。第一条消息在 `telegram.bot` 指定的 bot 上打开一个 chat，并把它绑定到该 Telegram 对话；之后的消息进入同一个 chat。每个已列出的用户都有自己的 chat。chat 关闭后，下一条消息会打开新的 chat。这条消息是你的：它算作由你写出，发送者是你的 Telegram user id，run 的 history 会注明是哪条 Telegram 消息启动了它。
- 点按钮回答问题。一次点按算作你的回答，以你的 Telegram user id 给出；当 action 要求确认时，它也算作确认。带有一条要你运行的命令的问题（例如 pi 的登录），会把这条命令放在问题下方单独的一段。要求填写密钥（例如 API key）的问题没有按钮：请在 app 中回答。对它的消息的回复不会转交给任何东西，并且会请你删除它。不要把密钥作为普通消息发送：那会进入 chat。
- 通过回复消息来回答要你用自己的话作答的问题，例如要求输入文字的登录步骤；这条回复就是答案。它同时提供选项时，点一个或者回复都可以。有多个问题的表单以每个问题一条消息的形式送达：在各自的消息上分别回答，顺序不限。每条消息随后以 `answered: X` 结尾，最后一个问题有了答案时表单才发出。在那之前该事项仍在等待，在 Telegram 中给出的答案无法在那里修改；在 app 中回答这个表单会替换所有答案。一条回复最多 4000 个字符。表单的每个问题都有一个 **Skip** 按钮，让这个问题不作回答。Telegram 不能一次选多个选项：这样的问题如果也接受你自己的话，会列出选项，并把回复当作这些话；只接受选项的，会提示你在 app 中回答；表单的其他问题仍在各自的消息中提出。
- 通过回复消息来回答需要文字的事项，例如 reject。如果有多个这样的 action，回复以 action 的名称加冒号开头，例如 `reject:`。不是对这类事项的回复的文字，是发给 chat 的普通消息。
- 回答 `telegram.pending` 中列出的插件的事项。设为 `["dev"]` 时，`dev` 插件的 merge 和 confirm 事项可以从 Telegram 回答。
- 输入 `/pending` 查看现在有哪些事项在等人处理，来自每个插件，不管 `telegram.pending` 列了什么。每个事项以[会发送什么](#what-is-sent)中描述的那种消息送达，已经在该对话中打开着的事项不会再发一次。
- 输入命令，例如 `/model sonnet`、`/effort high`、`/close` 或 `/help`。它立即运行，在 chat 的 transcript 中留下一条记录，永远不会到达 agent。接受一个选项的命令在不带选项发送时，会用按钮来回应。

其他人什么都做不了。未列出的用户发来的消息，以及群组中的每一条消息，都会被记录，但不作任何回应：不会打开 chat，也不会启动任何东西。未列出的用户的点按不算数。没有列出任何人期间，私聊写消息的账户的 id 和名字会被保留，供设置时显示。

## 命令 {#commands}

Telegram 在消息输入框下方显示 chat 的命令：要输入的名称，以及 action 声明的那一行描述。这个列表跟随 chat；chat 关闭后没有可用的命令，新的 chat 会把列表带回来。名称不被 Telegram 菜单接受的命令（菜单只接受小写字母、数字和下划线，最多 32 个字符）不会出现在菜单里，但输入它时仍然会运行。

命令像其他文字一样输入，`/model@your_bot sonnet` 与 `/model sonnet` 相同。Telegram 自己的 `/start` 会回一句简短的问候，指向 `/help`；它永远不会到达 agent。在你还没有 chat 时输入的命令会打开一个 chat，和第一条消息一样。

接受一个选项的命令，例如 `/model` 或 `/effort`，不带选项发送时不会运行，而是为每个选项回一个按钮。选项多到放不下时，`«` 和 `»` 打开其他页。点按其中一个会带着该选项运行命令，按钮消失，消息以 `chosen: <choice>` 结尾。输入的命令返回的内容会作为一条消息发回，所以 `/help` 列出命令，`/close yes` 会说 chat 已关闭。只有已列出的用户的命令会运行；其他人发来的命令会被丢弃，不作回复。

## 会发送什么 {#what-is-sent}

- 绑定到 Telegram 的 chat 的每条回复，以及说明回复失败的那一行。Markdown 会被精简为 Telegram 能显示的内容（粗体、斜体、代码、链接；标题和列表变为普通行），较长的回复会分成多条消息发出。发送失败会以逐渐变长的等待重试。插件第一次运行之前写出的回复不会发送。
- 正在输入的提示。绑定到 Telegram 的 chat 的回复正在写的时候，那个 Telegram 对话会显示 bot 正在输入；回复或失败行被记录下来，或者回复结束、失败或被停止时，它就停止。
- 命令返回的内容，以及 `/start` 回的问候。
- 回复的进度，以一条不断被编辑的消息呈现。agent 写出第一段文本或开始一次工具调用之后，这条消息显示它目前已写的内容和仍在运行的工具调用。它最多每两秒变化一次，并且只在文本有变化时才变；文本很长时显示它的末尾。回复完成后，回复作为新消息到达（这样手机只通知你一次），进度消息被删除。失败或被停止的回复会移除它，或把它替换为失败行。在有内容可显示之前什么都不显示，进度编辑失败也绝不会妨碍回复送达。
- 绑定到 Telegram 的 chat 中每个等待的事项（chat 的问题、它的 agent 提出的 proposal、它的消息在等的登录，或那次登录提出的问题），以及 `telegram.pending` 中列出的插件的每个事项（发给每个已列出的用户）。它是一条消息，每个选项一个按钮；有多个问题的表单则每个问题一条消息。不回答任何东西的按钮，例如 proposal 的 `review`，会发送它显示的内容，按钮保留。从任何地方（Telegram、app、命令行）回答之后，按钮消失，消息以 `answered: X` 结尾，X 是所选的选项。点按一个已被回答的事项会提示这一点，不做任何改动。
- `/pending` 发送的内容：先是简短的一行，说明有多少事项在等，然后每个等待的事项以上面那种消息发出。已经发过且仍然开着的事项不会再发一次，计数行会说明有多少个已经发过；没有事项在等时，这一行会说明这一点。

## 重启 {#restarting}

插件把它已读取和已发送的内容保存在 `<home>/telegram/` 下。`serve` 停止后再启动，不会有消息被写两次，不会有回复被发两次，也不会有遗漏。已停止的进程留下的进度消息会在下一次启动时删除。

## 无法工作时 {#when-it-does-not-work}

- `not set up: the telegram plugin has no bot token`（在插件的日志中）：让 bot 连接 Telegram，或运行 `operad secret set telegram token`。
- 没有出现隐藏输入框：`operad serve` 没有在运行，或者之前的输入框仍在 Pending 中等待。
- 没有提供你的账户：在 token 被接受之后，在私聊中给 bot 发一条消息。
- bot 不回应任何人：该 id 不在 `telegram.users` 中，或消息是在群组里发的。
- 来自 bot 的消息不再到达，而另一个程序使用同一个 token：为 operad 单独做一个 bot。
