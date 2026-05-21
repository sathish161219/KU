---
name: Pro-Service POS Design System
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
  on-surface-variant: '#43474d'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#74777e'
  outline-variant: '#c4c6ce'
  surface-tint: '#49607e'
  primary: '#000f22'
  on-primary: '#ffffff'
  primary-container: '#0a2540'
  on-primary-container: '#768dad'
  inverse-primary: '#b0c8eb'
  secondary: '#00658d'
  on-secondary: '#ffffff'
  secondary-container: '#00baff'
  on-secondary-container: '#004663'
  tertiary: '#000f22'
  on-tertiary: '#ffffff'
  tertiary-container: '#142538'
  on-tertiary-container: '#7c8ca4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d2e4ff'
  primary-fixed-dim: '#b0c8eb'
  on-primary-fixed: '#001c37'
  on-primary-fixed-variant: '#314865'
  secondary-fixed: '#c6e7ff'
  secondary-fixed-dim: '#81cfff'
  on-secondary-fixed: '#001e2d'
  on-secondary-fixed-variant: '#004c6b'
  tertiary-fixed: '#d3e4fe'
  tertiary-fixed-dim: '#b7c8e1'
  on-tertiary-fixed: '#0b1c30'
  on-tertiary-fixed-variant: '#38485d'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style

The design system is engineered for a high-performance technology brand specializing in transactional environments. The brand personality is characterized by **unwavering reliability, technical precision, and modern approachability**. It positions the product as an essential, high-uptime partner for businesses, moving away from the coldness of traditional enterprise software toward a sleek, user-centric fintech aesthetic.

The chosen style is **Modern Corporate**. It leverages vast whitespace to reduce cognitive load in fast-paced sales environments, combined with high-contrast typography and subtle depth. This approach ensures that the interface feels both authoritative enough for financial management and intuitive enough for mobile field services.

## Colors

This design system utilizes a palette rooted in "Trust Blue" and "Innovation Cyan." 

- **Primary (#0A2540):** A deep, professional navy used for core brand elements, navigation, and primary text to establish authority and stability.
- **Secondary (#00BAFF):** A vibrant cyan used sparingly as an action color to draw attention to "New Transaction" or "Sync" buttons and to signal innovation.
- **Tertiary (#64748B):** A cool slate grey for secondary information, icons, and non-critical UI metadata.
- **Neutral (#F8FAFC / #FFFFFF):** High-clarity backgrounds that maintain a clean, sterile, and organized environment.

Success, Error, and Warning states should use accessible variants of green, red, and amber, specifically tuned to maintain high contrast against the primary blue.

## Typography

The typography system relies exclusively on **Inter** to ensure maximum legibility across diverse hardware, from high-resolution desktop monitors to handheld POS terminals. 

Headlines utilize tighter letter-spacing and semi-bold weights to create a "tech-forward" and structured hierarchy. Body text is prioritized for rapid scanning, using a generous line height (1.5x) to prevent fatigue during long shifts. For small-scale data visualization and table headers, use the `label-md` style with increased letter spacing to ensure clarity at small sizes.

## Layout & Spacing

The layout is built on a **12-column fluid grid** for desktop and a **4-column grid** for mobile. We employ an **8px linear scale** for all spacing and dimensions to maintain mathematical harmony and ease of implementation.

- **Desktop:** Center-aligned fixed container (1280px) for administrative dashboards.
- **Mobile/Handheld:** Edge-to-edge layout with 16px safe-area margins.
- **Touch Targets:** Minimum touch target size of 44x44px for all mobile POS actions to ensure accuracy in high-speed service environments.

Whitespace should be used aggressively to separate transactional data from navigation, ensuring the "Pay" or "Complete" actions are never crowded.

## Elevation & Depth

This design system uses **Ambient Shadows** and **Tonal Layering** to create a sense of organized depth.

- **Level 0 (Background):** White or Light Gray (#F8FAFC).
- **Level 1 (Cards/Content):** Pure white surfaces with a subtle 1px border (#E2E8F0) and a soft, low-opacity shadow (Y: 4px, Blur: 12px, Opacity: 4%).
- **Level 2 (Modals/Popovers):** Higher elevation with more pronounced shadows (Y: 10px, Blur: 24px, Opacity: 8%) to draw focus during critical tasks like "Process Refund."

Avoid heavy black shadows; instead, use a slight blue tint in the shadow color (e.g., tinting the shadow with the primary color at 5% opacity) to maintain brand cohesion and a "clean" feel.

## Shapes

The shape language is **Rounded**, favoring a friendly and modern geometry that softens the corporate nature of the product.

- **Standard Elements (Inputs/Buttons):** 0.5rem (8px) corner radius.
- **Large Elements (Cards/Containers):** 1rem (16px) corner radius.
- **Selection Indicators:** Use pill-shaped (fully rounded) indicators for chips and status tags (e.g., "Paid" or "Pending").

The 8px base radius provides a balance between the precision of a technical tool and the approachability of a modern consumer app.

## Components

### Buttons
- **Primary:** Solid #0A2540 with White text. 8px radius. High emphasis.
- **Secondary:** Transparent with #0A2540 border and text.
- **Action/Innovation:** Solid #00BAFF with White text for key sales conversions.

### Input Fields
Inputs should feature a subtle light gray background (#F1F5F9) that transitions to a white background with a 2px #00BAFF border on focus. Labels must always be visible above the field in `body-sm` bold.

### Cards
Cards are the primary container for POS items and service listings. They should use a 1px #E2E8F0 border and 16px internal padding. On hover, the shadow elevation should increase slightly to provide tactile feedback.

### Status Chips
Status chips (e.g., "Active," "Out of Stock") use a semi-transparent background of the status color with a high-contrast text version of the same color. They are always fully rounded (pill-shaped).

### Line Icons
Use 24px stroke-based icons with a 2px weight. Icons should be simplified and monoline to match the Inter typeface's clean profile.