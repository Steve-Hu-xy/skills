# 思铺品牌系统 · 铬金暗影 — 完整设计 Token

## 色彩

```css
:root {
  /* 背景 */
  --bg-primary: #0A0A0E;
  --bg-card: #14141C;
  --bg-elevated: rgba(226, 226, 232, 0.03);

  /* 品牌 */
  --brand-primary: #E2E2E8;
  --brand-secondary: #FFFFFF;
  --brand-accent: #D946EF;
  --brand-gradient: linear-gradient(135deg, #E2E2E8, #FFFFFF, #D946EF);

  /* 按钮 */
  --btn-primary-bg: linear-gradient(135deg, rgba(226,226,232,0.12), rgba(226,226,232,0.04));
  --btn-primary-text: #E2E2E8;
  --btn-primary-border: 0.5px solid rgba(226, 226, 232, 0.1);
  --btn-outline-border: rgba(226, 226, 232, 0.15);
  --btn-outline-text: rgba(226, 226, 232, 0.7);

  /* 文字 */
  --text-primary: #E2E2E8;
  --text-secondary: rgba(226, 226, 232, 0.65);
  --text-muted: rgba(226, 226, 232, 0.35);
  --text-disabled: rgba(226, 226, 232, 0.15);

  /* 边框 */
  --border-default: rgba(226, 226, 232, 0.06);
  --border-hover: rgba(226, 226, 232, 0.18);
  --border-subtle: rgba(226, 226, 232, 0.04);

  /* 光效 */
  --chrome-accent: rgba(217, 70, 239, 0.2);
  --chrome-glow: rgba(217, 70, 239, 0.3);
  --chrome-subtle: rgba(226, 226, 232, 0.06);

  /* 阴影 */
  --shadow-card: 0 8px 48px rgba(226, 226, 232, 0.06);
  --shadow-dot: 0 0 20px rgba(217, 70, 239, 0.3);

  /* 圆角 */
  --radius-sm: 8px;
  --radius-md: 10px;
  --radius-lg: 16px;
  --radius-xl: 20px;
  --radius-full: 24px;
}
```

## 字体

| 角色 | 字号 | 字重 | 行高 | 字间距 |
|------|------|------|------|--------|
| 封面标题 | 88px | 900 | 1.06 | -0.02em |
| 章节标题 | 64px | 700 | 1.15 | -0.02em |
| 页面标题 | 44-48px | 700 | 1.15 | -0.01em |
| 目录条目 | 32px | 400 | 1.3 | 0 |
| 卡片标题 | 28px | 700 | 1.25 | 0 |
| 正文 | 26-28px | 300-400 | 1.5 | 0 |
| 数据数字 | 72-120px | 800 | 1 | -0.02em |
| 标签 | 14-22px | 400-600 | 1.4 | 0.04-0.12em |
| 说明 | 18-20px | 400 | 1.4 | 0 |

家族：Inter (西文) + Noto Sans SC (中文)

## 间距

| Token | 值 | 用途 |
|-------|-----|------|
| `--space-xs` | 8px | 紧凑间距 |
| `--space-sm` | 16px | 小间距 |
| `--space-md` | 24px | 中间距 |
| `--space-lg` | 36px | 卡片间距 |
| `--space-xl` | 48px | 大间距 |
| `--space-2xl` | 64px | 区域间隔 |
| `--space-3xl` | 80px | 页面边距 |

## 组件关键参数

| 组件 | 背景 | 边框 | 圆角 | 内边距 |
|------|------|------|------|--------|
| Card | rgba(226,226,232,0.015) | 0.5px rgba(226,226,232,0.06) | 20px | 40px 32px |
| Card:hover | rgba(226,226,232,0.015) | 0.5px rgba(226,226,232,0.18) | 20px | 40px 32px |
| Button Primary | 铬金渐变 | 0.5px rgba(226,226,232,0.1) | 10px | 12px 32px |
| Button Outline | 透明 | 0.5px rgba(226,226,232,0.15) | 24px | 6px 20px |
| Badge | 透明 | 0.5px rgba(226,226,232,0.15) | 24px | 6px 20px |
| Divider | 透明 | 无（渐变底色） | - | 高 1px |
| Icon Container | rgba(226,226,232,0.04) | 0.5px rgba(226,226,232,0.06) | 16px | 56×56 |

## 品牌顶线

页面顶部装饰线：`linear-gradient(90deg, transparent, rgba(226,226,232,0.25) 30%, rgba(226,226,232,0.15) 70%, transparent)`，高 1px。

## 铬金环装饰

封面右侧同心环装饰，全部使用 `border: 0.5px solid rgba(226,226,232,0.06)`，环心设玫紫微光圆点（`#D946EF`, box-shadow: `0 0 20px rgba(217,70,239,0.3)`）。
