# Tap-Water-Calculator-website
A web-based plastic footprint calculator to measure and reduce individual plastic waste.

**Key Design Features**

**Responsive Layout**: Reconfigured the mobile vertical layout into a multi-column grid structure optimized for desktop viewports. Expanded the horizontal display for the 'Water Consumption' and 'Resource & Waste' sections to significantly enhance readability.

**Eco-Score Sidebar**: Permanently anchored the key performance indicators (KPIs)—including the Eco-Score, carbon emissions, and tree count equivalents—onto the right dashboard panel. This allows users to seamlessly track calculations in real time as they input data.

**Visual Identity**: Applied the vibrant green color palette and soft card-style components from the 'Eco-Logical Modernist' design system, maintaining a clean and contemporary brand image.

**Seamless Logic Integration**: Preserved all existing ID systems from main.js without modification, ensuring that the calculation engine functions flawlessly within the desktop environment.

---
#Prompt

name: Eco-Logical Modernist
colors:
  surface: '#fbf9f9'
  surface-dim: '#dbdad9'
  surface-bright: '#fbf9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e4e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#3d4a38'
  inverse-surface: '#303031'
  inverse-on-surface: '#f2f0f0'
  outline: '#6d7b66'
  outline-variant: '#bccbb2'
  surface-tint: '#0c6e00'
  primary: '#0c6e00'
  on-primary: '#ffffff'
  primary-container: '#4be133'
  on-primary-container: '#095f00'
  inverse-primary: '#4de335'
  secondary: '#376a2d'
  on-secondary: '#ffffff'
  secondary-container: '#b7f2a6'
  on-secondary-container: '#3d7033'
  tertiary: '#536253'
  on-tertiary: '#ffffff'
  tertiary-container: '#b9c9b6'
  on-tertiary-container: '#465546'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#78ff5d'
  primary-fixed-dim: '#4de335'
  on-primary-fixed: '#012200'
  on-primary-fixed-variant: '#075300'
  secondary-fixed: '#b7f2a6'
  secondary-fixed-dim: '#9cd58c'
  on-secondary-fixed: '#002200'
  on-secondary-fixed-variant: '#1e5118'
  tertiary-fixed: '#d6e7d4'
  tertiary-fixed-dim: '#bacbb8'
  on-tertiary-fixed: '#111f13'
  on-tertiary-fixed-variant: '#3c4a3c'
  background: '#fbf9f9'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e2'
typography:
  headline-lg:
    fontFamily: IBM Plex Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: IBM Plex Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: IBM Plex Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: IBM Plex Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: IBM Plex Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
  data-display:
    fontFamily: IBM Plex Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 16px
  margin-mobile: 20px
  margin-desktop: 48px
  container-max: 1200px
---

## Brand & Style

The brand personality is **nurturing, transparent, and intellectually empowering**. It bridges the gap between complex resource data and tangible environmental impact, transforming raw metrics into a story of personal stewardship. The target audience includes eco-conscious individuals, students, and urban gardeners who value clarity and actionable insights.

The design style is a blend of **Minimalism** and **Glassmorphism**. It utilizes heavy whitespace to create a "breathable" atmosphere reminiscent of a clean, well-lit greenhouse. Translucent layers are used to establish hierarchy without cluttering the screen, while vibrant organic accents provide a sense of life and growth. The interface feels like a sophisticated digital laboratory that is accessible and warm.

## Colors

The palette is centered around **Leaf Vibrant (#4BE133)**, a high-energy green that symbolizes growth and vitality. This is balanced by **Carbon Slate (#333333)** for high-contrast typography and **Mist Gray (#F5F7F5)** for soft background surfaces.

- **Primary:** Use for main actions, active states, and positive environmental trends.
- **Secondary:** A deep forest green (#1A4D14) used for emphasis or dense data points.
- **Tertiary:** A very soft mint (#E8F9E5) used for large background containers or subtle highlighting.
- **Water Azure:** Reserved specifically for water-usage metrics and "L" (Liter) units to provide immediate semantic recognition.
- **Functional Grays:** Use varying opacities of Carbon Slate for secondary labels and metadata.

## Typography

The typography system prioritizes legibility and a sophisticated, engineered aesthetic. **IBM Plex Sans** is used for headlines, body copy, and data visualizations to provide a clean, technical structure that feels both authoritative and modern. **Be Vietnam Pro** handles labels and categorical headers, offering a warm and approachable feel that remains legible at small sizes.

Large data displays (e.g., "150 L" or "12 Trees") should use the `data-display` style with IBM Plex Sans to act as visual anchors. Use `label-caps` for categorical headers or unit descriptors to create a clear architectural hierarchy.

## Layout & Spacing

The layout follows a **Fluid Grid** model with high internal padding to maintain the eco-friendly "airy" feel. 
- **Mobile:** 4-column grid with 20px side margins. Cards usually span the full width.
- **Tablet:** 8-column grid with 32px side margins.
- **Desktop:** 12-column grid with a maximum content width of 1200px.

Spacing is based on an 8px base unit. Components should use generous padding (minimum 24px for cards) to prevent data density from feeling overwhelming. Use vertical rhythm to separate the "Input" sections from the "Impact" results, ensuring the user's journey flows naturally from top to bottom.

## Elevation & Depth

This design system uses **Tonal Layers** combined with **Ambient Shadows** to create a soft, tactile depth. 

- **Level 0 (Base):** Mist Gray (#F5F7F5) background.
- **Level 1 (Cards):** Pure white surfaces with a very soft, diffused shadow (Blur: 20px, Y: 4px, Color: #333333 at 5% opacity).
- **Level 2 (Interactive/Floating):** Use a slightly more pronounced shadow and a 1px inner border in a lighter green or white to simulate a "glass" edge.

Glassmorphism effects should be applied to overlay panels or sticky headers using a `backdrop-filter: blur(12px)` and a semi-transparent white background (60% opacity) to maintain context of the content underneath.

## Shapes

The shape language is consistently **Rounded**, reflecting the organic nature of the product. 
- Standard components (Buttons, Inputs) use a **0.5rem (8px)** radius.
- Feature cards and large containers use a **1rem (16px)** radius.
- "Impact Badges" and status chips use a fully circular (Pill) shape to distinguish them from actionable elements.

Avoid sharp corners entirely to maintain the approachable, "Smart Farm" aesthetic.

## Components

### Buttons & Inputs
- **Primary Button:** Leaf Vibrant background with white text. High-contrast rounded-lg shape. Use a subtle lift shadow on hover.
- **Input Fields:** Soft gray background (#F0F2F0) with a 1px border that turns Leaf Vibrant on focus. Labels should sit clearly above the input.
- **Steppers:** For water usage frequency, use large, tactile "+" and "-" buttons to encourage interaction.

### Cards & Metrics
- **Resource Card:** Features a white background with a subtle shadow. Include a specific icon slot (e.g., water drop or tree) in the top right.
- **Impact Meter:** A horizontal progress bar using a gradient from light green to Leaf Vibrant to show progress toward eco-goals.

### Icons
Use **line-style icons** with a consistent 2px stroke width. Icons for environmental metrics (water drops, trees, carbon footprints) should use their respective semantic colors (Water Azure, Leaf Vibrant, Carbon Slate) to assist in quick data categorization.

### Feedback
- **Empty States:** When "0" is calculated, show a friendly illustration of a seedling with the text "숫자를 입력하세요." (Please enter a number).
- **Impact Summary:** Use a "Tree Badge" that scales in size or quantity based on the `sum3` calculation logic, turning abstract numbers into a visual forest.
