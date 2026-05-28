# 📐 Connectlink Properties — Design Context

> Auto-generated from Stitch MCP Project `12499867545913492787`
> Extracted: 2026-05-22

This directory contains the complete design context for the **Connectlink Properties Digital Portal**. These files serve as the single source of truth for building the front-end implementation.

---

## 📁 File Index

| File | Purpose |
|------|---------|
| [`design-system.md`](./design-system.md) | **Master reference** — Brand, colors, typography, spacing, elevation, shapes, screen inventory |
| [`design-tokens.css`](./design-tokens.css) | **CSS custom properties** — Drop-in stylesheet with all design tokens, utility classes, and base reset |
| [`component-specs.md`](./component-specs.md) | **Component library** — Buttons, cards, navigation, inputs, tables, hero, footer specs with CSS |
| [`layout-guide.md`](./layout-guide.md) | **Layout patterns** — Grid system, breakpoints, page composition, per-page section breakdown |
| [`color-palette.json`](./color-palette.json) | **Machine-readable palette** — Complete color system in JSON for tooling/code generation |

---

## 🚀 Quick Start

### 1. Import Tokens
Add the design tokens to your project:
```html
<link rel="stylesheet" href="design-context/design-tokens.css">
```

### 2. Use CSS Variables
All tokens are available as CSS custom properties:
```css
.my-element {
  color: var(--color-primary-container);
  background: var(--color-surface);
  padding: var(--spacing-6);
  border-radius: var(--radius-lg);
}
```

### 3. Use Typography Utilities
```html
<h1 class="text-display-xl">Building Excellence</h1>
<p class="text-body-lg">Premium real estate solutions...</p>
<span class="text-label-sm">RESIDENTIAL</span>
```

### 4. Use Layout Utilities
```html
<section class="section">
  <div class="container">
    <!-- Content within 1280px max-width -->
  </div>
</section>
```

---

## 🎨 Key Design Principles

1. **Deep Navy (#000080)** is the signature brand color — use sparingly for maximum impact
2. **Generous whitespace** (80–120px between sections) creates premium, airy feel
3. **Tonal layering** over shadows — use surface container tiers for depth
4. **Glassmorphism navigation** — 80% white, 12px backdrop blur
5. **Rectilinear shapes** — 4px default radius reflects architectural precision
6. **Inter font exclusively** — modern, systematic, highly legible

---

## 📊 Screen Inventory

| Page | Logical Size (px) | Screen ID |
|------|-------------------|-----------|
| Home | 1280 × 3624 | `74bb16d558904652ac3d0fea7dd9c958` |
| About Us | 1280 × 3348 | `056024568c5c46da8f0a6ebe467ac685` |
| Contact | 1280 × 2367 | `09eb9a51441749dba7e6602f922c3c29` |
| News | 1280 × 2161 | `26c4668bbbb6429a87b07b35c96d3f23` |
| Services | 1280 × 2122 | `5d7143f38782438cb252f38d26969fae` |
| Projects | 1280 × 1852 | `8a31c4c02a7247cfb4c227382abb1e37` |

---

## 🔗 Stitch MCP Reference

- **Project Name:** `projects/12499867545913492787`
- **Project Title:** Connectlink Properties Digital Portal
- **Device Type:** Desktop
- **Theme:** Connectlink Institutional
