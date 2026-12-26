# Changelog

## 0.2.8 — 2026-12-27

**性能：思考块很多的长会话切回不再卡顿（[issue #2](https://github.com/Fo-Rimuru/dsh-thinking-panel/issues/2)）。**

长会话（实测 88 个默认折叠的思考块）切到别的会话再切回，主线程被阻塞约 4.5–4.6 秒，
其中 `RecalcStyle` 约 4.3 秒：折叠态仍为每个已完成思考块跑完整 `MarkdownText` 预览，
并在 layout effect 与 ResizeObserver 首次通知里同步读 `scrollHeight` / `clientHeight`，
几十上百个面板挂载时这些同步样式/布局工作叠加成长任务。

- 折叠且静态（`!running && !expanded`）的思考块只渲染轻量纯文本快照
  （`staticPreviewText`：剥离代码围栏/行内代码/标题/强调/链接语法，超 800 字符保留尾部）；
  用户点开时仍由原始 `MarkdownText` 渲染全文，`running` 中的实时预览逻辑保持原样
- 折叠且静态的面板跳过全部同步布局测量：挂载不贴底、不进测量队列、不建 ResizeObserver；
  展开或恢复运行后各守卫自动失效，滚动与「回到底部」在展开态照常可用
- 其余面板（运行中 / 展开）的测量改为共享 `requestAnimationFrame` 合并队列
  （`scheduleMeasure`），同一帧同步布局只做一次
- 实测：切回长会话 4.55s → 0.39s（issue #2 作者的同机 A/B）；独立复现（49 个面板，
  DSH NEXT 2.0.29-next）long task 1175ms → 178ms（issue #2 评论的二级 A/B）
- 自检新增 11 条 issue #2 断言（轻量快照、零布局读取、超长截断、运行中对照组、
  展开态回归、三处接线静态回归）

## 0.2.7 — 2026-12-15

**适配 DSH 0.3.0-rc.2：放宽兼容声明，实机回归通过。**

DSH 0.2.2-rc.3 起的插件兼容性预检优先读取顶层 `engines.dsh`（声明了它就不再检查
peerDependencies）；旧声明 `>=0.2.0-rc.1 <0.3.0-0` 在升级到 0.3.x 时会整条禁用本插件。

- `engines.dsh` 放宽为 `>=0.2.0-rc.1 <0.4.0-0`（覆盖 0.2.x 与 0.3.x）
- 隔离环境（DSH 0.3.0-rc.2 + Node 26.15.0）实测通过：插件详情页与自检三项正常、
  assistant-step 遮蔽渲染、思考面板（标题/预览/展开）、自动展开过程组、设置页
- 浏览器控制台 0 错误、0 异常；未改动运行时代码（`client.js` / `index.js` / `self-update.js`）

## 0.2.6 — 2026-11-07

**设置页不再内嵌整篇 README。**

DSH 的插件详情页在没有 `meta.detail` 时会回退显示包的 README（实现见
`@deepseek-ai/dsh-plugin-detail` 的 `readPackageDocument`：先按语言链查
`locale/<language>.json` 的 `meta.detail`，没有再读 README）。此前 0.2.x 的
`locale/*.json` 只声明了 `meta.title` / `meta.description`，于是整份 README
（安装步骤、GitHub 直装、自更新、安全性说明、FAQ、许可……）被搬进了设置页。

- 新增 `docs/detail.zh.md` 与 `docs/detail.en.md`：只保留一句功能说明和一句「设置即时生效」
- `locale/zh.json`、`locale/en.json` 的 `meta.detail` 分别指向这两个文件
- 设置页现在只显示：标题、版本、一句功能说明、以及插件自己的设置项与自检
- README 内容不变，仍只用于 GitHub 首页

验证：`node tools/verify.mjs` → 266 passed / 0 failed / 23 skipped。

## 0.2.5 — 2026-11-07

**适配 DSH 0.2.2-rc.1：`fileMentions` 改由 slot inject 提供；向下兼容 0.2.1-rc.5 及更早。**

DSH 0.2.2-rc.1 从 `ChatNodeOwnerProps` 删除了 `fileMentions`，改由每个
`conversation.chat.node` 注册者在 `inject` 里自行提供（官方 assistant-step 的实现是
`ctx.get("chatFileMentions")?.forClosing(owner, sessionId, getFileTriggerProps)`）。
插件原先只从 owner props 解构，且有 `if (!fileMentions …) return undefined` 守卫，
所以在 0.2.2-rc.1 上**不报错、自检也正常**，只是助手正文里的文件路径静默失去可点击。

- `client.js` 在遮蔽 `assistant-step` 的 `ctx.slots.register({…})` 中补 `inject`：
  `inject: (sessionId) => ({ fileMentions: (owner, getFileTriggerProps) => … })`，
  从可选的 `chatFileMentions` 服务取 `forClosing(owner, sessionId, getFileTriggerProps)`
- 服务不存在、`ctx.get` 不存在（老版本 DSH）或 `forClosing` 抛错时，`fileMentions` 返回
  `undefined`；组件原有的守卫会保持「正文照常渲染、文件路径不可点」的降级路径，不抛错
- 旧版（0.2.1-rc.5 及更早）由 ChatView 直接把 `fileMentions` 放在 owner props 里；slot 的
  合并顺序是「owner 覆盖 inject」，因此这段注入在旧版上只是无害冗余，行为不变
- 未改 `foldedReplies`：0.2.2-rc.1 新增「收起后显示的回复」设置且默认值为 `all`，
  官方用 `usePresentation` 读取；该 hook 源是 ui-chat 私有的 `presentation` store，
  插件注册时拿不到公开通道。硬接内部 `configForms` 会引入对 0.2.2 私有设置结构的依赖，
  故本次保持旧判断，详见 README「已知限制」

验证：`node tools/verify.mjs` → 266 passed / 0 failed / 23 skipped（0.2.4 基线为
255 passed / 0 failed / 23 skipped；新增 11 项针对 inject 契约与降级路径的断言）。
隔离环境 DSH 0.2.2-rc.1（DSH_HOME=`rc5-home`，端口 47900）实测插件启用、自检三项正常、
组件运行中、`/dsh-thinking-panel/update/status` 返回 200，控制台无插件相关 JS 报错。

## 0.2.4 — 2026-11-02

**适配 DSH 0.2.1-rc.5 的 `<signature>` 思考链剥离。**

DSH 0.2.1-rc.5 起，模型会在思考文本前输出 `<signature>…</signature>` 签名块，官方
`ReasoningRow` 在渲染前调用 `reasoningText()` 把它整段剥掉（纯签名时整行不渲染）。本插件遮蔽了
`assistant-step` 键、自己绘制思考面板，拿不到这层预处理，0.2.3 在 rc.5 上会把裸标签直接显示给用户。

- `client.js` 新增模块级 `reasoningText()`，与 `@deepseek-ai/dsh-client-ui-chat` 的出厂实现
  **逐字同语义**（流式未吐完的前缀、`<` 开头但非签名、未闭合、CRLF 换行都按官方处理）
- 「已思考（用时 X 秒）」标题、折叠态多行滚动预览、展开后的完整推理、复制按钮统一使用剥离后的文本
- 纯签名（剥离后为空或纯空白）的 reasoning 块整块跳过；同一步里其它块照常渲染，
  不会把整个 assistant-step 变成空白（与官方整行隐藏不同，因为插件自绘的是整条消息）
- 降级路径（取不到 `ui-primitives`，纯文本兜底）同样剥离
- 不含 `<signature>` 前缀的文本原样返回，DSH 0.2.0-rc.1 ~ 0.2.1-rc.4 行为不变（幂等）
- `package.json` 补上 `engines.dsh: ">=0.2.0-rc.1 <0.3.0-0"`（此前只有 node 声明）

验证：`node tools/verify.mjs` → 255 passed / 0 failed；与官方实现 20,021 条输入差分对比 0 差异；
rc.2 上 40 个渲染场景与 0.2.3 逐帧一致。

> 更早版本（0.2.0–0.2.3）的改动见 [GitHub Releases](https://github.com/Fo-Rimuru/dsh-thinking-panel/releases)。
