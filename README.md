# WorkBuddy 智能体与 Skill 集合

本仓库按类型分开存放 AI 智能体（Agent）与技能（Skill），可直接导入 WorkBuddy 使用。

## 目录结构

```
.
├── agents/                                   # 智能体
│   └── xiaohongshu-copywriter/               # 小红书爆款文案创作专家「爆款笔记」
│       ├── .codebuddy-plugin/plugin.json
│       ├── agents/xiaohongshu-copywriter.md
│       ├── avatars/
│       ├── skills/viral-title-generator/     # 专家自带的配套技能
│       └── README.md
└── skills/                                   # 独立技能
    └── viral-title-generator/                # 爆款标题生成器
        ├── SKILL.md
        └── references/title-formulas.md
```

## 智能体 · 爆款笔记 (xiaohongshu-copywriter)

- **职业**：小红书爆款文案创作专家
- **分类**：内容创作 (06-ContentCreative)
- **能力**：爆款标题打磨、种草笔记撰写、话题标签搭配、风格改写优化
- **示例**：帮我写一篇关于「冬季护肤」的小红书种草笔记，附带爆款标题和话题标签。

## 技能 · 爆款标题生成器 (viral-title-generator)

- **用途**：为小红书笔记批量生成高点击率标题，含 10 大标题公式、场景模板与评分表。
- **触发**：爆款标题 / 标题备选 / 起个吸睛标题 / 优化标题点击率。

## 使用方式

- **智能体**：将 `agents/xiaohongshu-copywriter/` 整个目录放入 WorkBuddy 专家目录 (`~/.workbuddy/plugins/marketplaces/my-experts/plugins/`) 后注册即可在「专家中心-我的专家」使用。
- **技能**：将 `skills/viral-title-generator/` 放入 `~/.workbuddy/skills/` 即可全局使用。

> 说明：智能体头像 `avatars/expert.png` 待手动补充（详见智能体 README 中的推荐 prompt）。
