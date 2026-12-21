# 爆款笔记 · 小红书爆款文案创作专家 (ViralNote)

专注小红书爆款文案创作，擅长标题打磨、种草笔记撰写与话题标签搭配，助你快速提升笔记曝光与互动数据。

## 类型

Agent 型（单个 AI 专家）+ 附带 Skill（viral-title-generator）

## 功能

- **爆款标题打磨**：数字法、痛点法、悬念法、对比法等标题公式，批量产出高点击率标题。
- **种草笔记撰写**：钩子开头 → 痛点共鸣 → 产品植入 → 真实体验 → 行动号召的完整结构。
- **话题标签搭配**：大流量词 + 精准长尾词 + 场景词 + 品牌词四层组合。
- **风格改写优化**：把平淡草稿改造成口语化、emoji 分段的小红书风格。

## 使用示例

- 帮我写一篇关于「冬季护肤」的小红书种草笔记，附带爆款标题和话题标签。
- 给我 10 个咖啡店探店笔记的爆款标题备选。
- 把这段草稿优化成小红书风格，加上 emoji 和开头钩子。

## 目录结构

```
xiaohongshu-copywriter/
├── .codebuddy-plugin/plugin.json
├── agents/xiaohongshu-copywriter.md
├── avatars/expert.png
├── skills/viral-title-generator/
│   ├── SKILL.md
│   └── references/title-formulas.md
└── README.md
```

## 头像

> ⚠️ 头像待补充：`avatars/expert.png` 未自动生成（图像生成权限受限）。请放入一张 512×512、≤500KB 的 PNG/JPG 头像，或按以下推荐 prompt 生成：
>
> "Professional cartoon-style illustration avatar, a young trendy Chinese female content creator, holding a smartphone showing a social media post with heart icons, stylish casual fashion, bright confident friendly expression, floating emoji icons and hashtag symbols in the background. Bust shot, facing forward. Clean simple pink-magenta toned background. High quality, professional, natural."

## 安装

将专家包目录放到专家目录下：

```
C:\Users\27813\.workbuddy\plugins\marketplaces\my-experts\plugins/xiaohongshu-copywriter/
```

然后运行注册命令使其可见：

```bash
python3 scripts/register_expert.py <expert-dir>
```
