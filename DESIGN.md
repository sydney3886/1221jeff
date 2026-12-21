---
name: Pastel Macaron Glass
colors:
  surface: '#fbf9f5'
  surface-dim: '#dbdad6'
  surface-bright: '#fbf9f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ef'
  surface-container: '#efeeea'
  surface-container-high: '#eae8e4'
  surface-container-highest: '#e4e2de'
  on-surface: '#1b1c1a'
  on-surface-variant: '#524346'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f0ed'
  outline: '#847376'
  outline-variant: '#d6c1c5'
  surface-tint: '#8a4b5c'
  primary: '#8a4b5c'
  on-primary: '#ffffff'
  primary-container: '#f4a6b8'
  on-primary-container: '#733949'
  inverse-primary: '#ffb1c3'
  secondary: '#67577f'
  on-secondary: '#ffffff'
  secondary-container: '#e3cffe'
  on-secondary-container: '#66567e'
  tertiary: '#36675a'
  on-tertiary: '#ffffff'
  tertiary-container: '#93c6b6'
  on-tertiary-container: '#215347'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9e0'
  primary-fixed-dim: '#ffb1c3'
  on-primary-fixed: '#38091a'
  on-primary-fixed-variant: '#6e3444'
  secondary-fixed: '#ecdcff'
  secondary-fixed-dim: '#d2beed'
  on-secondary-fixed: '#221438'
  on-secondary-fixed-variant: '#4e4066'
  tertiary-fixed: '#b9eddc'
  tertiary-fixed-dim: '#9ed1c0'
  on-tertiary-fixed: '#002019'
  on-tertiary-fixed-variant: '#1c4f42'
  background: '#fbf9f5'
  on-background: '#1b1c1a'
  surface-variant: '#e4e2de'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 3.5rem
    fontWeight: '700'
    lineHeight: 4rem
    letterSpacing: -0.03em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 2.75rem
    fontWeight: '700'
    lineHeight: 3.25rem
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 2rem
    fontWeight: '700'
    lineHeight: 2.5rem
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 1.5rem
    fontWeight: '700'
    lineHeight: 2rem
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 1.25rem
    fontWeight: '600'
    lineHeight: 1.75rem
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 1.125rem
    fontWeight: '600'
    lineHeight: 1.5rem
    letterSpacing: 0em
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 1rem
    fontWeight: '500'
    lineHeight: 1.5rem
    letterSpacing: -0.005em
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 0.875rem
    fontWeight: '500'
    lineHeight: 1.25rem
    letterSpacing: 0em
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 0.75rem
    fontWeight: '500'
    lineHeight: 1rem
    letterSpacing: 0.01em
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 0.8125rem
    fontWeight: '600'
    lineHeight: 1.125rem
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 0.6875rem
    fontWeight: '600'
    lineHeight: 0.875rem
    letterSpacing: 0.02em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  gutter: 1rem
  gutter-compact: 0.75rem
  margin: 1.25rem
  margin-dock: 1.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 0.75rem
  space-lg: 1.25rem
  space-xl: 1.75rem
---

## Brand & Style

This design system blends delicate tactile sweetness with high-end digital polish. Rooted in contemporary Korean lifestyle aesthetics, it evokes feelings of comfort, warmth, quiet delight, and organized calm. The visual metaphor pairs soft French confectionery—light, airy, and gently tinted—with ultra-smooth, high-end mobile glassmorphism.

The aesthetic philosophy relies on:
- **Soft Dreamy Minimalism:** Generous breathing room, subtle tone-on-tone depth, and uncluttered compositions that highlight widgets, app icons, and playful micro-indicators.
- **Frosted Glass Luminosity:** Multi-layered, semi-translucent backdrops that refract gentle pastel gradients underneath, yielding high clarity without visual heaviness.
- **Playful Tenderness:** Pill-shaped elements, pillowy proportions, soft bounce mechanics, and micro-embossed accents that make touch interactions feel physical and satisfying.

## Colors

The color palette draws directly from freshly baked macarons:
- **Primary (`#F4A6B8` - Strawberry Cream Pink):** Active toggles, key action items, status notifications, and heart icons.
- **Secondary (`#C9B6E4` - Lavender Macaron):** Floating accessory elements, system badges, calendar markers, and secondary focus rings.
- **Tertiary (`#AEE2D1` - Sweet Mint Glaze):** Toggled switches, battery status levels, success indicators, and refreshing health/step widgets.
- **Accent Peach (`#FFD1BA`):** Supplementary highlight for notification pips, weather widgets, and warm alerts.
- **Neutral Canvas (`#FFFDF9` - Vanilla Meringue):** Base wallpaper tone and root canvas backdrop.
- **Glass Overlays:** 
  - Elevated surfaces use `rgba(255, 255, 255, 0.65)` to `rgba(255, 255, 255, 0.85)` with light diffusion.
  - Surface borders use `rgba(255, 255, 255, 0.90)` on the top/left edge and `rgba(255, 255, 255, 0.35)` on the bottom/right edge to simulate soft rim light.
- **Text & Contrast:** Deep soft plum-slate (`#4A3E4E`) for primary readability; muted mauve-gray (`#8F8295`) for secondary labels. Pure harsh black is never used.

## Typography

The typography system relies on **Plus Jakarta Sans**, chosen for its geometric purity, soft curved terminals, open counters, and high legibility across small icon labels, system clocks, and widget headers. It seamlessly mirrors the warm, rounded geometry favored in modern Korean mobile lifestyle apps.

