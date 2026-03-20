---
name: youtube-deep-summary
description: >-
  Fetches YouTube video metadata and available text (description, captions,
  or transcript when tools permit), produces a structured Chinese deep summary,
  and writes a single HTML page. It can also package the result for public
  access via Netlify when requested. Use when the user provides a YouTube
  link, asks for 视频深度摘要/YouTube摘要/summary网页, or wants a
  shareable/public link.
---

# YouTube 视频深度摘要（HTML 单页）

## 何时启用

用户给出 **YouTube 链接**（或明确要「深度摘要 / 摘要网页 / 与之前同格式的总结」）时，按本技能执行。

## 硬性规则

1. **不编造**：无字幕、无元数据、无画面时写明原因与替代方案；不虚构金句、时间戳、观看量。
2. **金句**：须来自字幕/转写/视频描述等可核对文本；不确定标注「（转写）」。
3. **语言**：正文中文；HTML `lang="zh-CN"`，`charset=UTF-8`。
4. **自动化**：优先用可用工具抓取 `watch` 页元数据与描述；尝试字幕接口；不可用则明确降级（仅描述+提纲），勿要求用户配置 MCP。
5. **长视频**：≥60 分钟 → 时间轴 **10–14** 段，覆盖全程；见 [reference-output-spec.md](reference-output-spec.md)。

## 执行顺序

1. **元数据**：标题、频道、时长、发布日期、观看次数（不可得则标注）、原始链接。
2. **文本**：优先字幕/逐字稿；无则转写（若环境支持）；再退化为 **公开描述 + 分段提纲**。
3. **分析与结构**：区分 **观点 / 证据 / 推理链 / 结论**；访谈则区分提问与作答（以文本为据）。
4. **关键画面**：默认不生成（已取消关键画面区块）；除非用户明确要求且能可靠获取画面线索，否则不写。
5. **交付（本地输出）**：
   - **默认**：在用户指定路径或项目根写入 `youtube-deep-summary-{VIDEO_ID}.html`，或用户指定的文件名。
   - **内容**：导航、毛玻璃卡片、时间轴每段用 **叙事要点** 与 **证据 / 推理链** 分块（可加长篇幅时仍分块）；区块顺序见参考文档。
   - **输出**：确保页面为单文件可打开的 HTML。
6. **部署为可分享公网网页（可选，Netlify）**：
   - 触发条件：用户明确说「要发链接/公开给朋友/手机可访问/需要 Netlify/分享网址」或提到 `netlify` / `netlify.app`。
   - 目标：让用户拿到类似 `https://xxxxxx.netlify.app/` 的公网地址。
   - Agent 操作（不替用户登录上传）：创建文件夹 `youtube-summary-deploy-{VIDEO_ID}/`，把最终 HTML 复制/重命名为该文件夹根目录下的 `index.html`；同时生成 `youtube-summary-deploy-{VIDEO_ID}/部署说明.md`，写明（与 Netlify Drop 一致）：
     1) 打开 https://app.netlify.com/drop
     2) 把**整个文件夹** `youtube-summary-deploy-{VIDEO_ID}` 拖进页面（文件夹根目录必须是 `index.html`）
     3) 等待部署成功后复制公网 URL 给手机浏览器打开与分享
     4) 若微信打开异常，建议用系统浏览器打开同一链接

## 视觉（可选）

用户未反对时，采用 **LOQO 风格**：`#FAFAFA` 基底、mesh 渐变、Inter + 系统中文字体、黑 pill 主按钮、大圆角毛玻璃卡片。细节见 [reference-output-spec.md](reference-output-spec.md)。

## 完成后简述

用 2–4 句中文说明：文件路径、主要降级项（若有）、原始链接；若执行了 Netlify 打包，补充打包文件夹路径与 DEPLOY 说明文件路径。

## 扩展阅读

- 完整区块清单、时间轴分段规则、HTML 区块顺序：[输出与版式说明](reference-output-spec.md)
- 可复制粘贴的提示范例：[示例对话](examples.md)
- 手机访问（公网部署 + 端适配检查）：[reference-output-spec.md § 手机访问](reference-output-spec.md#手机访问与端适配)

