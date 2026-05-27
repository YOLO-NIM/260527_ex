---
name: Feline Wellness System
colors:
  surface: "#faf9f8"
  surface-dim: "#dbdad9"
  surface-bright: "#faf9f8"
  surface-container-lowest: "#ffffff"
  surface-container-low: "#f5f3f3"
  surface-container: "#efeded"
  surface-container-high: "#e9e8e7"
  surface-container-highest: "#e3e2e2"
  on-surface: "#1b1c1c"
  on-surface-variant: "#414941"
  inverse-surface: "#303030"
  inverse-on-surface: "#f2f0f0"
  outline: "#717971"
  outline-variant: "#c1c9bf"
  surface-tint: "#386846"
  primary: "#386846"
  on-primary: "#ffffff"
  primary-container: "#76a982"
  on-primary-container: "#083d1f"
  inverse-primary: "#9ed3a9"
  secondary: "#5f5e5a"
  on-secondary: "#ffffff"
  secondary-container: "#e5e2dc"
  on-secondary-container: "#656460"
  tertiary: "#58614d"
  on-tertiary: "#ffffff"
  tertiary-container: "#97a18a"
  on-tertiary-container: "#2f3826"
  error: "#ba1a1a"
  on-error: "#ffffff"
  error-container: "#ffdad6"
  on-error-container: "#93000a"
  primary-fixed: "#b9efc4"
  primary-fixed-dim: "#9ed3a9"
  on-primary-fixed: "#00210d"
  on-primary-fixed-variant: "#1f5030"
  secondary-fixed: "#e5e2dc"
  secondary-fixed-dim: "#c9c6c1"
  on-secondary-fixed: "#1c1c18"
  on-secondary-fixed-variant: "#474743"
  tertiary-fixed: "#dce6cc"
  tertiary-fixed-dim: "#c0cab1"
  on-tertiary-fixed: "#161e0e"
  on-tertiary-fixed-variant: "#414a37"
  background: "#faf9f8"
  on-background: "#1b1c1c"
  surface-variant: "#e3e2e2"
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: "700"
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: "700"
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: "600"
    lineHeight: 32px
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: "600"
    lineHeight: 28px
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: "400"
    lineHeight: 28px
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: "400"
    lineHeight: 24px
  label-md:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: "600"
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

This design system establishes a nurturing and reliable environment for cat owners. The visual direction balances the clinical precision of veterinary medicine with the warmth of a domestic setting.

The aesthetic is **Modern Organic**, characterized by expansive whitespace, soft geometry, and a tactile quality that feels approachable yet professional. We avoid clinical coldness by utilizing high-quality lifestyle photography of healthy cats in natural light, paired with a sophisticated pastel palette. The goal is to evoke a sense of calm, reassurance, and expertise, ensuring users feel their pets are in safe, capable hands.

## Colors

The palette is rooted in nature and comfort.

- **Primary (Sage Green):** Used for key actions and health-related indicators. It represents growth and vitality while maintaining a soothing presence.
- **Secondary (Warm Cream):** Replaces pure white as the primary surface color to reduce eye strain and create a "home-like" warmth.
- **Tertiary (Mint Frost):** Used for subtle backgrounds, tags, and secondary decorative elements to add depth without clutter.
- **Neutral (Deep Charcoal):** Provides high-leveled legibility for long-form health information. Avoid pure black (#000) to keep the contrast gentle on the eyes.

## Typography

We utilize **Plus Jakarta Sans** for headings to leverage its soft, rounded terminals which feel friendly and modern. For body copy, **Manrope** provides a highly legible, professional structure that excels in information-dense health articles.

Scale font weights carefully: use Semi-Bold (600) for sub-headers to maintain a clear hierarchy without appearing aggressive. Paragraph text should always favor a generous line height (1.5x or greater) to ensure medical information is easy to scan and digest.

## Layout & Spacing

The layout follows a **Fluid Grid** model with an emphasis on "breathing room."

- **Desktop:** A 12-column grid with 24px gutters. Use wide margins (40px+) to center the content and focus the user's attention.
- **Mobile:** A 4-column grid with 16px margins.
- **Rhythm:** Use an 8px base unit. Vertical spacing between sections should be significant (stack-lg) to prevent the health data from feeling overwhelming. Group related information (like a cat's vital signs) with stack-sm.

## Elevation & Depth

Depth is created through **Soft Ambient Shadows** rather than hard lines.

Surfaces use a subtle "Floating" effect. The primary background is the Secondary Cream color; interactive cards should be pure white (#FFFFFF) with a 12% opacity shadow (0px 4px 20px) in a slightly tinted green-gray color. This creates a soft "pillowy" lift that feels safe and tactile. Avoid heavy borders; instead, use 1px strokes of the Tertiary color (#E3EDD3) to define boundaries only when necessary.

## Shapes

In alignment with the friendly brand personality, we use a **consistent 20px corner radius** for all primary containers and cards.

Buttons should utilize a fully rounded (pill-shaped) style to encourage interaction. Input fields and smaller UI components should stick to the `rounded-lg` (16px) or `rounded-xl` (24px) tokens to maintain a cohesive, organic silhouette that mimics the softness of the feline subjects.

## Components

### Health Information Cards

Cards are the primary vehicle for content. They should feature a pure white background, 20px rounded corners, and a soft shadow. Include a "Primary Green" header strip or icon for high-priority health alerts. Use Manrope Medium for captions.

### Service Packages

Present checkup tiers in side-by-side containers. The "Recommended" package should have a subtle 2px border in Sage Green. Use the Display Typography for pricing and include a clear, pill-shaped CTA button at the bottom of each card.

### Booking Form

Input fields should have a Warm Cream background (slightly darker than the page) to provide a clear target. Use 16px rounded corners. Success states should use the Sage Green for borders and icons. Ensure labels are always visible above the field in Manrope Semi-Bold.

### Chips & Tags

Use for categorizing health topics (e.g., "Nutrition," "Vaccination"). These should be low-contrast: Tertiary Green background with a slightly darker green text, using 100px (pill) radius and 12px Manrope Bold font.
