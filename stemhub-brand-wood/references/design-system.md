# 翠木暗境 (Jade Shadow) — 设计系统 Token

## CSS Variables

```css
:root {
  --brand-primary: #10B981;
  --brand-secondary: #34D399;
  --brand-gradient: linear-gradient(135deg, #10B981, #34D399);
  --bg-primary: #050508;
  --bg-card: #0A120E;
  --bg-elevated: #0F1A12;
  --text-primary: #FFFFFF;
  --text-secondary: rgba(255, 255, 255, 0.78);
  --text-muted: rgba(255, 255, 255, 0.35);
  --border-default: rgba(16, 185, 129, 0.12);
  --border-hover: rgba(16, 185, 129, 0.4);
  --glow: rgba(16, 185, 129, 0.25);
  --glow-soft: rgba(16, 185, 129, 0.08);
}
```

## Typography

- Font: Inter / Noto Sans SC
- H1: 88px, 900, -0.02em
- H2: 44-48px, 800
- H3: 32-36px, 700
- Body: 26px, 400-500
- Label: 14px, 600
- Data: 72-120px, 900 (绿色渐变填充)

## Components

- Button Primary: 翡翠绿渐变, 10px radius
- Button Outline: 1px solid rgba(16,185,129,0.3), green text
- Card: #0A120E bg, 1px green border, 14px radius
- Tag Filled: #10B981 bg
- Tag Light: rgba(16,185,129,0.1) bg
- Divider: linear gradient transparent → green → transparent
