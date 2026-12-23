# resume-review · 简历评审

> 简历评审与改写：JD 关键词匹配 + 五维打分 + 量化 bullet 改写示例 + 投递建议。

一个可安装的 **AI 技能（Agent Skill）**：`SKILL.md` + 参考文档 + 示例，适用于 DSH / Claude Code / 任何读取 `SKILL.md` 的 agent。

## 它解决什么

简历没回音，往往不是经历不够，而是和岗位对不上、没有证据、读起来像职责说明书（"负责/参与"开头）。

## 什么时候用

- "帮我看看简历 / 改简历 / 投这个岗位行不行 / 简历怎么优化"
- 投实习 / 校招 / 社招 / 转岗前

## 特性

- JD 拆词（硬技能/工具/业务词/软要求）+ 关键词匹配表：命中 / 弱 / 缺
- 五维打分：岗位匹配 / 证据与量化 / 结构与重点 / 表达与动词 / 完整性与规范
- bullet 改写示例（动作 + 对象 + 结果数字）+ 为什么这样改
- 动词表 + 量化公式（数量/人数/时间/比例/规模）
- 投递建议 + 常见"简历挂"原因清单

## 安装

```bash
# 方式 A：复制到 DSH 技能目录（目录名需为 resume-review）
cp -r . ~/.dsh/skills/resume-review
# 方式 B：用 skills CLI（如环境支持）
npx skills add 834060350/resume-review
```

装好后直接说触发词即可；也可以打开 `SKILL.md`，把流程/输出格式/硬规则贴给任意大模型手动使用。

## 示例

| 示例文件 | 内容 |
|---|---|
| `examples/case-01-after.md` | 应届设计生投 UI 实习：48 分；指出作品集链接缺失、Figma 缺口、小程序经历太虚，并给出改写 |

## 参考与文件

```
resume-review/
├─ SKILL.md
├─ references/
│  └─ checklist.md
├─ examples/
├─ LICENSE
└─ README.md
```

- `references/checklist.md` — 五维锚点 / JD 拆词 / 动词表 / 量化公式 / 格式规范

## 边界与注意

- 不编造经历、数字、奖项（缺的写 `[待确认]`）
- 不替人改岗位/学历/时间线
- 需要简历文本 + 目标岗位

## 相关

- 合集仓库：[834060350/ai-studio-skills](https://github.com/834060350/ai-studio-skills) —— 全部 10 个技能、工作台、演示与需求调研
- 需求来源与调研方法见合集 `docs/`

## License

MIT
