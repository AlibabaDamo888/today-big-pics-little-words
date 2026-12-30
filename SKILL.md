---
name: big-pics-little-words
description: "在图大、字少、还不丢关键细节的前提下，用 HTML 把正在聊的事讲清楚。最轻量的图解页面。用户说「图大字少讲清楚」时用。"
metadata:
  version: "today.1"
  today:
    category: visual
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# big-pics-little-words（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：要一眼看懂的 HTML 讲解页
- **用**：概念/流程/对比的可视化
- **用**：懒得写长文，想直接画出来
- **不用**：详细报告（用 html）
- **不用**：数据图表（用 html-diagram）

## 怎么做

1. 定核心：一句话 + 最多 4 个支撑点。
2. 每点选一种视觉：示意画、对比块、流程、大数字、图标。
3. 少词：标题即结论，正文短句。
4. 单文件输出并核对渲染。

## 规则

- 不为好看牺牲关键细节。
- 图和字都服务于结论。
- 自包含单文件。
