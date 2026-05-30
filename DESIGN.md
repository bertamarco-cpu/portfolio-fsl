---
name: AeroTech Portfolio
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#434655'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#795900'
  on-secondary: '#ffffff'
  secondary-container: '#ffc329'
  on-secondary-container: '#6f5100'
  tertiary: '#943700'
  on-tertiary: '#ffffff'
  tertiary-container: '#bc4800'
  on-tertiary-container: '#ffede6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#ffdf9f'
  secondary-fixed-dim: '#f9bd22'
  on-secondary-fixed: '#261a00'
  on-secondary-fixed-variant: '#5c4300'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb596'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#7d2d00'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
  code-sm:
    fontFamily: Geist
    fontSize: 13px
    fontWeight: '400'
    lineHeight: '1.5'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 1.5rem
  margin-mobile: 1rem
  margin-desktop: 2.5rem
  stack-sm: 0.5rem
  stack-md: 1rem
  stack-lg: 2rem
---

## Brand & Style

This design system is built for a professional ICT portfolio documenting a PCTO internship at Orio al Serio airport. The brand personality balances the rigorous, technical nature of aviation informatics with an approachable, international student perspective. 

The aesthetic follows a **Corporate / Modern** direction with a focus on **Dashboard-inspired layout**. It prioritizes clarity, systematic organization, and a sense of "flight readiness." The goal is to evoke a feeling of precision, reliability, and modern technological integration, mirroring the operational environment of a major airline and airport infrastructure.

## Colors

The palette is rooted in functional aviation aesthetics.
- **Primary (Aviation Tech):** A deep, energetic blue used for primary actions, navigation markers, and technical highlights.
- **Secondary (Ryanair Touch):** A vibrant amber used sparingly for alerts, status indicators, and subtle brand nods, ensuring high visibility without overwhelming the professional tone.
- **Background:** A crisp slate-50 base provides a clean, breathable canvas that reduces eye strain and emphasizes content hierarchy.
- **Typography/Dark Elements:** A rich slate-900 provides maximum contrast for legibility, used for headlines and primary body text.

## Typography

The typography system utilizes **Inter** for its exceptional legibility and systematic, geometric feel—ideal for a technical portfolio. For labels and technical data, **Geist** provides a monospaced-adjacent precision that reinforces the informatics theme.

Headlines should be bold and tight-tracked to mirror airport signage. Body text maintains generous line height for readability. Labels use uppercase and slight tracking to differentiate metadata from prose.

## Layout & Spacing

The layout employs a **Fluid Grid** model with strict horizontal constraints to maintain a dashboard feel. 
- **Desktop (1024px+):** 12-column grid with 24px gutters. Content is often organized into "tiles" or "modules" that span 3, 4, or 6 columns.
- **Tablet (768px - 1023px):** 8-column grid with 20px gutters.
- **Mobile (Below 768px):** 4-column grid with 16px gutters. Elements predominantly stack vertically.

Spacing follows an 8px base unit. Use larger "stack" spacing between distinct sections (e.g., between internship phases) and tighter "stack" spacing for internal component elements (e.g., title to description).

## Elevation & Depth

To maintain a modern, clean look, this design system avoids heavy shadows. Instead, it uses **Tonal Layers** and **Low-Contrast Outlines**.

- **Surface Levels:** The main background is `slate-50`. Cards and containers use a pure white surface to "lift" from the page.
- **Shadows:** A singular `shadow-sm` (subtle 2px blur, 5% opacity) is used only on interactive cards to provide a tactile hint without cluttering the UI.
- **Borders:** Subtle `slate-200` borders (1px) are used to define boundaries in high-density data areas, mimicking technical schematics.

## Shapes

The design system uses a **Rounded** shape language to soften the technical edge of the content, making it approachable. 

The primary container shape is `rounded-3xl` (1.5rem/24px) for major cards and sections. Smaller interactive elements like buttons and inputs use `rounded-lg` (0.5rem/8px) to maintain a professional, sharp association with software interfaces.

## Components

### Buttons
- **Primary:** Solid `blue-600` with white text. `rounded-lg`. High-contrast.
- **Secondary:** Ghost style with `blue-600` border and text.
- **Interaction:** 150ms ease-in-out transition on hover, shifting background color slightly darker.

### Cards (The "Module" Component)
- Background: White.
- Border-radius: `rounded-3xl`.
- Padding: 2rem.
- Used for: Project summaries, internship daily logs, and technical skill clusters.

### Status Chips
- Used for: Task status (e.g., "In Progress", "Completed").
- Style: Small, all-caps `label-md` typography.
- Colors: `slate-100` background for neutral, `blue-100` for active, and `amber-100` for attention.

### Input Fields
- Background: `slate-50`.
- Border: 1px `slate-200`.
- Focus State: 2px `blue-600` ring with 0px offset.

### Navigation (The "Flight Path")
- A vertical or horizontal progress indicator used to navigate the PCTO timeline.
- Use the Secondary Accent (`amber-400`) for the "current" location indicator to ensure immediate visual orientation.