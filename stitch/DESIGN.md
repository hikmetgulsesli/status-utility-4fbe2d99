---
name: Precision Status System
colors:
  surface: '#f9f9ff'
  surface-dim: '#cadaff'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f3ff'
  surface-container: '#e8edff'
  surface-container-high: '#e0e8ff'
  surface-container-highest: '#d7e2ff'
  on-surface: '#041b3c'
  on-surface-variant: '#434654'
  inverse-surface: '#1d3052'
  inverse-on-surface: '#edf0ff'
  outline: '#737685'
  outline-variant: '#c3c6d6'
  surface-tint: '#0c56d0'
  primary: '#003d9b'
  on-primary: '#ffffff'
  primary-container: '#0052cc'
  on-primary-container: '#c4d2ff'
  inverse-primary: '#b2c5ff'
  secondary: '#535f73'
  on-secondary: '#ffffff'
  secondary-container: '#d4e0f8'
  on-secondary-container: '#576377'
  tertiary: '#004b59'
  on-tertiary: '#ffffff'
  tertiary-container: '#006477'
  on-tertiary-container: '#76e2ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2ff'
  primary-fixed-dim: '#b2c5ff'
  on-primary-fixed: '#001848'
  on-primary-fixed-variant: '#0040a2'
  secondary-fixed: '#d7e3fb'
  secondary-fixed-dim: '#bbc7de'
  on-secondary-fixed: '#101c2d'
  on-secondary-fixed-variant: '#3b475b'
  tertiary-fixed: '#afecff'
  tertiary-fixed-dim: '#48d7f9'
  on-tertiary-fixed: '#001f27'
  on-tertiary-fixed-variant: '#004e5d'
  background: '#f9f9ff'
  on-background: '#041b3c'
  surface-variant: '#d7e2ff'
typography:
  display:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 10px
    fontWeight: '500'
    lineHeight: 12px
    letterSpacing: 0.05em
  display-mobile:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  container-max: 1440px
  gutter: 20px
  margin-desktop: 32px
  margin-mobile: 16px
---

## Brand & Style

The design system is engineered for high-utility desktop environments where clarity, reliability, and stability are paramount. The brand personality is professional, systematic, and unobtrusive, acting as a silent partner in the user's workflow. 

The aesthetic style is **Corporate / Modern** with a focus on **Minimalism**. It prioritizes information density without sacrificing legibility. Every pixel serves a functional purpose, utilizing heavy whitespace to separate data clusters and a disciplined color application to highlight critical system states. The emotional response should be one of "controlled oversight"—the user should feel that the information is accurate, the system is stable, and the controls are robust.

## Colors

The palette is built on a foundation of "Stability Blues" and "Functional Grays." 

*   **Primary (#0052CC):** A deep, reliable blue used for primary actions, active navigation states, and focused interactions.
*   **Secondary (#6B778C):** A muted slate gray used for secondary metadata, icons, and non-critical UI elements.
*   **Tertiary (#00B8D9):** A bright cyan used sparingly for informational callouts or "Running" status indicators.
*   **Neutral (#172B4D):** A very dark navy-gray used for primary text and high-contrast surfaces to ensure maximum readability.

Status-specific semantic colors must be used for indicators:
*   **Success:** #36B37E (Green)
*   **Warning:** #FFAB00 (Amber)
*   **Critical:** #BF2600 (Red)

## Typography

This design system utilizes a tiered typographic approach to balance modern aesthetics with technical precision.

*   **Manrope (Headlines):** Provides a clean, modern, and professional look for structural headings and dashboard titles.
*   **Inter (Body):** Selected for its exceptional legibility in data-heavy environments and its systematic, neutral feel.
*   **JetBrains Mono (Labels/Status):** Used for technical data, timestamps, status badges, and system logs to provide a distinct "utility" feel and ensure character alignment in tables.

All sizes follow a strict 4px baseline grid to maintain vertical rhythm.

## Layout & Spacing

The layout follows a **Fixed Grid** model for desktop to ensure dashboard widgets and status monitors remain in predictable locations. 

*   **Desktop (1024px+):** 12-column grid, 20px gutters, 32px side margins. Max-width of 1440px.
*   **Tablet (768px - 1023px):** 8-column grid, 16px gutters, 24px side margins. 
*   **Mobile (<767px):** 4-column grid, 12px gutters, 16px side margins. Content typically reflows into a single column.

The spacing system is strictly linear (4, 8, 16, 24, 32, 48, 64). Use `md (16px)` for standard component internal padding and `lg (24px)` for section spacing.

## Elevation & Depth

To maintain a "utility" feel, the system uses **Tonal Layers** and **Low-contrast Outlines** rather than aggressive shadows. This prevents the UI from feeling cluttered or heavy.

1.  **Level 0 (Background):** #F4F5F7 (Light Gray). The canvas.
2.  **Level 1 (Cards/Widgets):** #FFFFFF. Pure white with a 1px solid border (#DFE1E6). No shadow.
3.  **Level 2 (Dropdowns/Modals):** #FFFFFF with a subtle, diffused ambient shadow: `0 4px 12px rgba(9, 30, 66, 0.15)`.
4.  **Active State:** Elements being dragged or interacted with use a 2px Primary Blue border.

## Shapes

The shape language is **Soft** (0.25rem / 4px). This subtle rounding takes the edge off the industrial aesthetic while remaining structured and professional. 

*   **Standard Components:** 4px (Buttons, Inputs, Cards).
*   **Large Components:** 8px (Modals, Large Containers).
*   **Full Rounding:** Used exclusively for status "pills" or tags to differentiate them from interactive buttons.

## Components

### Buttons
*   **Primary:** Solid Primary Blue (#0052CC) with white text. 4px radius.
*   **Secondary:** Ghost style with 1px border (#DFE1E6) and Secondary color text.
*   **Subtle:** No border, transparent background, used for low-priority actions in toolbars.

### Status Indicators (Chips)
*   Must use `label-sm` (JetBrains Mono).
*   Backgrounds should be high-transparency (15% opacity) versions of the semantic colors, with a solid 1px border of the same color for high definition.

### Input Fields
*   1px border (#DFE1E6). On focus, border becomes 2px Primary Blue. 
*   Placeholders use Secondary Gray.

### Cards & Data Tables
*   Cards use Level 1 elevation (white background, thin border).
*   Tables utilize alternating row stripes (#F4F5F7) and sticky headers with `label-md` for column titles.

### Control Layout (Desktop)
*   Utilize a "Utility Bar" at the top of cards for secondary actions (Refresh, Settings, Filter), keeping the main area clear for data visualization.