# Connectlink Properties — Component Specifications

> Extracted from Stitch MCP Project `12499867545913492787`

---

## Buttons

### Primary Button
```css
.btn-primary {
  background-color: var(--color-primary-container);   /* #000080 Deep Navy */
  color: var(--color-on-primary);                      /* #FFFFFF */
  border: none;
  border-radius: var(--radius-default);                /* 4px */
  padding: 12px 24px;
  font-family: var(--font-family-body);
  font-size: var(--text-body-md-size);
  font-weight: 600;
  line-height: var(--text-body-md-line-height);
  cursor: pointer;
  transition: background-color var(--transition-base);
}

.btn-primary:hover {
  background-color: var(--color-brand-secondary);      /* #000000 Black */
}

.btn-primary:focus-visible {
  outline: 2px solid var(--color-primary-container);
  outline-offset: 2px;
}
```

### Secondary Button (Outlined)
```css
.btn-secondary {
  background-color: transparent;
  color: var(--color-primary-container);                /* #000080 */
  border: 1px solid var(--color-primary-container);
  border-radius: var(--radius-default);                /* 4px */
  padding: 12px 24px;
  font-family: var(--font-family-body);
  font-size: var(--text-body-md-size);
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-base);
}

.btn-secondary:hover {
  background-color: var(--color-primary-container);
  color: var(--color-on-primary);
}
```

### Tertiary Button (Text-only)
```css
.btn-tertiary {
  background-color: transparent;
  color: var(--color-primary-container);
  border: none;
  padding: 8px 4px;
  font-family: var(--font-family-body);
  font-size: var(--text-body-md-size);
  font-weight: 600;
  cursor: pointer;
  position: relative;
}

.btn-tertiary::after {
  content: '';
  position: absolute;
  bottom: 6px;
  left: 4px;
  right: 4px;
  height: 2px;
  background-color: var(--color-primary-container);
  transform: scaleX(0);
  transform-origin: right;
  transition: transform var(--transition-base);
}

.btn-tertiary:hover::after {
  transform: scaleX(1);
  transform-origin: left;
}
```

---

## Cards

### Property / Project Card
- Clean white background with 1px stroke
- Image occupies top ~60% of card surface
- Content uses `label-sm` for property types and `headline-md` for pricing/titles

```css
.card {
  background: var(--color-surface-container-lowest);   /* #FFFFFF */
  border: 1px solid #e5e7eb;
  border-radius: var(--radius-lg);                     /* 8px */
  overflow: hidden;
  transition: box-shadow var(--transition-base);
}

.card:hover {
  box-shadow: var(--shadow-ambient);                   /* Navy-tinted ambient */
}

.card__image {
  width: 100%;
  aspect-ratio: 16 / 10;
  object-fit: cover;
}

.card__content {
  padding: var(--spacing-6);                           /* 24px */
}

.card__label {
  /* Use .text-label-sm utility */
  color: var(--color-on-surface-variant);
  margin-bottom: var(--spacing-2);
}

.card__title {
  /* Use .text-headline-md utility */
  color: var(--color-on-surface);
  margin-bottom: var(--spacing-3);
}

.card__description {
  /* Use .text-body-md utility */
  color: var(--color-on-surface-variant);
}
```

---

## Navigation

### Sticky Top Navigation (Glassmorphism)
```css
.nav {
  position: sticky;
  top: 0;
  z-index: var(--z-nav);
  background: rgba(255, 255, 255, 0.80);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--color-outline-variant);
  padding: var(--spacing-4) var(--spacing-10);
}

.nav__container {
  max-width: var(--spacing-container-max);
  margin-inline: auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.nav__logo {
  height: 40px;
  width: auto;
}

.nav__links {
  display: flex;
  gap: var(--spacing-8);
  list-style: none;
}

.nav__link {
  font-family: var(--font-family-body);
  font-size: var(--text-body-md-size);
  font-weight: 500;
  color: var(--color-on-surface);
  text-decoration: none;
  transition: color var(--transition-fast);
}

.nav__link:hover,
.nav__link--active {
  color: var(--color-primary-container);
}
```

