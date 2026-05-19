---
name: Auto Zonic Visual Identity
colors:
  surface: '#131316'
  surface-dim: '#131316'
  surface-bright: '#39393c'
  surface-container-lowest: '#0e0e11'
  surface-container-low: '#1b1b1e'
  surface-container: '#1f1f22'
  surface-container-high: '#2a2a2d'
  surface-container-highest: '#353438'
  on-surface: '#e4e1e6'
  on-surface-variant: '#e9bcb3'
  inverse-surface: '#e4e1e6'
  inverse-on-surface: '#303033'
  outline: '#b0877f'
  outline-variant: '#5f3f38'
  surface-tint: '#ffb4a5'
  primary: '#ffb4a5'
  on-primary: '#650a00'
  primary-container: '#ff5637'
  on-primary-container: '#590800'
  inverse-primary: '#ba1c00'
  secondary: '#bdf4ff'
  on-secondary: '#00363d'
  secondary-container: '#00e3fd'
  on-secondary-container: '#00616d'
  tertiary: '#c8c5cb'
  on-tertiary: '#303034'
  tertiary-container: '#919095'
  on-tertiary-container: '#29292d'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad3'
  primary-fixed-dim: '#ffb4a5'
  on-primary-fixed: '#3e0400'
  on-primary-fixed-variant: '#8e1300'
  secondary-fixed: '#9cf0ff'
  secondary-fixed-dim: '#00daf3'
  on-secondary-fixed: '#001f24'
  on-secondary-fixed-variant: '#004f58'
  tertiary-fixed: '#e4e1e7'
  tertiary-fixed-dim: '#c8c5cb'
  on-tertiary-fixed: '#1b1b1f'
  on-tertiary-fixed-variant: '#47464b'
  background: '#131316'
  on-background: '#e4e1e6'
  surface-variant: '#353438'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Sora
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Sora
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
  label-tech:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 64px
  container-max: 1280px
---

## Brand & Style

The design system is engineered to reflect the precision and high-octane energy of automotive modification. It targets car enthusiasts who value performance, aesthetics, and technical superiority. The brand personality is aggressive yet premium, mirroring the sleek lines of a modern sports car.

The visual style is a fusion of **Corporate/Modern** structure and **Glassmorphism**, utilizing translucent layers and vibrant blurs to mimic the diffusion of automotive LED lighting and neon underglows. Every interface element should feel like a high-end dashboard instrument—precise, functional, and visually striking.

Key visual pillars:
- **Kinetic Energy:** Use of slanted lines and high-contrast accents to imply speed.
- **Technical Precision:** Monospaced-influenced sans-serifs for technical specifications.
- **Atmospheric Depth:** A deep "Garage" dark mode that allows product photography and lighting modifications to pop.

## Colors

This design system uses a high-contrast dark foundation to highlight the vibrant "Racing Red" and "Electric Blue" accents.

- **Primary (Racing Red):** Used for critical calls to action, performance highlights, and brand emphasis. It evokes urgency and power.
- **Secondary (Electric Blue):** Dedicated to technical details, lighting products (LEDs/HIDs), and "cool-running" modifications.
- **Background Tiers:** The UI uses a deep charcoal gradient. The base layer is `#0F0F12`, while interactive surfaces use `#1A1A1E` to create a "machined metal" feel.
- **Semantic Colors:** Success is represented by a high-visibility lime, and warnings by a saturated amber, consistent with automotive dashboard icon standards.

## Typography

Typography is designed to bridge the gap between technical documentation and high-end marketing. 

- **Sora** is the primary choice for headlines. Its geometric construction and wide stance give it an "engineered" look that remains highly legible when bolded. It handles Sinhala script headers with a modern, clean weight that matches English technical terms.
- **Inter** serves as the workhorse for body copy and Sinhala descriptions. Its neutral character ensures that dense technical specifications remain readable.
- **Geist** is used specifically for technical data points (e.g., "12V", "8000 Lumens", "Part No: 8821"). Its monospaced rhythm suggests precision and catalog-like accuracy.

**Sinhala/English Hierarchy:** When displaying dual-language content, the Sinhala text should be 10% larger than the English technical term to ensure visual parity in perceived weight.

## Layout & Spacing

The layout follows a **Fluid Grid** model based on a 12-column system. The spacing rhythm is tight and disciplined, using a 4px base unit to reflect the tight tolerances found in automotive engineering.

- **Mobile:** A single-column flow with 16px side margins. Cards span the full width to maximize product photography impact.
- **Desktop:** A 12-column grid with 24px gutters. Use asymmetrical layouts to create a sense of movement; for example, product imagery may span 7 columns while technical specs occupy 5.
- **Reflow Rules:** On tablet/mid-size screens, grid items should collapse from 4-up to 2-up rows. Technical tables should shift to horizontal scrolling cards to maintain legibility of specifications.

## Elevation & Depth

Elevation in this design system is not achieved through traditional shadows, but through **Tonal Layers** and **Luminous Accents**.

1.  **Level 0 (Base):** Deepest black `#0A0A0B`.
2.  **Level 1 (Surface):** `#16161A` with a subtle 1px border of `#2D2D35`. Used for primary cards.
3.  **Level 2 (Active):** Surfaces that "glow." Use a backdrop blur (20px) with a semi-transparent primary color overlay (10% opacity). 
4.  **The "Underglow" Effect:** High-priority components (like featured Baffles or Headlights) use a soft outer glow (`box-shadow`) in the accent color (Racing Red or Electric Blue) with a high blur radius (40px+) and very low opacity (15%). This mimics car lighting on asphalt.

## Shapes

The shape language is **Soft (0.25rem)** to maintain a disciplined, technical appearance. 

- **Standard Elements:** Buttons, input fields, and tags use a 4px (0.25rem) radius, suggesting machined parts.
- **Large Containers:** Product cards and hero sections use 8px (0.5rem) to slightly soften the technical edge for a more premium feel.
- **Icons:** Use sharp or slightly rounded corners. Avoid perfectly circular containers unless they are specifically mimicking gauges or dials.

## Components

### Buttons
- **Primary:** Solid Racing Red (`#FF2A00`) with white text. On hover, add a 12px Electric Blue glow.
- **Secondary:** Transparent background with a 2px Electric Blue border. Text is Sora Bold.
- **Ghost:** No border, text-only with the secondary color. Used for "View Specs" or secondary technical actions.

### Cards
- **Product Card:** Dark grey background (`#16161A`). The product image should be "cut out" (transparent PNG) to sit over a subtle gradient glow that matches the product category (Blue for lights, Red for performance parts).
- **Technical Chip:** Small, rectangular tags with Geist font. Background: `#2D2D35`, Text: White.

### Input Fields
- Dark background (`#0F0F12`) with a bottom-only 2px border that turns Electric Blue when focused. Labels should be in English (Small/Caps) with Sinhala as the main placeholder.

### Checkboxes & Radio Buttons
- Custom square designs with a "check" that glows in Electric Blue. These should look like toggle switches found in high-end vehicle cockpits.

### Interactive Lists
- For part catalogs, use alternating row colors (`#16161A` and `#1A1A1E`) with a 1px border between items. Highlighting a row should trigger a left-side color bar in the Primary color.