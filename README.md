# 思铺教育 WorkBuddy 技能集

StemHub 品牌设计系统技能，三套完整的设计语言，可直接在 WorkBuddy 中加载使用。

## 技能列表

| 技能 | 显示名 | 主色调 | 风格 | 适用场景 |
|------|--------|--------|------|----------|
| `stemhub-brand-purple` | 思铺品牌系统紫 | #7C3AED | 紫电星云 · 科技冲击 | 产品发布会、科技峰会 |
| `stemhub-brand-cyan` | 思铺品牌系统暗 | #06B6D4 | 极光暗境 · 冷静精准 | 学术报告、B端提案 |
| `stemhub-brand-chrome` | 思铺品牌系统金 | #E2E2E8 | 铬金暗影 · 极简奢华 | 品牌宣讲、投资路演 |

## 目录结构

```
├── stemhub-brand-purple/
│   ├── SKILL.md
│   ├── references/design-system.md       # 完整 CSS Token 体系
│   └── assets/stemhub-ppt-master-purple.html   # 7 页 PPT 母版
├── stemhub-brand-cyan/
│   ├── SKILL.md
│   ├── references/design-system.md
│   └── assets/stemhub-ppt-master-cyan.html
├── stemhub-brand-chrome/
│   ├── SKILL.md
│   ├── references/design-system.md
│   └── assets/stemhub-ppt-master-chrome.html
└── README.md
```

## 安装

```bash
cp -r stemhub-brand-* ~/.workbuddy/skills/
```

## 使用

在 WorkBuddy 对话中提及对应触发词即可自动加载：
- "用**思铺品牌系统紫**设计课程发布会海报"
- "使用**极光暗境**风格生成学术报告 PPT"
- "基于**铬金暗影**制作品牌宣讲母版"