---

## Input Fields

```css
.input {
  width: 100%;
  background: #f9fafb;
  border: 1px solid var(--color-outline-variant);
  border-radius: var(--radius-default);                /* 4px */
  padding: 12px 16px;
  font-family: var(--font-family-body);
  font-size: var(--text-body-md-size);
  color: var(--color-on-surface);
  transition: border-color var(--transition-fast),
              box-shadow var(--transition-fast);
}

.input::placeholder {
  color: var(--color-outline);
}

.input:focus {
  outline: none;
  border-color: var(--color-primary-container);
  box-shadow: 0 0 0 3px rgba(0, 0, 128, 0.10);
}
```

---

## Lists & Data Tables

### Zebra-Striped Table
```css
.data-table {
  width: 100%;
  border-collapse: collapse;
}

.data-table thead {
  background: var(--color-primary-container);          /* Deep Navy */
  color: var(--color-on-primary);
}

.data-table th {
  padding: 12px 16px;
  text-align: left;
  font-weight: 600;
}

.data-table td {
  padding: 12px 16px;
}

.data-table tbody tr:nth-child(even) {
  background: var(--gradient-ethereal-blue);
}

.data-table tbody tr:nth-child(odd) {
  background: var(--color-surface-container-lowest);
}
```

---

## Hero Section

```css
.hero {
  position: relative;
  min-height: 80vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.hero__background {
  position: absolute;
  inset: 0;
  background-size: cover;
  background-position: center;
  z-index: -1;
}

.hero__overlay {
  position: absolute;
  inset: 0;
  background: var(--gradient-hero-overlay);
  z-index: 0;
}

.hero__content {
  position: relative;
  z-index: 1;
  text-align: center;
  color: var(--color-on-primary);
  max-width: 800px;
  padding: var(--spacing-6);
}

.hero__title {
  /* Use .text-display-xl utility */
  margin-bottom: var(--spacing-6);
}

.hero__subtitle {
  /* Use .text-body-lg utility */
  opacity: 0.9;
  margin-bottom: var(--spacing-8);
}
```

---

## Footer

```css
.footer {
  background: var(--gradient-deep-void);
  color: var(--color-on-primary);
  padding: var(--spacing-20) 0 var(--spacing-10);
}

.footer__container {
  max-width: var(--spacing-container-max);
  margin-inline: auto;
  padding-inline: var(--spacing-margin-desktop);
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: var(--spacing-8);
}

.footer__heading {
  font-size: var(--text-body-lg-size);
  font-weight: 600;
  margin-bottom: var(--spacing-4);
}

.footer__link {
  color: rgba(255, 255, 255, 0.7);
  text-decoration: none;
  font-size: var(--text-body-md-size);
  transition: color var(--transition-fast);
}

.footer__link:hover {
  color: var(--color-on-primary);
}

.footer__bottom {
  border-top: 1px solid rgba(255, 255, 255, 0.15);
  margin-top: var(--spacing-12);
  padding-top: var(--spacing-6);
  text-align: center;
  opacity: 0.6;
}

@media (max-width: 768px) {
  .footer__container {
    grid-template-columns: 1fr 1fr;
    padding-inline: var(--spacing-margin-mobile);
  }
}
```

---

## Section Dividers

```css
.divider {
  border: none;
  height: 1px;
  background-color: var(--color-outline-variant);      /* Soft gray, low noise */
  margin-block: var(--spacing-20);
}
```

---

## Accessibility Notes

- All interactive elements must have `:focus-visible` styles
- Minimum contrast ratio: 4.5:1 for body text, 3:1 for large text
- Primary Navy (#000080) on white (#FFFFFF) exceeds WCAG AA standards
- Use `prefers-reduced-motion` media query for all animations
