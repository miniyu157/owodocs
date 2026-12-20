+++
title = "排版与 Markdown 正文元素示例"
date = 2026-12-20
+++

这是一篇用于预览基础排版效果的示例文章。正文采用寒蝉锦书宋 (`ChillJinshuSong GB`, Regular `400` + Bold `700`)，通过 `unicode-range` 分片按需加载，配合适中的行宽 (`42rem`) 和行高 (`1.8`)，保证中英文混排清晰温润。你可以在这里检查 **加粗**、*斜体*、行内代码如 `zola.toml`，以及外部链接 [Zola 官方文档](https://www.getzola.org/) 的下划线与对比度。

## 标题与列表层级

日常写作中，大部分内容依赖段落、列表与少量二级或三级标题组织，不需要额外的卡片或边框装饰。

### 无序与有序列表

- 第一条要点，包含 **重点词汇** 与 `inline code`
- 第二条要点，用来观察换行后的行距与对齐
  - 嵌套子项在缩进后仍保持克制的间距
- 第三条要点，在手机端应自动换行且不出现横向溢出

1. 编写 Markdown 文件并保存至 `content/` 目录
2. 运行 `zola check` 校验链接与模板渲染
3. 推送到仓库后交由 Cloudflare Pages 自动构建

## 引用与代码

> 好的排版应当让位于信息本身: 读者打开页面后应该直接读到内容，而不是先注意到外壳和装饰。

代码块使用 Zola 内置的 Giallo 高亮，按 `prefers-color-scheme` 自动切换浅色与深色主题; 在窄屏设备上支持横向滚动，不撑破正文容器。

123 你好

```toml
# hhhh 123 坏坏坏
base_url = "https://example.com"
title = "owodocs"
default_language = "zh-CN"
compile_sass = true

[markdown.highlighting]
style = "class"
light_theme = "github-light"
dark_theme = "github-dark"
```

```bash
zola build --base-url "https://example.com" --output-dir public
```

## 表格

表格在桌面端保持紧致，在手机端可横向滑动查看完整列。

| 元素 | 选择器 / 配置 | 作用 | 示例值 |
| --- | --- | --- | --- |
| 正文宽度 | `--measure` | 控制单行阅读长度 | `42rem` |
| 正文字体 | `--font-serif` | 寒蝉锦书宋分片加载 (`400` + `700`) | `ChillJinshuSong GB` |
| 字体行高 | `body` | 优化中英文混排呼吸感 | `1.8` |
| 配色模式 | `prefers-color-scheme` | 自动跟随系统深浅色 | `light dark` |
| 代码高亮 | `[markdown.highlighting]` | 输出双主题 CSS 类 | `github-light` / `github-dark` |

---

文末可以用简短的脚注补充说明，避免打断正文阅读节奏[^1]。

[^1]: Cloudflare Pages 构建时直接运行 `zola build`，输出目录设为 `public` 即可。
