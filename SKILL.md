---
name: pretext
description: Pretext - Pure JavaScript/TypeScript library for multiline text measurement & layout. Fast, accurate, supports all languages. Requires browser/DOM or Canvas environment (not pure Node.js).
github_url: https://github.com/chenglou/pretext
github_hash: a8d1e35d3973a0f63c007f7645f4a8918135a57b
version: 0.1.0
created_at: 2026-04-01T09:30:00Z
entry_point: SKILL.md
dependencies: ["npm/bun", "@chenglou/pretext", "browser/canvas environment"]
---

# Pretext Skill

Pretext 是一个用于多行文本测量和布局的纯 JavaScript/TypeScript 库。它快速、准确，支持所有语言，包括表情符号和混合双向文本。

## 核心功能

1. **无需 DOM 测量** - 实现自己的文本测量逻辑，避免触发昂贵的 layout reflow
2. **多语言支持** - 支持中文、阿拉伯文、表情符号等所有语言
3. **多种渲染目标** - 支持 DOM、Canvas、SVG 渲染
4. **高性能** - `prepare()` 约 19ms，`layout()` 仅 0.09ms

## 重要提示

**Pretext 需要浏览器环境或 Canvas 上下文才能运行**。它不是纯 Node.js 库：
- 在浏览器中：使用 OffscreenCanvas 或 DOM canvas 元素
- 在 Node.js 中：需要使用 jsdom、canvas 等库提供 Canvas 上下文
- 本技能的 Python wrapper 仅供参考，实际使用请在浏览器或配置了 Canvas 的环境中使用

## 安装

```sh
npm install @chenglou/pretext
# 或
bun add @chenglou/pretext
```

## API 用法

### 1. 测量段落高度（无需 DOM）

```ts
import { prepare, layout } from '@chenglou/pretext'

// 一次性预处理文本
const prepared = prepare('AGI 春天到了。بدأت الرحلة 🚀', '16px Inter')

// 快速计算高度
const { height, lineCount } = layout(prepared, textWidth, 20)
```

### 2. 手动布局行

```ts
import { prepareWithSegments, layoutWithLines } from '@chenglou/pretext'

const prepared = prepareWithSegments('AGI 春天到了。بدأت الرحلة 🚀', '18px "Helvetica Neue"')
const { lines } = layoutWithLines(prepared, 320, 26)

// 渲染到 Canvas
for (let i = 0; i < lines.length; i++) {
  ctx.fillText(lines[i].text, 0, i * 26)
}
```

### 3. 逐行迭代布局

```ts
import { layoutNextLine } from '@chenglou/pretext'

let cursor = { segmentIndex: 0, graphemeIndex: 0 }
let y = 0

while (true) {
  const width = y < image.bottom ? columnWidth - image.width : columnWidth
  const line = layoutNextLine(prepared, cursor, width)
  if (line === null) break
  ctx.fillText(line.text, 0, y)
  cursor = line.end
  y += 26
}
```

### 4. TextArea 模式（保留空格和换行）

```ts
const prepared = prepare(textareaValue, '16px Inter', { whiteSpace: 'pre-wrap' })
const { height } = layout(prepared, textareaWidth, 20)
```

## API 参考

### 核心类型

```ts
// 预处理选项
type PrepareOptions = {
  whiteSpace?: 'normal' | 'pre-wrap'
}

// 布局结果
type LayoutResult = {
  height: number
  lineCount: number
}

// 布局行
type LayoutLine = {
  text: string      // 完整文本
  width: number     // 测量宽度
  start: LayoutCursor
  end: LayoutCursor
}

// 光标位置
type LayoutCursor = {
  segmentIndex: number    // 段索引
  graphemeIndex: number   // 字素索引
}
```

### 主要函数

```ts
// 预处理文本（一次性工作）
prepare(text: string, font: string, options?: PrepareOptions): PreparedText

// 计算高度（纯算术，无 DOM）
layout(prepared: PreparedText, maxWidth: number, lineHeight: number): LayoutResult

// 带段落的预处理（用于手动布局）
prepareWithSegments(text: string, font: string, options?: PrepareOptions): PreparedTextWithSegments

// 逐行布局
layoutWithLines(prepared: PreparedTextWithSegments, maxWidth: number, lineHeight: number): {
  height: number
  lineCount: number
  lines: LayoutLine[]
}

// 遍历行范围
walkLineRanges(prepared: PreparedTextWithSegments, maxWidth: number, onLine: (line: LayoutLineRange) => void): number

// 逐行迭代
layoutNextLine(prepared: PreparedTextWithSegments, start: LayoutCursor, maxWidth: number): LayoutLine | null

// 清除缓存
clearCache(): void

// 设置区域设置
setLocale(locale?: string): void
```

## 使用场景

- **虚拟列表** - 精确计算文本高度，无需猜测
- **复杂布局** - Masonry、Flexbox 类实现
- **Canvas/SVG 渲染** - 服务器端渲染文本
- **避免布局偏移** - 预计算文本加载后的高度
- **自定义文本环绕** - 围绕浮动元素布局文本

## 限制

- 不支持完整的字体渲染引擎功能
- 目标常见文本设置：`white-space: normal`, `word-break: normal`, `overflow-wrap: break-word`
- macOS 上 `system-ui` 字体可能不准确，建议使用具名字体
- 极窄宽度可能在字素边界处断词

## 开发参考

- GitHub: https://github.com/chenglou/pretext
- Demo: https://chenglou.me/pretext/
- 备用 Demo: https://somnai-dreams.github.io/pretext-demos/

## 使用方法

本技能主要作为 **参考文档** 使用。当需要在项目中使用 pretext 时：

1. 在目标项目中安装：`npm install @chenglou/pretext`
2. 参考本技能的 API 文档编写代码
3. 确保运行环境有 Canvas 支持（浏览器或配置了 jsdom/canvas 的 Node.js）

## 环境配置

### 浏览器环境（推荐）
```ts
// 直接在浏览器中使用
import { prepare, layout } from '@chenglou/pretext'
const prepared = prepare('Hello World', '16px Inter')
const { height } = layout(prepared, 300, 24)
```

### Node.js 环境（需要 Canvas）
```bash
npm install canvas
```

```ts
import { createCanvas } from 'canvas'
const canvas = createCanvas(800, 600)
canvas.getContext('2d') // pretext 会自动使用此上下文
```

### Deno/Bun 环境
```bash
bun install @chenglou/pretext
```
