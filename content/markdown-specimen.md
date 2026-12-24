+++
title = "排版与 Markdown 正文元素示例"
date = 2026-12-20
updated = 2026-12-25
+++

这是一篇用于预览基础排版效果的示例文章。正文采用寒蝉锦书宋 (`ChillJinshuSong GB v2.0`，正文 `Medium 500`、加粗 `Bold 700`)，通过 `unicode-range` 分片按需加载，并对正文中拉丁字符使用本地子集 `latin-medium.woff2` 缩放至 `92%` (`14.72px`)，配合行宽 (`42rem`) 和行高 (`1.8`)，保证中英文混排清晰均衡。标题 (`h1`~`h6`) 使用 `HarmonyOS Sans SC Bold` (`700`)，页头日期数字采用 `monofur` (`115%`)，日期中文回退使用 `Xiaolai Mono` (`400`)。你可以在这里检查 **加粗**、*斜体*、行内代码如 `zola.toml` (`0.83125em`)，以及外部链接 [Zola 官方文档](https://www.getzola.org/) 的下划线与对比度。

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

代码块使用 Zola 内置的 Giallo 高亮，按 `prefers-color-scheme` 自动切换浅色与深色主题; 代码主体采用 `Monaspace Neon` (浅色 `350` / 深色 `300`，开启纹理修复、编码连字与无圆点 `0`)，普通注释使用手写体 `Monaspace Radon`，文档注释使用衬线体 `Monaspace Xenon`，中文缺字回退寒蝉锦书宋; 在窄屏设备上支持横向滚动，不撑破正文容器。

```javascript
// What if tentative ideas looked handwritten?

/**
 * What if docstrings looked authoritative?
 */
class Terminal_Dimensions {
  constructor() {
    this.width = process.stdout.columns;
    this.height = process.stdout.rows;
  }
}

let timing_start;
const time_limit = 9999; // maximum time limit in milliseconds

const timing_start_m_ = () => {
  timing_start = new Date();
};

const timing_end_m_ = () => {
  let timing_end = new Date();
  let time_spent = timing_end - timing_start; // in ms

  return time_spent;
};

// Optimized function to test the timing mechanism
const some_function_w_ = () => {
  for (let i = 0; i < 999999; i++) {
    // Some operation
  }
};

// Run function with timing
let my_terminal = new Terminal_Dimensions();
console.log(`Terminal dimensions: ${my_terminal.width} x ${my_terminal.height}`);

timing_start_m_();
some_function_w_();
let execution_time = timing_end_m_();

if (execution_time > time_limit) {
  console.log(`Execution took too long! Time: ${execution_time} ms`);
} else {
  console.log(`Execution completed in: ${execution_time} ms`);
}
```

```toml
base_url = "https://docs.yumeka.im"
title = "owodocs"
default_language = "zh-CN"
compile_sass = true

[markdown.highlighting]
style = "class"
light_theme = "owodocs-light"
dark_theme = "owodocs-dark"
extra_themes = [
  "syntaxes/owodocs-light.json",
  "syntaxes/owodocs-dark.json",
]
```

```bash
zola build --base-url "https://docs.yumeka.im" --output-dir public
```

## 表格

表格在桌面端保持紧致，在手机端可横向滑动查看完整列。

| 元素 | 选择器 / 配置 | 作用 | 示例值 |
| --- | --- | --- | --- |
| 正文宽度 | `--measure` | 控制单行阅读长度 | `42rem` |
| 标题字体 | `--font-heading` | 鸿蒙黑体 Bold 分片加载 (`700`) | `HarmonyOS Sans SC` |
| 正文字体 | `--font-serif` | 寒蝉锦书宋分片加载 (`500` + `700`) | `ChillJinshuSong GB` |
| 正文英文 | `ChillJinshuSong Latin` | 本地拉丁子集缩放 (`size-adjust`) | `92%` (`14.72px`) |
| 等宽字体 | `--font-mono` | Monaspace 混排 (浅色 `350` / 深色 `300`) | `Neon` / `Radon` / `Xenon` |
| 行内代码 | `:not(pre) > code` | 原 `0.875em` 字号的 `95%` | `0.83125em` |
| 日期字体 | `--font-date` | 数字 `monofur` (`115%`) + 中文 `Xiaolai Mono` | `2026-12-20, 于 2026-12-25 最后一次修订` |
| 字体行高 | `body` | 优化中英文混排呼吸感 | `1.8` |
| 配色模式 | `prefers-color-scheme` | 自动跟随系统深浅色 | `light dark` |
| 代码高亮 | `[markdown.highlighting]` | 输出双主题 CSS 类并区分文档注释 | `owodocs-light` / `owodocs-dark` |

---

文末可以用简短的脚注补充说明，避免打断正文阅读节奏[^1]。

[^1]: Cloudflare Pages 构建时直接运行 `zola build`，输出目录设为 `public` 即可。
