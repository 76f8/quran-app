---
name: Sacred Serenity Dark
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#1E1E1E'
  surface-container-high: '#2A2A2A'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#bfc9bd'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#899388'
  outline-variant: '#3f4940'
  surface-tint: '#85d99a'
  primary: '#85d99a'
  on-primary: '#00391a'
  primary-container: '#006432'
  on-primary-container: '#8ade9f'
  inverse-primary: '#126c39'
  secondary: '#e9c349'
  on-secondary: '#3c2f00'
  secondary-container: '#af8d11'
  on-secondary-container: '#342800'
  tertiary: '#c8c8b0'
  on-tertiary: '#303221'
  tertiary-container: '#565845'
  on-tertiary-container: '#cdceb6'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#a0f5b4'
  primary-fixed-dim: '#85d99a'
  on-primary-fixed: '#00210c'
  on-primary-fixed-variant: '#005228'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#e4e4cc'
  tertiary-fixed-dim: '#c8c8b0'
  on-tertiary-fixed: '#1b1d0e'
  on-tertiary-fixed-variant: '#474836'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
  text-dim: '#A0A090'
  gold-shimmer: rgba(212, 175, 55, 0.15)
typography:
  quran-display:
    fontFamily: Noto Serif
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 72px
  quran-display-mobile:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 56px
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  translation-text:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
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
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 20px
  margin-mobile: 16px
  margin-desktop: 120px
---

## Brand & Style

The design system is a premium, dark-mode evolution centered on **Spiritual Minimalism**. It transitions from the soft "parchment" feel of the original to a deep, nocturnal atmosphere that evokes the serenity of late-night prayer (*Tahajjud*). The emotional goal is to create a "sanctuary in the palm of the hand"—a space that feels expensive, sacred, and profoundly calm.

The aesthetic leans into **Corporate / Modern** precision blended with **Minimalism**. It uses wide margins and significant negative space to honor the weight of the Quranic text. The "Premium" feel is achieved through the contrast between the deep charcoal surfaces and the "illumination" provided by the emerald and gold accents, mimicking the look of traditional gold-leafed manuscripts viewed under soft light.

## Colors

The palette is anchored in a high-contrast, accessibility-first dark mode.

- **Primary (Emerald Green):** #006432 is utilized for primary actions and active navigation. On dark backgrounds, this emerald tone provides a vibrant yet grounded focal point.
- **Secondary (Rich Gold):** #D4AF37 acts as the "light" within the interface. It is reserved for active states, Tajweed markers, and achievement iconography, providing a spiritual "glow."
- **Typography (Cream):** #F5F5DC is the primary text color. This off-white/cream is chosen specifically to reduce the harshness of pure white text on black backgrounds, significantly improving the comfort of long-form Quranic reading.
- **Surfaces:** The base is #121212. Container hierarchy is built using slightly lighter charcoal and deep grey tones (#1E1E1E and #2A2A2A) to create a sense of physical layering without needing heavy borders.

## Typography

Typography is treated as a sacred element. The system uses **Noto Serif** for Arabic and primary headers to maintain a traditional, authoritative feel, and **Plus Jakarta Sans** for UI elements to provide modern clarity.

- **Legibility:** Quranic text requires generous line heights (1.8x) to prevent diacritics from overlapping.
- **Hierarchy:** Translations use the `translation-text` style, which is intentionally smaller and rendered in a dimmed cream/grey (#A0A090) to ensure the original Arabic remains the visual priority.
- **Contrast:** High contrast is maintained for all reading levels, exceeding WCAG AAA standards for the primary scriptural text.

## Layout & Spacing

The system uses a **Fixed Grid** for reading and a **Fluid Grid** for dashboards.

- **The Reading Column:** On desktop, the central text column is constrained to a maximum width of 720px. This encourages "deep focus" and prevents the eye from traveling too far horizontally, which is critical for scriptural study.
- **Margins:** Generous "safe margins" (48px+) are used in reading views to isolate the text from UI controls.
- **Breakpoints:**
  - **Mobile (<600px):** Single column, 16px side margins.
  - **Tablet (600px - 1024px):** 12-column grid, 40px margins.
  - **Desktop (>1024px):** Fixed reading column or 12-column dashboard with 120px margins.

## Elevation & Depth

Hierarchy in this dark-themed system is conveyed through **Tonal Layers** and **Subtle Glows**.

- **Surface Tiering:** The background is the lowest level. Content cards sit on `surface-container` (#1E1E1E). Interactive or hovered elements lift to `surface-container-high` (#2A2A2A).
- **Illumination:** Instead of traditional drop shadows, active elements (like the current Ayah) use a very soft, inner-glow or a faint secondary-tinted outer blur (Gold, 10% opacity) to suggest the element is radiating light.
- **Dividers:** Horizontal rules are replaced with 1px lines using the `surface-container-high` color, or when a "premium" break is needed, a 0.5px line in Gold at 20% opacity.

## Shapes

The shape language is **Rounded**, softening the "hard" feel of the dark charcoal palette.

- **Standard Elements:** Buttons, cards, and input fields use a 0.5rem (8px) radius.
- **Hero Modules:** Prayer time displays and featured Surah cards use `rounded-xl` (1.5rem) to differentiate them from standard list items.
- **Softness:** The rounded corners are essential to the "Serenity" narrative, avoiding the aggressive sharp corners often found in technical dark modes.

## Components

- **Buttons:** 
  - **Primary:** Solid Emerald Green (#006432) with high-contrast text.
  - **Secondary:** Ghost style with a Gold (#D4AF37) border and Gold text.
- **Ayah Cards:** Borderless containers using a slightly lighter grey background than the main surface. In "Reading Mode," the active Ayah is indicated by a subtle Gold vertical bar on the leading edge.
- **Mihrab Card:** A signature component for "Daily Reminders" featuring a subtle arch silhouette at the top, rendered with a faint Gold stroke.
- **Input Fields:** Minimalist dark inputs with a `surface-container` background and a Gold bottom border that glows when focused.
- **Chips/Markers:** Used for Surah categories or Juz markers. These use `primary-color` at 15% opacity with a solid green border and text for a "glass" effect on the dark background.
- **Progress Rings:** For memorization tracking, these use Gold for the progress stroke to symbolize "enlightenment" or completion.