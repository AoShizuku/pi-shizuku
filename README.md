# pi-shizuku

Shizuku 系列 [pi](https://github.com/earendil-works/pi) 插件：一组给 pi 用的插件，以及它们共用的设计约定。

每个插件是一个独立仓库、独立安装，装几个都行；装在一起时，它们共用同一条左栏、同一套颜色和交互，并且能在 `/shizuku` 里统一设置。

## 插件

| 插件 | 说明 |
| --- | --- |
| [pi-bettertui](https://github.com/AoShizuku/pi-bettertui) | 重排对话区渲染：紧凑工具行、只读活动分组、固定高度的思考窗口。 |
| [pi-editor](https://github.com/AoShizuku/pi-editor) | 把输入框搬到共享左栏（`❯` 在第 0 列、正文从第 2 列起），粘贴的图片显示为 `[Image #N]` 附件。 |
| [pi-hud](https://github.com/AoShizuku/pi-hud) | 输入框下方的三行状态栏：模型与思考档位、上下文进度与 token 用量、本轮工具统计。 |
| [pi-effort](https://github.com/AoShizuku/pi-effort) | `/effort` 滑杆，左右方向键切换思考档位，档位集合与 `/thinking` 一致。 |
| [pi-autotitle](https://github.com/AoShizuku/pi-autotitle) | 新会话首轮结束后自动生成 session 标题。 |
| [pi-clear](https://github.com/AoShizuku/pi-clear) | 把 `/clear` 还回来，作为内建 `/new` 的别名。 |
| [pi-ask-user](https://github.com/AoShizuku/pi-ask-user) | 结构化提问：单选 / 多选、备注、预览。 |
| [pi-subagent](https://github.com/AoShizuku/pi-subagent) | 把有界的子任务派给一个全新的进程内会话，隔离上下文窗口。 |
| [pi-background-shell](https://github.com/AoShizuku/pi-background-shell) | 后台跑长命令不阻塞当前回合，命令退出时唤醒 agent。 |
| [pi-memory](https://github.com/AoShizuku/pi-memory) | 跨会话的项目记忆：`MEMORY.md` 索引 + 一主题一文件；`/memory` 面板浏览、查问题、删除。 |
| [pi-dsweb](https://github.com/AoShizuku/pi-dsweb) | `web_search` / `web_fetch` 工具，后端走 DeepSeek 官方的 Search & Fetch API。 |
| [pi-provider](https://github.com/AoShizuku/pi-provider) | 面板化管理自建 provider 与 model：预设新增、`/models` 拉取对比、逐字段标来源的参数编辑。 |
| [pi-sessions](https://github.com/AoShizuku/pi-sessions) | `/sessions` 会话列表：预览最后一轮对话，可搜索、恢复、重命名、删除。 |
| [pi-shizuku-settings](https://github.com/AoShizuku/pi-shizuku-settings) | `/shizuku` 统一设置面板：上面所有插件的设置集中浏览、搜索、修改。 |

npm 包都在 `@aoshizuku` scope 下，安装任意一个：

```bash
pi install npm:@aoshizuku/pi-hud               # 从 npm 安装
pi install git:github.com/AoShizuku/pi-hud     # 或从 GitHub 安装
```

插件按 pi 1.5.x 开发，在 1.5.2、1.6.0、1.7.0 和 1.8.0 上测试通过。pi 1.8.0 在 Windows 上要用 `pi-background-shell` 0.1.2 及以上。

## 设计语言

画在终端里的插件（transcript 行、底部面板、浮层、输入框、HUD）共用一套视觉与交互约定：颜色语义、符号、选中行、按两次确认、浮层、提示行。
总表见 [`design_style.md`](design_style.md)。给这组插件写新插件，或者想让自己的插件和它们放在一起不违和，先对照它。

## 跨插件约定

### 左栏约定（gutter）

画在终端里的插件（transcript 行、输入框、footer）共用一条左栏：

```text
col 0   标识符：● ✓ ✻ × ! ❯ 等；没有标识时是空格（思考块、摘要这类「过程行」不带标识）
        运行中统一用 accent 色的 ●；排队仍用 ◌；不用 ◐ 或 nerd font 图标：前者回退字体，后者比一格宽、压字
col 1   空格
col 2+  内容
分隔线  铺满整行，不缩进
```

```text
● Read (src/index.ts) · 40 lines          ← 工具行
  └ Grep (/x/ in src) · 3 matches         ← 子项连线落在内容列
● 我先看参数解析，再补测试。              ← assistant 正文
✻ Worked for 2m 5s · 7 tools              ← 轮次摘要
──────────────────────────────────────
❯ 输入框                                  ← pi-editor
──────────────────────────────────────
  [model | high] | demo-app git:(main)    ← pi-hud，整块缩进 2 列
```

**为什么要约定。** pi 原生只有一个 `outputPad`（0 或 1），每个组件各自加左边距，结果一屏上有 0、1、2、3 四个左边界：
输入框和 HUD 贴着第 0 列，assistant 正文和工具标识在第 1 列，`Worked for` 在第 2 列，工具名在第 3 列。
标识符和正文挤在同一列，视线没有一条可以落脚的竖线。把标识统一挤到左侧两列，内容统一从第 2 列开始，
从对话区到输入框再到 HUD 是一条贯通的空白栏，标识在栏里，正文在栏外。

**怎么落实。**

- 宽度 `GUTTER = 2` 在每个插件里各写一份常量，不为一个数字建共享包。
- 用 `renderShell: "self"` 自己画的工具行、自定义消息**不再跟随 `outputPad`**：标识固定在第 0 列。
  `outputPad` 只剩下决定 pi 原生组件的边距，而那部分由 `pi-bettertui` 接管成同一套左栏。
- 关掉 `pi-bettertui` 时 pi 原生组件回到第 1 列，和自己画的行会差一列——这是「关掉插件」的预期代价，不为它兼容。

各插件的具体做法见 [pi-bettertui](https://github.com/AoShizuku/pi-bettertui/blob/main/DESIGN.md)、[pi-editor](https://github.com/AoShizuku/pi-editor/blob/main/DESIGN.md)、[pi-hud](https://github.com/AoShizuku/pi-hud/blob/main/DESIGN.md) 的 `DESIGN.md`。

### 图片引用行约定

`pi-editor` 提交带图片的消息时，在文末追加一块引用行；`pi-bettertui` 把这块从用户消息色块里拿掉，在色块下面每张图挂一行。
两个插件之间只靠这段文本格式联系：

```text
看看这个 [Image #1]                                   ← 正文，占位符原样保留

[Image #1: <绝对路径> · 2328×1692]                    ← pi-editor：一张图一行
[Image #2: <绝对路径> · 800×600 · not attached]       ← 模型不支持图片，只发了路径

[Image: original 2328x1692, displayed at …]           ← pi 自己追加的缩放 / 转换 / 省略说明
```

- 引用行固定写成 `[Image #N: 路径 · 字段 · 字段]`，字段只有 `W×H`（原图尺寸）和 `not attached` 两种。不用 `[Image #N]: 路径`：
  那是 Markdown 链接定义，pi 原生渲染会把它吞掉，并把正文里的 `[Image #N]` 画成链接。
- 引用块和 pi 的说明都在文末，中间只有空行；`pi-bettertui` 从末尾往上取，碰到第一行别的内容就停。
- 改格式时两边一起改；`pi-bettertui` 仍认旧的 `[Image #N]: 路径`，已经发出去的历史消息照样能整理。

```text
❯ 看看这个 [Image #1]
  ├ Image #1 · 2328×1692 → 2000×1454
  └ Image #2 · 800×600 · not sent · model has no image input
```

### 设置协议

插件通过 `pi.events` 向 [pi-shizuku-settings](https://github.com/AoShizuku/pi-shizuku-settings) 声明自己的设置项，协议见它的 `DESIGN.md`。
协议文件逐字节复制进各插件（`src/shizuku-settings.ts`），插件之间没有包依赖，不装 pi-shizuku-settings 也照常工作。

## 贡献

Issue 和 PR 请提到对应插件的仓库；跨插件的约定问题提到这里。各仓库由维护者统一同步，PR 合并后会正常显示为 Merged。

## License

MIT
