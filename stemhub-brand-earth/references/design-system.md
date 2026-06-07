# 琥珀暗界 (Amber Realm) — 设计系统 Token

## CSS Variables

```css
:root {
  --brand-primary: #F59E0B;
  --brand-secondary: #FBBF24;
  --brand-dark: #B45309;
  --brand-gradient: linear-gradient(135deg, #F59E0B, #B45309);
  --bg-primary: #080806;
  --bg-card: #12100A;
  --bg-elevated: #1C1810;
  --text-primary: #FFFFFF;
  --text-secondary: rgba(255, 255, 255, 0.78);
  --text-muted: rgba(255, 255, 255, 0.35);
  --border-default: rgba(245, 158, 11, 0.12);
  --border-hover: rgba(245, 158, 11, 0.4);
  --glow: rgba(245, 158, 11, 0.25);
  --glow-soft: rgba(245, 158, 11, 0.08);
}
```

## Typography

- Font: Inter / Noto Sans SC
- H1: 88px, 900, -0.02em
- H2: 44-48px, 800
- H3: 32-36px, 700
- Body: 26px, 400-500
- Label: 14px, 600
- Data: 72-120px, 900 (琥珀渐变填充)

## Components

- Button Primary: 琥珀金→古铜渐变, 10px radius, 深色文本
- Button Outline: 1px solid rgba(245,158,11,0.3), amber text
- Card: #12100A bg, 1px amber border, 14px radius
- Tag Filled: #F59E0B bg, 深色文本
- Tag Light: rgba(245,158,11,0.1) bg
- Divider: linear gradient transparent → amber → transparent
