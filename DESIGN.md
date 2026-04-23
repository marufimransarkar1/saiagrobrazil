---
name: Agro-Industrial Excellence
colors:
  surface: '#f8fce4'
  surface-dim: '#d9dcc6'
  surface-bright: '#f8fce4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f6df'
  surface-container: '#edf0d9'
  surface-container-high: '#e7ead4'
  surface-container-highest: '#e1e5ce'
  on-surface: '#191d0f'
  on-surface-variant: '#404940'
  inverse-surface: '#2e3223'
  inverse-on-surface: '#eff3dc'
  outline: '#707a6f'
  outline-variant: '#c0c9bd'
  surface-tint: '#256b3a'
  primary: '#004b21'
  on-primary: '#ffffff'
  primary-container: '#1c6434'
  on-primary-container: '#96dea2'
  inverse-primary: '#8fd79b'
  secondary: '#765749'
  on-secondary: '#ffffff'
  secondary-container: '#fed4c2'
  on-secondary-container: '#795a4c'
  tertiary: '#563b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#735100'
  on-tertiary-container: '#ffc454'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#aaf4b5'
  primary-fixed-dim: '#8fd79b'
  on-primary-fixed: '#00210b'
  on-primary-fixed-variant: '#005225'
  secondary-fixed: '#ffdbcc'
  secondary-fixed-dim: '#e6bead'
  on-secondary-fixed: '#2c160b'
  on-secondary-fixed-variant: '#5c4033'
  tertiary-fixed: '#ffdea8'
  tertiary-fixed-dim: '#f7bd4e'
  on-tertiary-fixed: '#271900'
  on-tertiary-fixed-variant: '#5e4200'
  background: '#f8fce4'
  on-background: '#191d0f'
  surface-variant: '#e1e5ce'
typography:
  display-xl:
    fontFamily: Newsreader
    fontSize: 60px
    fontWeight: '600'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Newsreader
    fontSize: 48px
    fontWeight: '500'
    lineHeight: 56px
  headline-md:
    fontFamily: Newsreader
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
  title-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
  section-gap: 120px
---

## Brand & Style

This design system is built to reflect the reliability, heritage, and modern efficiency of a premier commodity trading firm. The aesthetic balances the earthy, grounded nature of agriculture with the sophisticated, high-stakes world of global export. 

The design style is **Corporate / Modern** with a focus on high-fidelity photographic content and structured information hierarchy. It emphasizes precision through generous whitespace and a rhythmic grid, ensuring that the scale of the operation is conveyed through a sense of openness and professional clarity. 

Key attributes include:
- **Trustworthy:** Conveyed through a traditional serif headline and stable layouts.
- **Organic yet Industrial:** Merging natural colors with sharp, technical UI execution.
- **Sophisticated:** Utilizing subtle tonal layers and refined typography to move beyond typical "farm-style" aesthetics into "agribusiness" leadership.

## Colors

The palette is rooted in the Brazilian landscape, using deep forest greens and rich soil browns to establish immediate industry authority.

- **Primary Green (#1C6434):** Represents growth, sustainability, and the Brazilian agricultural heartland. Used for primary navigation, headings, and core brand elements.
- **Soil Brown (#5C4033):** A secondary anchor that adds earthiness and stability. Used for accents and grounding UI elements like footers or specific iconography.
- **Golden Yellow (#E8B042):** Reserved exclusively for Calls to Action (CTAs) and critical focus points, echoing the color of harvested grains and sunlight.
- **Neutral Deep Olive (#2A2E1F):** Used for body text and subtle UI borders to maintain warmth without the harshness of pure black.
- **Off-White (#F9F9F6):** A soft, eye-friendly canvas that differentiates the brand from standard "sterile" white corporate sites.

## Typography

This design system employs a pairing of a traditional serif and a modern sans-serif to bridge the gap between heritage and innovation.

- **Headlines (Newsreader):** This font provides an authoritative, literary feel. It should be used for all major section headers and hero statements to evoke a sense of established trust and history.
- **Body & UI (Be Vietnam Pro):** Chosen for its contemporary warmth and excellent readability. It handles technical data and trade specifications with clarity while feeling more approachable than a standard corporate sans-serif.
- **Hierarchy:** Use tight tracking on large display headers and increased tracking on small uppercase labels for better legibility in technical contexts.

## Layout & Spacing

The layout utilizes a **fixed grid** approach for desktop to maintain a premium, editorial feel, while transitioning to a fluid model for tablet and mobile devices.

- **Grid:** A 12-column grid system is used for structured data, trade tables, and service cards. Gutters are kept wide (24px) to ensure breathing room between technical details.
- **Rhythm:** An 8px baseline grid governs all spacing. Section gaps are intentionally large (120px on desktop) to allow the high-quality macro photography to stand out as a primary design element.
- **Alignment:** Content should predominantly be left-aligned to mimic the structure of professional trading documents and reports, ensuring speed of information processing.

## Elevation & Depth

Visual hierarchy is established primarily through **Tonal Layers** rather than heavy shadows.

- **Surfaces:** Use subtle shifts in background color (e.g., using #FFF9E8 for highlighted containers) to create depth without disrupting the "flat" professional aesthetic.
- **Low-Contrast Outlines:** Cards and input fields should use 1px borders in a semi-transparent neutral shade (#2A2E1F at 10% opacity) rather than drop shadows.
- **Selective Depth:** High-elevation shadows are reserved only for "floating" elements like the sticky header or dropdown menus. These shadows should be extremely diffused and slightly tinted with the primary green to feel natural and integrated.

## Shapes

The shape language is **Soft (0.25rem base)**, striking a balance between the precision of global trade and the organic nature of agriculture.

- **Standard Radius:** 4px for buttons, input fields, and small UI components to provide a modern, "refined" edge.
- **Large Radius:** 8px (rounded-lg) for content cards and image containers to soften the overall presentation of high-density data.
- **Icons:** Should use a consistent 2px stroke weight with slightly rounded terminals to match the typography.

## Components

### Buttons
- **Primary:** Solid #E8B042 (Golden Yellow) with dark neutral text. High contrast is essential to guide users toward "Contact" and "Get a Quote."
- **Secondary:** Outlined in #1C6434 with a subtle hover state that fills the background with a 5% opacity green tint.

### Navigation (Sticky Header)
- The header must remain fixed to provide constant access to "Commodities," "Logistics," and "Sustainability." 
- It uses a blurred background (backdrop-filter) to maintain legibility over the high-quality macro photography during scrolling.

### Cards
- Used for commodity listings (Soybeans, Corn, Sugar). 
- Features a top-aligned macro image followed by a structured grid of specifications (origin, moisture content, shipping terms) in **label-sm** typography.

### Input Fields & Forms
- Focus on "Trustworthy Form Elements": large tap targets, clear validation states using the brand green for success, and no-nonsense labeling. 
- Fields use the soft-white background and a 1px border.

### Progress & Status
- Custom icons for the supply chain (Field -> Processing -> Port -> Export) to visually represent the company's vertically integrated process.