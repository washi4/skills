# Agent Skills

实用的职业发展和决策辅助 Agent 技能。可通过 [Skills CLI](https://github.com/vercel-labs/skills) 安装。

## 使用方法

通过 Skills CLI 安装：

```bash
bunx skills add washi4/skills
```

或使用 npm：

```bash
npx skills add washi4/skills
```

安装单个技能：

```bash
bunx skills add washi4/skills --skill job-matcher
```

## 技能目录

| 名称 | 描述 | 附带资源 |
|------|------|----------|
| [`elon-advisor`](skills/elon-advisor/SKILL.md) | Elon Musk 思维顾问 — 运用《The Book of Elon》中的第一性原理、心智模型和决策框架，帮你分析最棘手的决定。 | — |
| [`job-matcher`](skills/job-matcher/SKILL.md) | AI 驱动的职位匹配 — 搜索 Boss直聘和 Google Jobs，根据简历对职位进行评分和排名。 | `references/` |

## 仓库结构

每个技能位于独立文件夹中，遵循 Agent Skills 规范：

```
skills/
  <skill-name>/
    SKILL.md
    references/   # 可选
    scripts/      # 可选
```

## 许可证

基于 [MIT 许可证](LICENSE) 开源。
