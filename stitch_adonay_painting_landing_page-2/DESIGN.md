---
name: Adonay Painting Professional System
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#44474f'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#747780'
  outline-variant: '#c4c6d0'
  surface-tint: '#425e91'
  primary: '#002452'
  on-primary: '#ffffff'
  primary-container: '#1b3a6b'
  on-primary-container: '#89a5dd'
  inverse-primary: '#acc7ff'
  secondary: '#755b00'
  on-secondary: '#ffffff'
  secondary-container: '#fed977'
  on-secondary-container: '#785d00'
  tertiary: '#232526'
  on-tertiary: '#ffffff'
  tertiary-container: '#383b3c'
  on-tertiary-container: '#a3a5a6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#acc7ff'
  on-primary-fixed: '#001a40'
  on-primary-fixed-variant: '#294678'
  secondary-fixed: '#ffe08f'
  secondary-fixed-dim: '#e6c364'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#584400'
  tertiary-fixed: '#e1e3e4'
  tertiary-fixed-dim: '#c5c7c8'
  on-tertiary-fixed: '#191c1d'
  on-tertiary-fixed-variant: '#454748'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md-mobile:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  title-sm:
    fontFamily: Montserrat
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.5'
    letterSpacing: 0.01em
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  section-padding-desktop: 80px
  section-padding-mobile: 48px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

This design system is built upon the principles of **Modern Minimalism** infused with **High-End Corporate** sensibilities. It is designed to position the brand as a premium service provider in the residential and commercial painting sector, evoking a sense of heritage, meticulousness, and architectural precision.

The visual narrative centers on "The Master’s Touch"—a balance between the structural stability of the navy and the refined excellence of champagne gold. The interface prioritizes clarity and breathing room (whitespace) to reflect the cleanliness and order of a professional painting job. To ensure a modern digital experience, the system employs soft entrance animations (fade-in-up transitions) and micro-interactions that feel deliberate and smooth rather than fast and aggressive.

## Colors

The palette is anchored by **Deep Navy Blue**, representing authority and trust. This is used for primary backgrounds, headers, and key UI surfaces. **Champagne Gold** serves as the exclusive accent color, reserved for high-priority calls to action, iconography, and subtle decorative strokes to signify premium quality.

The background strategy utilizes **Clean White** for core content areas to maximize legibility, while **Soft Light Grays** (#F8F9FA and #E9ECEF) provide subtle section layering. This "tonal layering" prevents the interface from feeling flat while maintaining a bright, open atmosphere.

## Typography

The typographic hierarchy utilizes a high-contrast pairing to distinguish between "The Brand Voice" and "The Information."

- **Playfair Display** is used for headlines to convey luxury and timelessness. It should be set with slightly tighter letter-spacing for large display sizes.
- **Montserrat** provides a clean, geometric counterpoint for body copy and UI labels. Its high x-height ensures excellent readability across service descriptions and technical specifications.
- **Label Caps** are used for overlines (small text above headers) to categorize content types, providing an editorial feel.

## Layout & Spacing

The system follows a **Fixed Grid** approach for desktop environments, centered with a maximum width of 1280px to maintain control over line lengths and visual balance. 

A 12-column structure is used for desktop, collapsing to 4 columns on mobile. Generous vertical spacing (80px+) between sections is mandatory to evoke a "Gallery" or "Showroom" feel. Elements should utilize a consistent 8px-based spacing scale for internal component padding to maintain mathematical harmony.

## Elevation & Depth

Depth in this design system is achieved through **Ambient Shadows** and **Tonal Layering** rather than heavy borders.

1.  **Level 0 (Base):** Clean White or soft gray background.
2.  **Level 1 (Cards):** White surfaces with a very soft, diffused shadow (Blur: 20px, Y: 4px, Color: Deep Navy at 5% opacity).
3.  **Level 2 (Interaction):** When hovering over cards or buttons, the shadow intensity increases slightly (10% opacity) and the element translates upwards by 4px.
4.  **Floating Elements:** Used for primary navigation bars, utilizing a backdrop-filter (blur) when scrolling over content to maintain a sophisticated "glass" interaction.

## Shapes

The shape language is **Soft (0.25rem)**. This subtle rounding takes the edge off industrial sharp corners while maintaining the structured, architectural feel required for a commercial contractor. 

- **Standard Buttons & Inputs:** 4px (0.25rem) border radius.
- **Service Cards:** 8px (0.5rem) border radius to distinguish larger content blocks.
- **Icon Containers:** Circular or 4px rounded squares depending on context.

## Components

### Buttons
- **Primary:** Champagne Gold background with White or Deep Navy text. Use a slight gold-to-dark-gold gradient (subtle) for a metallic feel.
- **Secondary:** Deep Navy background with White text for high-contrast "Call Now" actions.
- **Outline:** Transparent background with a 1px Navy or Gold border for low-tier actions.

### Input Fields
- Use a light gray background with a bottom-only 2px border that turns Gold on focus. This mimics architectural drafting styles.

### Cards
- Service cards should feature a high-quality image with a "bleed" at the top, a 1px soft gray border, and the Playfair Display font for the title.

### Icons
- Line-art icons with a consistent 1.5px stroke weight. Use Champagne Gold for the icon color to act as a visual anchor.

### Specialized Components
- **Before/After Slider:** A custom component with a Gold vertical handle to showcase painting transformations.
- **Testimonial Blocks:** Large-scale Playfair Display italicized quotes with a Navy Blue left-accent border.