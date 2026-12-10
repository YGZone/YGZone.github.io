---
title: 代码显示与复制测试
date: 2026-12-10 12:00:00
categories:
  - 测试
tags:
  - 代码展示
  - Hexo
description: 用于检查博客代码块的语法高亮、行号、复制按钮与长行显示。
---

这篇文章用于检查 Emforge 的代码阅读体验：语言高亮、行号、复制按钮、长行和终端输出。

## JavaScript：复制示例

鼠标悬停在代码块右上角，点击复制按钮，然后粘贴到编辑器或终端，确认内容和缩进都正确。

```js
const site = {
  name: 'Emforge',
  features: ['syntax highlighting', 'line numbers', 'copy button'],
};

function greet({ name }) {
  return `Welcome to ${name}!`;
}

console.log(greet(site));
```

## Python：缩进与字符串

```python
def fibonacci(limit: int) -> list[int]:
    """Return Fibonacci numbers smaller than limit."""
    numbers = [0, 1]

    while numbers[-1] + numbers[-2] < limit:
        numbers.append(numbers[-1] + numbers[-2])

    return numbers[:-1]


print(fibonacci(100))
```

## Shell：命令行显示

```bash
npm ci
npm run clean
npm run build
npm run server
```

## JSON：配置内容

```json
{
  "site": "Emforge",
  "search": {
    "enabled": true,
    "index": "/search.json"
  },
  "codeBlocks": ["highlight", "copy", "line-numbers"]
}
```

## Diff：变更高亮

```diff
- const title = 'EESTR';
+ const title = 'Emforge';
  const searchEnabled = true;
```

## 长行与纯文本

下面的长行用于检查代码块在窄屏幕下是否能够横向滚动，而不会撑破文章版面：

```text
LONG_LINE=This_is_a_deliberately_long_line_for_testing_horizontal_overflow_and_copy_behavior_on_desktop_and_mobile_layouts_without_breaking_the_reading_experience
```

普通行内代码也应清楚易读，例如 `npm run build`、`hexo generate` 和 `search.json`。
