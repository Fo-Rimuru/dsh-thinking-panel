# Changelog

## 0.2.7 — 2026-12-15

**适配 DSH 0.3.0-rc.2：图片块改走 root factory；engines 放宽到 `<0.4.0-0`；向下兼容 0.2.x。**

DSH 0.3.0-rc.1 从 `ChatNodeOwnerProps` 删掉了 `renderMessageImages`，把 assistant 消息里的
图片改由 `conversation.chat.message.images` 槽渲染（@deepseek-ai/dsh-client-ui-chat 的
`register-node-renderers.ts`）。插件在自己的 assistant-step 渲染器里原本只认那个 owner prop，
且有 `try { … } catch { … }` 兜底，所以在 0.3 上**不报错、自检也全绿**，只是图片整组静默消失。

- `client.js` 图片块改成双通道：先认 0.2 的 `renderMessageImages`，没有就调
  `renderFactorySlot('conversation.images.content', { images, loadImage, align: 'start' })`
- 为什么不是「插件也声明这个 children」：0.3 的槽是**children 声明即授权**，同一个 key 全局只能被
  声明一次（ui-slots 的 `register` 会抛 `slot "…" is already declared`），而出厂 assistant-step
  已经声明过它 —— 插件抢不到，抢了会让整个槽注册失败
- 改走 factory 是出厂自己那条路：出厂那个 `conversation.chat.message.images` 条目本身就只是
  `renderFactorySlot('conversation.images.content', …)` 的一跳；而 `renderFactorySlot` 是发给
  **每个**槽条目的标准 prop（ui-renderer 的 `standardKit`），不做 children 授权检查
- 图片组新增 `loadImage` 透传；失败日志从 `renderMessageImages failed` 改为
  `image gallery failed`（两代通用）
- `package.json`：`engines.dsh` 由 `>=0.2.0-rc.1 <0.3.0-0` 放宽为 `>=0.2.0-rc.1 <0.4.0-0`。
  0.3 的 Node 侧 API（`ctx.inject` 可选语义、`chatFileMentions`、设置页注册）插件早在 0.2.5
  就按运行时契约写好了，这次没有结构变更
- `tools/verify.mjs`：新增 0.3 形的组件用例（只有 `renderFactorySlot`、没有
  `renderMessageImages`）、两代都没有时不抛错、`loadImage` 透传、「先认 0.2 再退 0.3」的源码断言；
  规格交叉比对同时接受 0.2 与 0.3 的出厂写法
- `tools/verify.mjs`：**自检改成与开发机设置隔离**（把 `DSH_HOME` 指到临时目录）。
  Host 半部的 mode 以 `%DSH_HOME%/plugin-data/dsh-thinking-panel/settings.json` 为准，
  本机存过 `mode=auto` 时 zh / en / off 三组断言会全部对着存下来的值跑，报 4 条与代码无关的假失败

验证：`node tools/verify.mjs` → 275 passed / 0 failed / 24 skipped（0.2.6 基线 271/0/23；
新增断言来自 0.3 图片通道与双代兜底）。隔离实例（DSH_HOME=独立目录，端口 19390，
DSH 0.3.0-rc.2）实测：插件正常激活、思考面板正常渲染（标题/耗时/复制/折叠）、
含图片的历史消息组图正常显示、控制台无插件相关报错。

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
