# today-big-pics-little-words

```yaml
skill: big-pics-little-words
repo: https://github.com/AlibabaDamo888/today-big-pics-little-words
for: Today (todayai.cn) local skill
category: visual
what: "在图大、字少、还不丢关键细节的前提下，用 HTML 把正在聊的事讲清楚。最轻量的图解页面。"
use_when:
  - "要一眼看懂的 HTML 讲解页"
  - "概念/流程/对比的可视化"
  - "懒得写长文，想直接画出来"
not_for:
  - "详细报告（用 html）"
  - "数据图表（用 html-diagram）"
triggers:
  - "图大字少讲清楚"
  - "做成图解"
  - "用大图讲一下"
  - "big pics little words"
skill_path: ~/.today/skills/user/big-pics-little-words/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-big-pics-little-words.git ~/.today/skills/user/big-pics-little-words
commands:
  - "读 references/upstream-skill.md 的完整流程（plannotator/effective-html）"
input: "要讲清的一件事 + 材料"
output: "图解式 HTML 页面"
runtime: "提示词 + 写文件"
upstream: https://github.com/plannotator/effective-html
upstream_stars: "4511"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [plannotator/effective-html](https://github.com/plannotator/effective-html)（2026-12-28：4511 ★ · MIT · 最近更新 2026-12-24）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-big-pics-little-words.git ~/.today/skills/user/big-pics-little-words
```

「把这段讲成图大字少的页面」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
agents/openai.yaml
references/upstream-skill.md
```

## 致谢

- 上游：[plannotator/effective-html](https://github.com/plannotator/effective-html)

## 许可证

MIT，见 `LICENSE`。
