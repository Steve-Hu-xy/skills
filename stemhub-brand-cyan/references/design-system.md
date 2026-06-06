# 思铺品牌系统 · 极光暗境 — 完整设计 Token

## 色彩

```css
:root {
  /* 背景 */
  --bg-primary: #050508;
  --bg-card: #0D0D15;
  --bg-elevated: #060D12;

  /* 品牌 */
  --brand-primary: #06B6D4;
  --brand-secondary: #22D3EE;
  --brand-accent: #6366F1;
  --brand-gradient: linear-gradient(135deg, #22D3EE, #06B6D4, #67E8F9);

  /* 按钮 */
  --btn-primary-bg: linear-gradient(135deg, #06B6D4, #22D3EE);
  --btn-primary-text: #050508;
  --btn-outline-border: rgba(6, 182, 212, 0.4);
  --btn-outline-text: #22D3EE;

  /* 文字 */
  --text-primary: #FFFFFF;
  --text-secondary: rgba(255, 255, 255, 0.75);
  --text-muted: rgba(255, 255, 255, 0.42);
  --text-disabled: rgba(255, 255, 255, 0.2);

  /* 边框 */
  --border-default: rgba(6, 182, 212, 0.1);
  --border-hover: rgba(6, 182, 212, 0.35);
  --border-subtle: rgba(255, 255, 255, 0.05);

  /* 光效 */
  --glow-cyan: rgba(6, 182, 212, 0.18);
  --glow-indigo: rgba(99, 102, 241, 0.12);
  --glow-strong: rgba(6, 182, 212, 0.3);

  /* 阴影 */
  --shadow-card: 0 8px 48px rgba(6, 182, 212, 0.12);
  --shadow-glow: 0 0 20px rgba(6, 182, 212, 0.25);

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
| Card | rgba(6,182,212,0.03) | 1px rgba(6,182,212,0.1) | 20px | 40px 32px |
| Card:hover | rgba(6,182,212,0.03) | 1px rgba(6,182,212,0.35) | 20px | 40px 32px |
| Button Primary | 青青渐变 | 无 | 12px | 12px 32px |
| Button Outline | 透明 | 1px rgba(6,182,212,0.4) | 24px | 6px 20px |
| Badge | 透明 | 1px rgba(6,182,212,0.4) | 24px | 6px 20px |
| Divider | 透明 | 无（渐变底色） | - | 高 2px |
| Icon Container | rgba(6,182,212,0.15) | 无 | 16px | 56×56 |

## 品牌顶线

页面顶部装饰线：`linear-gradient(90deg, transparent, #06B6D4 30%, #22D3EE 70%, transparent)`，高 2px。

## 网格纹理

封面右侧可使用点阵网格作为装饰纹理：
```
background-image: radial-gradient(circle, rgba(6,182,212,0.08) 1px, transparent 1px);
background-size: 24px 24px;
```
