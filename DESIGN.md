  ---
name: Indigo Graphite
colors:
  surface: '#161616'
  surface-dim: '#121414'
  surface-bright: '#38393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c7c4d8'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#918fa1'
  outline-variant: '#464555'
  surface-tint: '#c4c0ff'
  primary: '#c4c0ff'
  on-primary: '#2000a4'
  primary-container: '#8781ff'
  on-primary-container: '#1b0091'
  inverse-primary: '#4f44e2'
  secondary: '#ffa9fb'
  on-secondary: '#59015f'
  secondary-container: '#742278'
  on-secondary-container: '#f294f0'
  tertiary: '#c9c6c5'
  on-tertiary: '#313030'
  tertiary-container: '#929090'
  on-tertiary-container: '#2a2a29'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e3dfff'
  primary-fixed-dim: '#c4c0ff'
  on-primary-fixed: '#100069'
  on-primary-fixed-variant: '#3622ca'
  secondary-fixed: '#ffd6f9'
  secondary-fixed-dim: '#ffa9fb'
  on-secondary-fixed: '#37003b'
  on-secondary-fixed-variant: '#742278'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c9c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474646'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
  border-subtle: '#2a2a2a'
  text-muted: '#888888'
  glass-bg: rgba(13, 13, 13, 0.85)
  accent-tint: rgba(108, 99, 255, 0.12)
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '700'
    lineHeight: '1.4'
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
  code-sm:
    fontFamily: JetBrains Mono
    fontSize: 13.5px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  section-padding: 6rem
  container-max: 1200px
  gutter: 1.5rem
  margin-page: 6%
  stack-sm: 0.5rem
  stack-md: 1.5rem
  stack-lg: 4rem
---

## Brand & Style

This design system is engineered for the high-end developer persona, blending technical precision with a sophisticated editorial edge. The brand personality is authoritative yet innovative—think "architectural code."

The aesthetic follows a **Modern / Glassmorphic** direction. It utilizes deep, ink-like surfaces contrasted against vibrant, neon-inflected accents (Electric Indigo and Soft Magenta). The interface should feel spacious and premium, using generous whitespace and subtle translucency to prevent the dark theme from feeling heavy or cramped. Key visual identifiers include monospace technical labels, glowing gradients, and ultra-sharp typography.

## Colors

The palette is anchored by a "True Dark" foundation. Deep charcoal (`#0d0d0d`) serves as the primary canvas, while a slightly elevated surface color (`#161616`) provides container depth. 

**Primary & Secondary:** Electric Indigo is the functional primary color, used for critical actions and brand markers. Soft Magenta is reserved for decorative highlights, specifically in gradients.

**Functional Application:** 
- Use the `accent-tint` for low-impact backgrounds like chips or tags.
- Use `border-subtle` for all structural divisions.
- Gradients should strictly transition from Primary to Secondary at a 90-degree angle to maintain the "digital glow" effect.

## Typography

The system uses **Inter** for all primary communication to ensure a clean, neutral, and highly legible experience. To reinforce the developer narrative, **JetBrains Mono** (or a similar technical sans) is used for metadata, labels, and small snippets of code.

**Key Rules:**
- **Headlines:** Use tight letter-spacing on large displays to create a high-impact, "poster" look.
- **Section Labels:** Always use `label-mono` in uppercase, often prefixed with double slashes (e.g., `// EXPERIENCE`) to mimic code comments.
- **Hierarchies:** Prefer font-weight shifts over color shifts to maintain the high-contrast aesthetic. Use `text-muted` only for non-essential secondary information.

## Layout & Spacing

The design system utilizes a **Fluid Grid** model centered within a max-width container for desktop, transitioning to a full-bleed layout with safe-area margins on mobile.

**Rhythm:**
- Use a base-8 spacing scale for internal component padding.
- **Sectioning:** Large vertical gaps (`stack-lg`) between major content blocks are essential to maintain the premium, spacious feel.
- **Grids:** Use a 12-column grid for desktop. Project galleries should typically span 6 columns (2-up) or 4 columns (3-up).
- **Responsive:** On mobile, collapse horizontal gaps to `1rem` and reduce section padding to `4rem` to ensure content density remains appropriate for smaller screens.

## Elevation & Depth

Depth in this system is achieved through **Tonal Layers** and **Glassmorphism** rather than traditional shadows.

1.  **Base Layer:** The deepest background (`#0d0d0d`).
2.  **Surface Layer:** Cards and secondary sections use `#161616` to appear physically closer to the user.
3.  **Floating Layer:** Navigation bars and modal overlays use `glass-bg` with a `12px` backdrop blur and a `1px` border of `border-subtle` to simulate frosted glass.
4.  **Interaction Depth:** Instead of shadows, use `translateY(-4px)` on hover to indicate interactivity. This maintains the "flat-but-spatial" feel of modern technical interfaces.

## Shapes

The shape language balances approachability with structural rigidity. 

- **Standard Containers:** Use `8px` (`0.5rem`) for cards, buttons, and image wrappers.
- **Pill Shapes:** Use `999px` for status badges, tags, and progress bar tracks to create a distinct visual contrast against the rectangular grid.
- **Borders:** All borders must be a crisp `1px`. Avoid thick borders except for decorative dividers, which should be `3px` tall with a small radius.

## Components

**Buttons:**
- **Primary:** Solid `primary_color_hex` with white text. `8px` radius. Subtle scale up on hover.
- **Ghost:** `1px` border of `border-subtle`, transitioning to `primary_color_hex` border on hover.

**Cards:**
- Background: `surface`. Border: `1px solid border-subtle`.
- Internal padding: `1.8rem`. 
- Cards should have no shadow but should lift on hover (`translateY`).

**Input Fields:**
- Background: `tertiary_color_hex`. 
- Border: `1px solid border-subtle`. 
- Focus state: Border changes to `primary_color_hex` with a soft glow effect.

**Chips & Tags:**
- Use the technical `label-mono` font.
- Background: `accent-tint`.
- Border: `1px solid rgba(108, 99, 255, 0.3)`.

**Progress Bars:**
- Track: Deep charcoal with a `999px` radius.
- Fill: Linear gradient from `primary_color_hex` to `secondary_color_hex`.

**Navigation:**
- Fixed to top. 
- Background: `glass-bg`.
- Border-bottom: `1px solid border-subtle`.