# Geek Updates Design System

**Design Title:** Sleek Dark Mode Link-in-Bio

This document outlines the design system and guidelines used for the Geek Updates website. It serves as a reference for maintaining a consistent, accessible, and high-performance user interface.

## 1. Colors

The color palette is built around a sleek, dark-mode aesthetic with high-contrast elements.

### Background Colors
- **Primary Background** (`--bg-primary`): `#131313` - Used for the main body background.
- **Secondary Background** (`--bg-secondary`): `#1a1a1a` - Used for interactive elements like link cards.
- **Tertiary Background** (`--bg-tertiary`): `#212121` - Used as a fallback background (e.g., behind the avatar).

### Text Colors
- **Primary Text** (`--text-primary`): `#ffffff` - Used for high-emphasis text (headings, active states).
- **Secondary Text** (`--text-secondary`): `#e0e0e0` - Used for general text elements.
- **Tertiary Text** (`--text-tertiary`): `#888888` - Used for subdued text like bios, tags, and footers.

### Accents & Utilities
- **Accent Color** (`--accent-color`): `#ffffff` - Used for hover states, focus outlines, and active elements.
- **Grid Lines** (`--grid-line`): `rgba(255, 255, 255, 0.08)` - Used for the background structural grid and subtle borders.
- **Link Hover Background** (`--link-hover-bg`): `rgba(255, 255, 255, 0.05)` - Subtle hover effect background.

---

## 2. Typography

The design relies on two Google Fonts, loaded asynchronously for performance. All text uses a base `line-height` of `1.6`.

### Font Families
- **Primary Font**: `"Archivo", sans-serif`
  - Weights: 300, 400, 500, 600, 700
  - Usage: Body text, buttons, tags, bios, and footers.
- **Display Font**: `"Space Grotesk", sans-serif`
  - Weights: 400, 500, 600, 700
  - Usage: Main profile heading (`h1`) and highly stylized display text.

### Typography Scale & Hierarchy

| Element | Font Family | Size (Desktop/Mobile) | Weight | Letter Spacing | Text Transform | Color |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Profile Name (H1)** | Space Grotesk | 2.5rem / 1.75rem | 700 (Bold) | -0.04em | Uppercase | `--text-primary` |
| **Creator Tag** | Archivo | 0.75rem | 600 (Semi-bold) | 0.2em | Uppercase | `--text-tertiary` (opacity: 0.8) |
| **Profile Bio** | Archivo | 0.95rem / 0.85rem | 500 (Medium) | 0.02em | None | `--text-tertiary` |
| **Link Text** | Archivo | 0.9rem | 500 (Medium) | 0.05em | Uppercase | `--text-primary` |
| **Footer Text** | Archivo | 0.75rem | 400 (Regular) | 0.1em | Uppercase | `--text-tertiary` (opacity: 0.6) |

---

## 3. Layout and Spacing

The layout is a centered single-column layout typical of "link-in-bio" pages, enhanced by a decorative background grid.

### Grid System
- **Background Grid (`.page-grid`)**: A fixed, 3-column layout overlay spanning a max-width of `800px` centered on the screen. It uses `1px` borders colored with `--grid-line`.

### Container
- **Max Width**: `500px`
- **Padding**: `2rem` on desktop, reduced to `1.5rem 1.5rem 1rem` on mobile.
- **Gap (flex)**: `1.5rem` between major sections (Profile vs Links), reduced to `1rem` on mobile.

---

## 4. Components

### 4.1. Avatar
- **Dimensions**: `120px` by `120px` (Desktop), `80px` by `80px` (Mobile).
- **Shape**: Fully rounded (`border-radius: 50%`).
- **Styling**: `3px` transparent padding with the image set to `object-fit: cover`. Fallback background is `--bg-tertiary`.

### 4.2. Link Cards (`.link-card`)
Link cards are the primary interactive elements.

- **Padding**: `1.25rem 1.5rem` (Desktop), `0.875rem 1.25rem` (Mobile).
- **Gap**: `1rem` spacing between cards (Desktop), `0.625rem` (Mobile).
- **Border**: `1px solid var(--grid-line)`.
- **Background**: `--bg-secondary`.
- **Content**: Flex layout with a left-aligned icon + text, and a right-aligned chevron arrow.
- **Transitions**: Uses a smooth `cubic-bezier(0.16, 1, 0.3, 1)` easing over `0.3s`.

#### Interactive States
- **Hover**: 
  - Background becomes `--accent-color` (White).
  - Text and icon color inverts to `--bg-primary` (Black).
  - The card translates horizontally to the right by `8px`.
  - The right chevron arrow translates `2px` right, `-2px` up, and becomes fully opaque.
- **Focus**: 
  - Mirrors hover styles (background white, text black) but adds a `-2px` offset outline to clearly show keyboard focus.

---

## 5. Motion and Animation

Animations are subtle and used to introduce content on page load.

- **Fade In Up (`fadeInUp`)**:
  - Elements start at `opacity: 0` and `transform: translateY(20px)`.
  - They transition to `opacity: 1` and `transform: translateY(0)`.
  - **Profile Section**: Duration `0.8s` ease-out.
  - **Link Cards**: Duration `0.8s` ease-out, staggered using inline CSS variables (`--card-index`) to create a cascading entrance effect (delay: `calc(var(--card-index, 0) * 0.1s)`).

---

## 6. Accessibility & SEO Best Practices

- **Focus Indication**: Keyboard navigation is explicitly supported via the `:focus-visible` pseudo-class. Standard elements get a `2px solid var(--accent-color)` outline with a `3px` offset.
- **Semantic HTML**: Proper use of `<main>`, `<nav>`, `<header>`/profile section, and `<footer>`.
- **ARIA Attributes**: SVG icons are hidden from screen readers using `aria-hidden="true"`. Navigation regions are labeled using `aria-label`.
- **Performance**: 
  - Fonts are loaded via `<link>` tags for parallel loading.
  - DNS prefetching and preconnecting are used for external domains.
  - The hero avatar image uses `fetchpriority="high"` and `loading="eager"` to optimize the Largest Contentful Paint (LCP) metric.
