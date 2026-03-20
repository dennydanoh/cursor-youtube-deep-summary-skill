# 输出结构与技术说明

## HTML 建议区块顺序

1. 固定顶栏（品牌、锚点、主 CTA「观看原片」）
2. Hero（标题、chip、CTA、逻辑流 SVG）
3. 📊 视频档案（chip + dl + 来源/降级说明）
4. 📝 核心摘要（段落带 观点/证据/推理链/结论 tag + 小型流程 SVG）
5. ⏱️ 时间轴精华（每条 `article.tl`）
6. 💡 关键洞见（5 条）
7. 🔥 精彩金句（blockquote）
8. 📌 实用价值
9. 🔗 延伸资源
10. 页脚

已取消「关键画面」区块 unless 用户明确要求且可核验。

## 时间轴分段数量

| 视频时长 | 段数 |
|----------|------|
| &lt; 20 分钟 | 5–7 |
| 20–59 分钟 | 7–10 |
| ≥ 60 分钟 | 10–14 |

- Bullet 格式：`- [MM:SS-MM:SS] 概述`
- 最后一段：`[xx:xx-结束]`
- 每段内层：`.tl-expand` → 多个 `.tl-point`，标签 **叙事要点**（开篇）+ **证据** + **推理链** + **结论**；**证据/推理链**宜充分展开（用户要求长文时每段合计约 500–800 字）。

## 降级说明（写入档案区或页脚）

- 示例：仅基于公开描述与提纲；细粒度时间戳非逐句打点；完整字幕以 YouTube 为准。

## 外链依赖

- 可选：`fonts.googleapis.com` Inter；若需离线友好可删除 `<link>`，保留 `PingFang SC` 等回退。

## 手机访问与端适配

### 手机上「能打开」——靠链接，不靠拷文件

手机和电脑不是同一台设备时，**不能只靠把 HTML 存在电脑里**；需要 **HTTPS 公网地址**（或极少数场景下同局域网访问）。

| 方式 | 适用 | 做法要点 |
|------|------|----------|
| **静态托管（推荐）** | 任意地点用手机浏览器打开 | 将 `index.html` 或整站文件夹部署到 Netlify / GitHub Pages / Cloudflare Pages 等，用手机访问给出的 `https://...` |
| **同 WiFi 临时预览** | 仅家里/办公室 | 电脑运行本地静态服务器，手机浏览器输入 `http://电脑局域网IP:端口/xxx.html`（电脑关机即不可访问） |

部署后，微信内打开可能被拦截或提示「非微信域名」——可改用 **系统浏览器（Safari / Chrome）** 打开同一链接。

### 手机上「好用」——生成 HTML 时建议包含

1. **视口**：`<meta name="viewport" content="width=device-width, initial-scale=1" />`（或 `viewport-fit=cover` 配合下面安全区）。
2. **刘海屏安全区**（可选）：`body { padding-left: env(safe-area-inset-left); padding-right: env(safe-area-inset-right); }`
3. **顶栏小屏**：导航链接可改为汉堡菜单或「仅保留 LOGO + 观看原片」，避免顶栏挤爆。
4. **触控**：按钮、`tl-point` 间距足够；`min-height: 44px` 级别更易点。
5. **长文**：`.tl-point` / `.summary-body` 使用 `max-width` + 合适 `line-height`，避免横向滚动（`word-break` / `overflow-x` 按需）。
6. **外链字体**：移动网络加载 Google Fonts 可能慢；可接受系统字体栈以提速。

用户若说「要手机可看」，Agent 在交付前应：**确认已部署 URL 或说明部署步骤**，并在 HTML 中落实视口与上述适配项。

