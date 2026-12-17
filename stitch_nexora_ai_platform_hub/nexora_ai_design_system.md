---
name: "NEXORA AI"
description: "Editorial minimalist technology design system for NEXORA AI, pairing Midnight Navy, Warm Ivory, and Soft Lime with crisp Montserrat and Inter typography."
---

## Overview

NEXORA AI is a global artificial intelligence discovery, experimentation, and studio platform built for AI enthusiasts, designers, developers, entrepreneurs, and technology professionals. The visual language projects the authority of a serious international technology company: editorial clarity, generous negative space, structured grid discipline, and tactile card elevation without decorative clutter.

The design style blends **Minimalism** and **Corporate / Modern** editorial structure. Warm Ivory (`#F2F0E9`) grounds the light-mode canvas, Midnight Navy (`#111827`) anchors typography and primary actions, and Soft Lime (`#B7D96B`) serves as a deliberate signal accent for active states, verified badges, and studio highlights.

**Do's and Don'ts**
- **Do** use generous negative space, clean 12-column grids, and crisp typographic hierarchy.
- **Do** pair Warm Ivory surfaces with Midnight Navy ink and subtle hairline borders (`outline-variant`).
- **Do** reserve Soft Lime (`#B7D96B`) for high-signal accents, active indicators, and primary highlights paired with dark `#111827` ink.
- **Don't** use excessive gradients, neon glow effects, or heavy glassmorphism (`backdrop-blur`).
- **Don't** invent placeholder ratings, fake user counts, or unverified model claims.

## Colors

The palette pairs **Midnight Navy** (`#111827`) and **Warm Ivory** (`#F2F0E9`) as its foundational ink-and-paper contrast, punctuated by **Soft Lime** (`#B7D96B`) as the signature brand accent. Secondary slate-gray tones handle metadata, borders, and surface elevation.

- **Midnight Navy (`#111827`):** Primary brand ink, primary action surfaces, and dark-mode ground.
- **Warm Ivory (`#F2F0E9`):** Primary light-mode editorial canvas and dark-mode primary ink.
- **Soft Lime (`#B7D96B`):** Signature accent for highlights, active states, and studio badges, always paired with dark `#111827` ink for accessible contrast.
- **Status roles:** Semantic green (`#2E6B34`) for verified/free indicators, amber (`#9A5B00`) for freemium/warnings, and crimson (`#BA1A1A`) for errors.

```yaml
colors:
  soft-lime: "#B7D96B"
  on-soft-lime: "#111827"
  midnight-navy: "#111827"
  warm-ivory: "#F2F0E9"
  success: "#2E6B34"
  on-success: "#FFFFFF"
  warning: "#9A5B00"
  on-warning: "#FFFFFF"
  light:
    primary: "#111827"
    on-primary: "#FFFFFF"
    primary-container: "#1F2937"
    on-primary-container: "#F2F0E9"
    secondary: "#4C6700"
    on-secondary: "#FFFFFF"
    secondary-container: "#CCEF7E"
    on-secondary-container: "#151F00"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#410002"
    background: "#F2F0E9"
    on-background: "#111827"
    surface: "#F2F0E9"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F7F6F1"
    surface-container: "#EAE8E1"
    surface-container-high: "#E1DFD7"
    on-surface: "#111827"
    on-surface-variant: "#4B5563"
    outline: "#6B7280"
    outline-variant: "#D6D3CB"
    inverse-surface: "#111827"
    inverse-on-surface: "#F2F0E9"
  dark:
    primary: "#B7D96B"
    on-primary: "#111827"
    primary-container: "#1F2937"
    on-primary-container: "#F2F0E9"
    secondary: "#B7D96B"
    on-secondary: "#111827"
    secondary-container: "#384E00"
    on-secondary-container: "#DAFE8B"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#111827"
    on-background: "#F2F0E9"
    surface: "#111827"
    surface-container-lowest: "#0D131F"
    surface-container-low: "#182032"
    surface-container: "#1F2937"
    surface-container-high: "#2B3648"
    on-surface: "#F2F0E9"
    on-surface-variant: "#9CA3AF"
    outline: "#6B7280"
    outline-variant: "#374151"
    inverse-surface: "#F2F0E9"
    inverse-on-surface: "#111827"
```

## Typography

Headings use **Montserrat** for geometric editorial authority and tight tracking. Body copy and interface controls use **Inter** for high-legibility scanning across dense directories, comparison tables, and studio workflows. Code snippets and model identifiers use **Fira Code**.

Every display and headline level above `32px` includes a `-mobile` counterpart for `390px` viewports.

```yaml
typography:
  display-lg:
    fontFamily: "Montserrat"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 62px
    letterSpacing: -1.2px
  display-lg-mobile:
    fontFamily: "Montserrat"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.6px
  display-md:
    fontFamily: "Montserrat"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.8px
  display-md-mobile:
    fontFamily: "Montserrat"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Montserrat"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -0.4px
  headline-lg-mobile:
    fontFamily: "Montserrat"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Montserrat"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  headline-sm:
    fontFamily: "Montserrat"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Montserrat"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-sm:
    fontFamily: "Fira Code"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop layouts use a centered **1280px max-width 12-column grid** with `24px` gutters and `32px` outer page margins. Mobile layouts (`390px`) collapse to a single fluid column with `16px` outer margins and `16px` grid gutters. A strict `4px`/`8px` spacing scale governs all internal padding and section rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 72px
  page-margin: 32px
  page-margin-mobile: 16px
```

## Elevation & Depth

Hierarchy is established primarily through **tonal surface contrast** and **crisp 1px hairline borders** (`outline-variant`). Cards sit as crisp `#FFFFFF` (`surface-container-lowest`) surfaces against the Warm Ivory (`#F2F0E9`) canvas with subtle, diffused ambient elevation (`0 2px 12px rgba(17, 24, 39, 0.05)`) rather than heavy drop shadows. Glassmorphism and backdrop blurs are avoided to preserve editorial clarity.

## Shapes

The shape language is clean, architectural, and structured. Interactive buttons and inputs use `8px` (`DEFAULT`) or `12px` (`md`) corners, editorial cards use `16px` (`lg`), and status pills or category filters use `9999px` (`full`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, restrained, and functional—never decorative. Interactive hover states and theme switches respond in `120ms`, while drawers and modals enter in `220ms` with smooth deceleration. Only `transform`, `opacity`, and `color` properties animate, honoring `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Authoritative, clear, and transparent. Never exaggerate capabilities or invent benchmarks.
- **Capitalisation:** Title Case for primary navigation, section headings, and primary CTAs; Sentence case for descriptions, metadata, and editorial body copy.
- **Button and action labels:** Action-oriented verb phrases (`Explore AI Models`, `Discover Experiments`, `View Details`, `Compare Models`, `Request Service`).
- **Trust & Transparency:** Explicitly distinguish verified provider specifications (with last-updated dates) from editorial reviews, and clearly label sponsored or affiliate links.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
