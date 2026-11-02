# Changelog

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
