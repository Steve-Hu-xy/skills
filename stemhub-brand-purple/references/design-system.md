# 思铺品牌系统 · 紫电星云 — 完整设计 Token

## 色彩

```css
:root {
  /* 背景 */
  --bg-primary: #08080B;
  --bg-card: #12121A;
  --bg-elevated: #1A1528;

  /* 品牌 */
  --brand-primary: #7C3AED;
  --brand-secondary: #A78BFA;
  --brand-accent: #F59E0B;
  --brand-gradient: linear-gradient(135deg, #A78BFA, #C084FC, #7C3AED);

  /* 按钮 */
  --btn-primary-bg: linear-gradient(135deg, #7C3AED, #A78BFA);
  --btn-primary-text: #FFFFFF;
  --btn-outline-border: rgba(124, 58, 237, 0.5);
  --btn-outline-text: #A78BFA;

  /* 文字 */
  --text-primary: #FFFFFF;
  --text-secondary: rgba(255, 255, 255, 0.78);
  --text-muted: rgba(255, 255, 255, 0.45);
  --text-disabled: rgba(255, 255, 255, 0.22);

  /* 边框 */
  --border-default: rgba(124, 58, 237, 0.12);
  --border-hover: rgba(124, 58, 237, 0.4);
  --border-subtle: rgba(255, 255, 255, 0.06);

  /* 光效 */
  --glow-purple: rgba(124, 58, 237, 0.25);
  --glow-amber: rgba(245, 158, 11, 0.1);
  --glow-strong: rgba(124, 58, 237, 0.4);

  /* 阴影 */
  --shadow-card: 0 8px 48px rgba(124, 58, 237, 0.18);
  --shadow-glow: 0 0 24px rgba(124, 58, 237, 0.3);

  /* 圆角 */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 20px;
  --radius-full: 24px;
}
```

## 字体

| 角色 | 字号 | 字重 | 行高 | 字间距 |
|------|------|------|------|--------|
| 封面标题 | 88px | 900 | 1.06 | -0.02em |
| 章节标题 | 64px | 800 | 1.12 | -0.02em |
| 页面标题 | 44-48px | 700 | 1.15 | -0.01em |
| 目录条目 | 32px | 500 | 1.3 | 0 |
| 卡片标题 | 28px | 700 | 1.25 | 0 |
| 正文 | 26-28px | 400 | 1.5 | 0 |
| 数据数字 | 72-120px | 900 | 1 | -0.02em |
| 标签 | 14-22px | 500-600 | 1.4 | 0.04-0.12em |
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
| Card | #12121A | 1px rgba(124,58,237,0.12) | 20px | 40px 32px |
| Card:hover | #12121A | 1px rgba(124,58,237,0.4) | 20px | 40px 32px |
| Button Primary | 紫紫渐变 | 无 | 12px | 12px 32px |
| Button Outline | 透明 | 1px rgba(124,58,237,0.5) | 24px | 6px 20px |
| Badge | 透明 | 1px rgba(124,58,237,0.5) | 24px | 6px 20px |
| Divider | 透明 | 无（渐变底色） | - | 高 2-3px |
| Icon Container | rgba(124,58,237,0.2) | 无 | 16px | 56×56 |

## 品牌顶线

页面顶部装饰线：`linear-gradient(90deg, transparent 0%, #7C3AED 20%, #A78BFA 50%, #7C3AED 80%, transparent 100%)`，高 3px。