Guidelines:
- **Lockscreen & Clock Display:** Big, bold numbers utilize relaxed optical spacing with softened strokes to prevent aggressive digital rigidity.
- **App Labels & Metadata:** Set in `body-sm` or `label-sm` with slightly bumped font weights (500 to 600) to maintain crisp legibility over colorful wallpaper backdrops.
- **Case & Punctuation:** Sentence-case is preferred across widgets, dialogs, and notifications to maintain an intimate, conversational tone.

## Layout & Spacing

The mobile home screen uses a flexible 4-column fluid modular grid tailored for touch targets and customizable widgets (1x1 icons, 2x1 pill widgets, 2x2 square cards, 4x2 banners).

- **Screen Margins:** Fixed `1.25rem` (20px) horizontal inset keeps icons away from curved bezel boundaries.
- **Dock Safe Zone:** Bottom shelf has a dynamic safe area margin of `1.5rem` to prevent thumb fatigue and avoid system navigation bars.
- **Internal Padding:** Widgets feature generous internal padding (`space-lg`) to preserve the airy macaron visual rhythm.
- **Widget Gap / Gutter:** Maintained at `1rem` on standard devices and `0.75rem` on compact devices to establish visual groupings without crowding.

## Elevation & Depth

Depth is achieved through liquid glass refraction, multi-layered translucency, and soft colored light spill rather than heavy black drop shadows.

- **Level 0 (Root Wallpaper):** Soft pastel mesh gradient shifting across vanilla meringue, peach blush, and faint lavender.
- **Level 1 (App Tiles & Folders):** `backdrop-filter: blur(20px)`, surface `rgba(255, 255, 255, 0.70)`, accented with an ultra-thin dual-tone outline: `1.5px solid rgba(255, 255, 255, 0.8)` on top fading to `rgba(255, 255, 255, 0.2)` on bottom. Casts an ambient shadow: `0 8px 24px rgba(201, 182, 228, 0.18)`.
- **Level 2 (Interactive Widgets & Bottom Dock):** `backdrop-filter: blur(28px)`, surface `rgba(255, 255, 255, 0.80)`. Ambient shadow: `0 12px 32px rgba(244, 166, 184, 0.22)`.
- **Level 3 (Modal Sheets & Active Toggles):** `backdrop-filter: blur(40px)`, surface `rgba(255, 255, 255, 0.92)`. Inner bevel highlight `inset 0 1px 2px rgba(255, 255, 255, 1)`. Ambient shadow: `0 16px 40px rgba(74, 62, 78, 0.08)`.

## Shapes

The shape system strictly incorporates ultra-rounded geometry (`roundedness: 3`, or `rounded-3xl` / pill-shaped) to emulate the plump, baked curves of macarons and soft clay squiggles.

- **App Icons:** Continuous superellipse / squircle with high curvature (`1.5rem` corner radius on standard 60px icons).
- **Widgets:** `rounded-3xl` (2rem) providing an uninterrupted, plush container look.
- **Buttons, Badges, & Search Bar:** Fully rounded pill silhouettes (`9999px`).
- **Inner Micro-elements:** Nested toggles, progress bars, and chip indicators always inherit smooth rounded ends.

## Components

### App Icons & Badges
- **Icon Container:** 60x60px squircle featuring soft pastel base fills with subtle inner radial gradients.
- **Notification Pip:** Strawberry cream pill badge (`#F4A6B8`) with creamy white bold typography (`label-sm`), floating with a `2px` vanilla border cutout.

### Home Screen Widgets (Music, Weather, Battery, Calendar)
- **Base Style:** Level 2 frosted glass container with `rounded-3xl` curvature and subtle gradient rim.
- **Playful Accents:** Embedded mini-illustrations (e.g., smiling clouds, macaron battery meters) rendered with soft duotone tints.
- **Music Widget:** Vinyl disc artwork peeking out of a frosted pill pocket with strawberry pink progress tracking.

### Buttons & Interactive Chips
- **Primary Button:** Pill-shaped, gradient-filled (`#F4A6B8` to `#FFD1BA`), text in dark plum `#4A3E4E`, bouncing downward scale on tap (`transform: scale(0.96)`).
- **Secondary Glass Chip:** Semi-translucent white pill (`rgba(255,255,255,0.75)`), accented with soft lavender borders (`#C9B6E4`) and `space-sm` vertical padding.

### Toggle Switches & Radio Indicators
- **Switch Track:** Mint cream (`#AEE2D1`) when active; muted warm ivory (`#EFE8E1`) when inactive.
- **Thumb:** Glossy pure white circle with an inset glazed highlight, smoothly sliding with spring physics.

### Search Pill & Input Field
- **Surface:** Horizontal frosted glass bar, `backdrop-filter: blur(24px)`, `rounded-full` height 48px.
- **Iconography & Placeholder:** Soft plum icon paired with `#8F8295` placeholder text ("Search apps, notes, reminders..."). Includes a micro pastel microphone or star sparkle icon on the right trailing edge.

### Floating Dock
- **Container:** Extended pill bar suspended `1.5rem` above the bottom edge, holding 4-5 core apps.
- **Visuals:** High-blur glassmorphic slab (`rgba(255, 255, 255, 0.65)`) with an iridescent top rim highlight (`rgba(255, 255, 255, 0.95)`), producing a luminous floating pedestal for primary tools.