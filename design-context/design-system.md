---
name: Connectlink Institutional
project_id: "12499867545913492787"
source: Stitch MCP
device_type: DESKTOP
color_mode: LIGHT
font: INTER
roundness: ROUND_FOUR
custom_color: "#000080"
extracted: 2026-05-22
---

# Connectlink Properties — Design System

## Brand & Style

The design system is rooted in the concepts of **structural integrity, precision engineering, and premium real estate**. It is designed to evoke a sense of "World-Class Trust"—the feeling one gets when entering a high-end architectural marvel. The brand personality is authoritative yet welcoming, sophisticated but technically grounded.

The visual style follows a **Corporate / Modern** aesthetic with **Minimalist** leanings. We utilize high-quality architectural imagery as a primary visual driver, framed by ample white space to allow the content to breathe. The interface feels solid and intentional, mirroring the permanence of the physical structures the brand represents. Subtle technical cues—like fine lines and precise alignment—point to the company's engineering excellence.

---

## Colors

The palette is anchored by **Deep Navy (#000080)**, a color synonymous with stability, tradition, and professional excellence. This is supported by a "Crisp White" foundation and "Deep Black" for high-contrast typography and structural elements.

### Primary Palette

| Role               | Color     | Usage                                             |
|---------------------|-----------|---------------------------------------------------|
| Primary (Deep Navy) | `#000080` | CTAs, primary navigation, key brand moments       |
| On Primary          | `#FFFFFF` | Text/icons on primary backgrounds                 |
| Primary Container   | `#000080` | Primary containers, filled elements               |
| On Primary Container| `#777EEA` | Text/icons on primary container                   |
| Inverse Primary     | `#BFC2FF` | Primary in inverted contexts                      |

### Secondary Palette

| Role                  | Color     | Usage                                           |
|------------------------|-----------|------------------------------------------------|
| Secondary              | `#5E5E5E` | Secondary actions, supporting UI               |
| On Secondary           | `#FFFFFF` | Text/icons on secondary backgrounds            |
| Secondary Container    | `#E2E2E2` | Secondary containers                           |
| On Secondary Container | `#646464` | Text/icons on secondary container              |

### Tertiary Palette

| Role                 | Color     | Usage                                            |
|-----------------------|-----------|--------------------------------------------------|
| Tertiary              | `#090A11` | Headlines, deep structural borders               |
| On Tertiary           | `#FFFFFF` | Text/icons on tertiary backgrounds               |
| Tertiary Container    | `#202128` | Tertiary containers                              |
| On Tertiary Container | `#888891` | Text/icons on tertiary container                 |

### Surface System

| Role                      | Color     | Usage                                        |
|----------------------------|-----------|----------------------------------------------|
| Surface                    | `#FBF8FF` | Primary canvas background                    |
| Surface Dim                | `#DBD9E2` | Dimmed/subdued surfaces                      |
| Surface Bright             | `#FBF8FF` | Bright surfaces (matches base surface)       |
| Surface Container Lowest   | `#FFFFFF` | Highest-priority floating cards              |
| Surface Container Low      | `#F5F2FC` | Low-emphasis container fills                 |
| Surface Container          | `#EFECF6` | Standard container fills                     |
| Surface Container High     | `#EAE7F0` | High-emphasis container fills                |
| Surface Container Highest  | `#E4E1EB` | Highest-emphasis container fills             |
| Surface Variant            | `#E4E1EB` | Variant surface                              |
| Surface Tint               | `#4B53BC` | Tint color for surface elevation             |

### Text & Content Colors

| Role              | Color     | Usage                                            |
|--------------------|-----------|--------------------------------------------------|
| On Surface         | `#1B1B22` | Primary body text                                |
| On Surface Variant | `#464653` | Secondary/subdued text                           |
| Inverse Surface    | `#303037` | Dark surface for inverted contexts               |
| Inverse On Surface | `#F2EFF9` | Text on inverted surfaces                        |

### Border & Outline

| Role             | Color     | Usage                                             |
|-------------------|-----------|---------------------------------------------------|
| Outline           | `#767684` | Standard borders, dividers                        |
| Outline Variant   | `#C6C5D5` | Subtle borders, decorative lines                  |

### Error System

| Role              | Color     | Usage                                             |
|--------------------|-----------|---------------------------------------------------|
| Error              | `#BA1A1A` | Error states                                      |
| On Error           | `#FFFFFF` | Text on error backgrounds                         |
| Error Container    | `#FFDAD6` | Error container backgrounds                       |
| On Error Container | `#93000A` | Text on error containers                          |

### Override Colors (Design Overrides)

| Role                    | Color     |
|--------------------------|-----------|
| Override Primary         | `#000080` |
| Override Secondary       | `#000000` |
| Override Tertiary        | `#71717A` |

### Gradients

- **Deep Void:** Navy (`#000080`) → Black (`#000000`) — Hero sections, footer backgrounds
- **Ethereal Blue:** White (`#FFFFFF`) → Off-white (`#FBF8FF`) — Subtle section transitions

---

## Typography

This design system utilizes **Inter** exclusively to achieve a modern, highly legible, and systematic look.

| Token               | Family | Size  | Weight | Line Height | Letter Spacing |
|-----------------------|--------|-------|--------|-------------|----------------|
| `display-xl`         | Inter  | 64px  | 700    | 72px        | -0.02em        |
| `headline-lg`        | Inter  | 40px  | 600    | 48px        | -0.01em        |
| `headline-lg-mobile` | Inter  | 32px  | 600    | 40px        | —              |
| `headline-md`        | Inter  | 24px  | 600    | 32px        | —              |
| `body-lg`            | Inter  | 18px  | 400    | 28px        | —              |
| `body-md`            | Inter  | 16px  | 400    | 24px        | —              |
| `label-sm`           | Inter  | 12px  | 600    | 16px        | 0.05em         |

### Typography Roles
- **Headlines:** Tighter letter-spacing + heavier weights (600–700) to project authority
- **Body:** 16px standard for optimal cross-device readability
- **Labels:** Small, uppercase, tracked-out for metadata/categories (e.g., "COMMERCIAL", "RESIDENTIAL")

---

## Layout & Spacing

### Grid System

| Context  | Columns | Max Width | Gutters |
|----------|---------|-----------|---------|
| Desktop  | 12      | 1280px    | 24px    |
| Tablet   | 8       | —         | 24px    |
| Mobile   | 4       | —         | 24px    |

### Spacing Scale (8px base, linear)

| Token            | Value  |
|-------------------|--------|
| `base`            | 8px    |
| `container-max`   | 1280px |
| `gutter`          | 24px   |
| `margin-mobile`   | 16px   |
| `margin-desktop`  | 40px   |
| `section-padding` | 80px   |

### Spacing Scale Factor: `2` (from Stitch)

### Section Strategy
- Large vertical gaps (80–120px) between major content sections
- Premium, "airy" aesthetic through generous whitespace

---

## Border Radius (Shapes)

| Token     | Value       | Usage                            |
|-----------|-------------|----------------------------------|
| `sm`      | 0.125rem    | Micro elements                   |
| `DEFAULT` | 0.25rem     | Small elements (buttons, inputs) |
| `md`      | 0.375rem    | Medium elements                  |
| `lg`      | 0.5rem      | Cards, modals (8px)              |
| `xl`      | 0.75rem     | Hero images (12px)               |
| `full`    | 9999px      | Pills, avatars                   |

### Shape Philosophy
- Rectilinear, architectural language
- "Soft" roundedness (4px default) — professional, not casual

---

## Elevation & Depth

| Level | Surface                                          | Shadow                                               |
|-------|--------------------------------------------------|------------------------------------------------------|
| 0     | Pure White (`#FFFFFF`) or Ethereal Blue gradient  | None                                                 |
| 1     | 1px border (`#E5E7EB`), no shadow                | None (card default)                                  |
| 2     | Hover/Interaction                                | `0px 12px 24px rgba(0, 0, 128, 0.06)` (Navy-tinted)  |

### Dividers
- 1px lines in soft gray
- Separate content without creating visual noise

---

## Screen Inventory

| Screen                     | Dimensions   | ID                                     |
|-----------------------------|--------------|-----------------------------------------|
| Home                        | 2560 × 7248  | `74bb16d558904652ac3d0fea7dd9c958`     |
| About Us (Updated)          | 2560 × 6696  | `056024568c5c46da8f0a6ebe467ac685`     |
| Contact                     | 2560 × 4734  | `09eb9a51441749dba7e6602f922c3c29`     |
| News                        | 2560 × 4322  | `26c4668bbbb6429a87b07b35c96d3f23`     |
| Services (Updated)          | 2560 × 4244  | `5d7143f38782438cb252f38d26969fae`     |
| Projects (Updated)          | 2560 × 3704  | `8a31c4c02a7247cfb4c227382abb1e37`     |
| Logo (web-logo.png)         | 1117 × 313   | `12724875680238950373`                 |
