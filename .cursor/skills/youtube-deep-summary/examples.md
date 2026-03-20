# 示例对话（复制即用）

以下可直接粘贴到 Cursor Agent 对话中；将 `{链接}` 换成真实 YouTube URL。

---

## 1. 标准：生成深度摘要 HTML

```
使用 youtube-deep-summary 技能。

请根据下面链接生成中文深度摘要，并输出为单个可双击打开的 HTML 文件，保存到当前项目目录，文件名用 youtube-deep-summary-{视频ID}.html：
{https://www.youtube.com/watch?v=xxxxxxxxxxx}
```

---

## 2. 指定保存路径

```
按 YouTube 深度摘要技能执行。
链接：https://www.youtube.com/watch?v=xxxxxxxxxxx
请把生成的 HTML 保存为：/Users/denny/docs/summaries/某标题.html
```

---

## 3. 长视频 + 时间轴写长一些

```
youtube-deep-summary：

{链接}

时间轴每段请保持：叙事要点 / 证据 / 推理链 / 结论 分块；证据与推理链写充分，每段时间轴整体大约 500–800 字。仍须遵守不编造原则。
```

---

## 4. 只要 Markdown、不要 HTML（临时改交付）

```
同一套摘要结构（档案、核心摘要、时间轴、洞见、金句、实用价值、延伸资源），但根据链接只做 Markdown 输出，不要写 HTML 文件：

{链接}
```

> 说明：默认技能以 HTML 为主；若常用此条，可把诉求写进 `SKILL.md` 的「条件交付」里。

---

## 5. 已有 HTML，只要改版式

```
不要重新抓视频。请只读取并修改本地文件 xxx.html：
- 保持文案不变，把时间轴改成 …

路径：{本地文件路径}
```

---

## 6. 触发技能的极简口令

任选其一（配合粘贴链接）：

- `用 YouTube 深度摘要技能处理这个链接`
- `按 youtube-deep-summary 生成摘要网页`
- `视频深度摘要 + HTML：{链接}`

---

## 7. 多视频批量（手动列出）

```
youtube-deep-summary，请依次为下列链接各生成一个 HTML（不同文件名），风格与技能默认一致：

1. https://www.youtube.com/watch?v=xxxxx1
2. https://www.youtube.com/watch?v=xxxxx2
```

