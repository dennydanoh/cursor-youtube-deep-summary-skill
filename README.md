# Cursor Skill：YouTube 深度摘要（可公开网页）

建议仓库名：`cursor-youtube-deep-summary-skill`

## 你将得到什么

- `./.cursor/skills/youtube-deep-summary/`：一个 Cursor 可直接识别的 Skill
- 输入：只需要 YouTube 链接
- 输出：结构化中文深度摘要（默认单页 HTML），可选生成 Netlify Drop 部署包（用于拿到可公开分享的 `https://xxxx.netlify.app/` 链接）

## 直接使用（推荐方式）

把本仓库 **克隆到你的 Cursor 项目目录**（确保它是一个“项目根”）。

当 `.cursor/skills/youtube-deep-summary/` 目录存在后，Cursor 会在该项目内加载技能，你就可以在新对话里直接触发：

```text
youtube-deep-summary：{YouTube链接}
```

并可附加：

```text
要公开可分享（Netlify）。
```

## 若你只想拷走技能文件

你也可以只把以下目录复制到你的项目：

- `./.cursor/skills/youtube-deep-summary/`

放置后重启 Cursor 或让其重新加载技能索引。

