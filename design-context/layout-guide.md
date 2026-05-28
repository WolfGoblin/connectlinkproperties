# Connectlink Properties — Layout Guide

> Extracted from Stitch MCP Project `12499867545913492787`

---

## Grid System

### Desktop (≥ 1024px)
- **Columns:** 12
- **Max Width:** 1280px (centered)
- **Gutters:** 24px
- **Margins:** 40px (desktop)
- **Model:** Fixed grid — "contained" and architectural feel

### Tablet (768px – 1023px)
- **Columns:** 8
- **Gutters:** 24px (consistent)
- **Model:** Grid collapses; visual stability maintained

### Mobile (< 768px)
- **Columns:** 4
- **Gutters:** 24px
- **Margins:** 16px (mobile)
- **Model:** Fluid — full-width with proper margins

---

## Responsive Breakpoints

```css
/* Mobile first */
/* sm: 640px  — Small tablets */
/* md: 768px  — Tablets */
/* lg: 1024px — Small desktop */
/* xl: 1280px — Desktop (max container) */
/* 2xl: 1536px — Large desktop */
```

---

## Spacing Rhythm

All spacing is based on an **8px base unit** with a **linear scale**.

| Multiplier | Value  | Usage                                    |
|------------|--------|------------------------------------------|
| 0.5×       | 4px    | Tight gaps, icon margins                 |
| 1×         | 8px    | Base unit, tight padding                 |
| 1.5×       | 12px   | Small gaps                               |
| 2×         | 16px   | Standard padding, mobile margins         |
| 3×         | 24px   | Gutters, card padding, content gaps      |
| 4×         | 32px   | Section sub-gaps                         |
| 5×         | 40px   | Desktop margins                          |
| 6×         | 48px   | Medium section gaps                      |
| 8×         | 64px   | Large gaps                               |
| 10×        | 80px   | Section padding (primary)                |
| 12×        | 96px   | Section padding (generous)               |
| 15×        | 120px  | Section padding (maximum)                |

---

## Page Composition Pattern

All pages follow a consistent vertical rhythm:

```
┌─────────────────────────────────────────┐
│  NAVIGATION (Sticky, Glassmorphism)     │ ← 80% white, 12px blur
├─────────────────────────────────────────┤
│                                         │
│  HERO SECTION                           │ ← Full-width, 80vh min
│  (Full-bleed image + gradient overlay)  │
│                                         │
├─────────────────────────────────────────┤
│           80–120px vertical gap          │
├─────────────────────────────────────────┤
│                                         │
│  CONTENT SECTION 1                      │ ← 1280px max, centered
│  (12-column grid)                       │
│                                         │
├─────────────────────────────────────────┤
│           80–120px vertical gap          │
├─────────────────────────────────────────┤
│                                         │
│  CONTENT SECTION 2                      │
│  (Alternating layout: text + image)     │
│                                         │
├─────────────────────────────────────────┤
│           80–120px vertical gap          │
├─────────────────────────────────────────┤
│                                         │
│  CTA / FEATURE SECTION                  │
│  (Cards grid or full-width banner)      │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│  FOOTER                                 │ ← Deep Void gradient
│  (4-column grid, Navy→Black)            │
│                                         │
└─────────────────────────────────────────┘
```

---

## Page-Specific Layout Details

### Home Page
- **Dimensions:** 2560 × 7248 (at 2× = 1280 × 3624 logical)
- **Sections:**
  1. Navigation bar (sticky, glassmorphism)
  2. Hero slider with full-bleed architectural imagery
  3. Company introduction / value proposition
  4. Featured projects grid (3-column card layout)
  5. Services overview (icon + text blocks)
  6. Statistics / counters section
  7. Client testimonials
  8. CTA banner
  9. Footer (Deep Void gradient)

### About Us
- **Dimensions:** 2560 × 6696 (1280 × 3348 logical)
- **Sections:**
  1. Navigation
  2. Page hero with title overlay
  3. Company story (text + side image, 7/5 split)
  4. Mission / Vision / Values (3-column cards)
  5. Team section (grid of team member cards)
  6. Company milestones / timeline
  7. Footer

### Services
- **Dimensions:** 2560 × 4244 (1280 × 2122 logical)
- **Sections:**
  1. Navigation
  2. Page hero
  3. Services grid (2×3 or 3-column card layout)
  4. Detailed service descriptions (alternating image/text)
  5. CTA section
  6. Footer

### Projects
- **Dimensions:** 2560 × 3704 (1280 × 1852 logical)
- **Sections:**
  1. Navigation
  2. Page hero
  3. Project filter/categories (label-sm tags)
  4. Projects gallery grid
  5. Footer

### News
- **Dimensions:** 2560 × 4322 (1280 × 2161 logical)
- **Sections:**
  1. Navigation
  2. Page hero
  3. Featured article (large card)
  4. News articles grid (3-column)
  5. Pagination
  6. Footer

### Contact
- **Dimensions:** 2560 × 4734 (1280 × 2367 logical)
- **Sections:**
  1. Navigation
  2. Page hero
  3. Contact info cards (3-column: phone, email, address)
  4. Contact form + embedded map (6/6 split)
  5. Footer

---

## Common Layout Patterns

### Two-Column Split (Content + Image)
```css
.split-section {
  display: grid;
  grid-template-columns: 7fr 5fr;  /* or 1fr 1fr */
  gap: var(--spacing-8);
  align-items: center;
  max-width: var(--spacing-container-max);
  margin-inline: auto;
  padding-inline: var(--spacing-margin-desktop);
}

@media (max-width: 768px) {
  .split-section {
    grid-template-columns: 1fr;
    padding-inline: var(--spacing-margin-mobile);
  }
}
```

### Three-Column Card Grid
```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--spacing-6);
  max-width: var(--spacing-container-max);
  margin-inline: auto;
  padding-inline: var(--spacing-margin-desktop);
}

@media (max-width: 1024px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .card-grid {
    grid-template-columns: 1fr;
    padding-inline: var(--spacing-margin-mobile);
  }
}
```

### Stats / Counter Row
```css
.stats-row {
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding: var(--spacing-16) 0;
  background: var(--gradient-deep-void);
  color: var(--color-on-primary);
}

.stats-row__item {
  text-align: center;
}

.stats-row__number {
  /* display-xl or headline-lg */
  font-weight: 700;
}

.stats-row__label {
  /* label-sm */
  opacity: 0.7;
  margin-top: var(--spacing-2);
}
```

---

## Image Treatment

- **Hero images:** Full-bleed, cover, with gradient overlay
- **Card images:** `aspect-ratio: 16/10`, `object-fit: cover`
- **Gallery images:** `aspect-ratio: 4/3` or `1/1`, with hover zoom effect
- **Team photos:** `aspect-ratio: 1/1`, `border-radius: var(--radius-full)` or `var(--radius-lg)`

```css
.image-hover-zoom {
  overflow: hidden;
  border-radius: var(--radius-lg);
}

.image-hover-zoom img {
  transition: transform var(--transition-slow);
}

.image-hover-zoom:hover img {
  transform: scale(1.05);
}
```

---

## Logo

- **File:** `web-logo.png`
- **Original dimensions:** 1117 × 313
- **Usage in nav:** Height constrained to 40px, width auto
- **Usage in footer:** Height constrained to 48px, width auto
