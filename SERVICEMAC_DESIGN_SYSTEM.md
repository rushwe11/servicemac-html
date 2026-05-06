# ServiceMac: Enterprise Design System Specification
**Version:** 2.2 — "Medusa Glass" Architecture
**Status:** Approved for Engineering Implementation
**Intended Audience:** Engineering, Design, and Product Leadership

---

## 1. Architectural Philosophy
The ServiceMac design language—code-named "Medusa Glass"—is built for high-density, B2B enterprise financial applications. It merges utilitarian, information-dense structural layouts with modern, subtle "glassmorphic" depth.

**Core Principles:**
1. **Utility Over Decoration:** Information legibility is paramount. Flourishes must not distract from data.
2. **Subtle Depth:** We do not use flat design, nor do we use heavy neomorphism. Depth is established through highly controlled blur (`backdrop-filter`), precise border opacities, and ambient background lighting.
3. **Progressive Disclosure:** Use Master-Detail pane architectures over traditional modals or full-page routing to retain user context during data exploration.

---

## 2. Materials & Elevation (The Glass Engine)

Our signature aesthetic relies on CSS-standard materials. These tokens should be implemented in your target framework (CSS Modules, Tailwind, Styled Components, etc.).

### Base Environment
The application body sits on a near-neutral solid base, with a single ambient mesh glow element positioned as a **corner accent** — not a full-viewport fill.

*   **Light Mode Body:** Solid `#F9FAFB` (cool near-white, not pure white).
*   **Dark Mode Body:** Solid `#0A0A0A`.
*   **Ambient Glow Element:** A `50vw × 50vw` absolutely/fixed positioned `div` placed at `top: -10%; right: -10%` (bleeding outside the viewport edge). It is **not** `inset: 0`. This makes the glow appear as a subtle corner bleed, not a tinted wash over the whole screen.
    *   **Light Mode Gradient:** `radial-gradient(circle, rgba(59,130,246,0.15) 0%, rgba(0,0,0,0) 70%)` with a `filter: blur(60px)`.
    *   **Dark Mode Gradient:** `radial-gradient(circle, rgba(99,102,241,0.05) 0%, rgba(0,0,0,0) 70%)` with a `filter: blur(60px)`.
    *   `pointer-events: none; z-index: -1`.

> **Critical:** Applying the gradient as a `body::before { inset: 0 }` pseudo-element fills the entire viewport and creates a visible blue tint in light mode. The glow must be a positioned corner element, not a full-canvas background.

### Surface Level 1: Sidebar & Global Navigation
Highly opaque to establish application boundaries.
*   **Light Mode:** 
    *   Background: `rgba(255, 255, 255, 0.8)`
    *   Backdrop Filter: `blur(24px)`
    *   Border: `1px solid rgba(0, 0, 0, 0.06)`
*   **Dark Mode:** 
    *   Background: `rgba(10, 10, 10, 0.7)`
    *   Backdrop Filter: `blur(24px)`
    *   Border: `1px solid rgba(255, 255, 255, 0.08)`

### Surface Level 2: Primary Content Cards (Medusa Glass)
Translucent, highly saturated surfaces used for lists and detail panes.
*   **Light Mode:**
    *   Background: `rgba(255, 255, 255, 0.6)`
    *   Backdrop Filter: `blur(24px) saturate(120%)`
    *   Border: `1px solid rgba(0, 0, 0, 0.06)`
    *   Shadow: `0 1px 3px rgba(0,0,0,0.02), 0 1px 2px rgba(0,0,0,0.01)`
*   **Dark Mode:**
    *   Background: `rgba(20, 20, 20, 0.55)`
    *   Backdrop Filter: `blur(32px) saturate(120%)`
    *   Border: `1px solid rgba(255, 255, 255, 0.08)`
    *   Shadow: `0 4px 12px rgba(0,0,0,0.2)`
    *   Inner Highlight: `inset 0 1px 0 rgba(255, 255, 255, 0.04)`

### Surface Level 3: Sub-Surfaces Within Cards
Elements nested *inside* a Level 2 card (data cells, KPI tiles, inner rows) must use a lighter, more opaque overlay to create depth within the glass layer — not the same card material repeated.

*   **Light Mode:** `background: rgba(255, 255, 255, 0.5)` with `border: 1px solid rgba(0,0,0,0.05)` and a minimal `box-shadow: 0 1px 2px rgba(0,0,0,0.04)`. No backdrop-filter needed on sub-surfaces.
*   **Dark Mode:** `background: #151515` (opaque near-black) or `rgba(0,0,0,0.2)` with `border: 1px solid rgba(255,255,255,0.05)`.

> **Rationale:** If inner cells use the same translucent glass as the card, the UI collapses into a single visual layer. Sub-surfaces must be more opaque than their parent card to read as physically distinct planes.

---

## 3. Topography & Layout Standards

Instead of modals, the application heavily relies on dynamic layout shifts.

*   **Border Radius Scale:**
    *   Outer Application/Panels: `12px` (e.g., `xl`)
    *   Inner Cards/Form Elements: `8px` (e.g., `lg`)
    *   Controls/Tags: `4px` or `6px` (e.g., `sm` to `md`)
*   **Master-Detail Split:** When an entity is selected from a list, the list container must organically shrink (e.g., to 35% viewport width) and the detail pane must animate in to occupy the remaining 65%. 
*   **Scrollbars:** Custom, unobtrusive. Width `4px`, thumb background `rgba(156, 163, 175, 0.4)` with a `4px` radius.

### 3.1 Sidebar Structure
The sidebar is a fixed `256px` wide column. Its internal layout uses **two hard-bordered zones** at the top and bottom, with the nav list flowing free in between:

1.  **Logo Zone:** Fixed height `64px` (`h-16`). Contains app wordmark + icon. Separated from nav list by a `border-bottom: 1px solid rgba(0,0,0,0.05)` (light) / `rgba(255,255,255,0.08)` (dark).
2.  **Nav List Zone:** `flex: 1`, `overflow-y: auto`, `padding: 24px 12px`. Contains a single section label (`10px`, `700`, uppercase, `0.05em` tracking) followed by nav items.
3.  **User Zone:** Fixed area at the bottom, separated by `border-top` matching the logo zone. Contains avatar + name + role in a single row.

Nav items are `rounded-lg` (`8px`), `padding: 10px 12px`, with icon (`16×16`) + label. **Active and hover states use ultra-low-opacity fills only** — no borders, no color change on icon:
*   **Hover:** `background: rgba(0,0,0,0.05)` (light) / `rgba(255,255,255,0.05)` (dark)
*   **Active:** `background: rgba(0,0,0,0.05)` (light) / `rgba(255,255,255,0.1)` (dark), `font-weight: 500`, text shifts to primary text color.

> **Do not** use a solid colored background, a border, or a blue fill for the active nav state. The treatment must be barely-visible.

### 3.2 Top Application Bar
A horizontal bar sits above the main workspace. It receives the same **Surface Level 1** glass treatment as the sidebar.

*   **Height:** contextual — no fixed pixel height enforced. Padding `16px` top and bottom.
*   **Border:** `border-bottom: 1px solid` using the same divider opacity as the sidebar border.
*   **Left side:** The module's display title (`24px / 600 / tracking-tight`) stacked above a subtitle line. The subtitle is always `12px monospace` and contains the module's system identifier and a live ISO timestamp (e.g. `SVC-LOAN-MGMT · As of 2026-05-05T09:41:00Z`). This grounds the user in the system context and gives the bar informational weight, not just chrome.
*   **Right side:** Contextual action buttons — at minimum a ghost **Export** button and a filled **Primary CTA** (e.g. "New Loan"). The theme toggle may also live here as a glass button with a label (not icon-only). All right-side buttons use `12px` font and `btn-sm` padding.

> **Rationale:** The top bar is not a decorative chrome strip — it doubles as the module header. Embedding the title + system identifier here eliminates redundant page headings below it and gives dense B2B users immediate orientation.

---

## 4. Typography Scale

**Primary Font:** `Inter`
We enforce a strict typographic hierarchy. Avoid using excessive font weights.

*   **Display / Module Title:** `24px` (`1.5rem`), `600` (Semi-bold), letter-spacing: `-0.025em` (`tracking-tight`). Do not use default or positive letter spacing on display text.
*   **Section Headers:** `20px` (`1.25rem`), `700` (Bold).
*   **Base UI Text:** `14px` (`0.875rem`), `400` or `500`.
*   **Metadata / Tags:** `10px` (`0.625rem`), `700` (Bold), `uppercase`, wide letter spacing (`0.05em`).
*   **Financial / Metric Values:** Must ALWAYS be set to `font-variant-numeric: tabular-nums` to prevent layout shifting during data updates.
*   **Identifiers / Logs:** `12px` (`0.75rem`), `font-family: monospace` (to separate system concepts from plain language).

---

## 5. Component Anatomy

### 5.1 Push Buttons
Buttons must look tactile without looking like legacy 3D buttons.

*   **Primary Action (Blue — both modes):**
    *   Background: `#2563EB` (Blue 600) in both light and dark modes. This is a deliberate brand anchor — the blue button is the single most saturated element in the UI and draws the eye to the primary action regardless of mode.
    *   Text: White, `600` weight, `12px` size.
    *   Shadow: `0 2px 8px rgba(0,0,0,0.08)` (Light) / `0 2px 12px rgba(37,99,235,0.2)` (Dark).
    *   Hover: `#3B82F6` (Blue 500), shadow scales up smoothly.

*   **Secondary / Utility Action (Glass):**
    *   Background: `rgba(255,255,255,0.6)` (Light) / `rgba(255,255,255,0.05)` (Dark).
    *   Border: `1px solid rgba(0,0,0,0.1)` (Light) / `1px solid rgba(255,255,255,0.1)` (Dark).
    *   Backdrop Filter: `blur(12px)`.

### 5.2 Status Dots (Semantic Triage)
Instead of full-width colored badges for simple statuses, use minimalist glowing dots alongside text.
*   **Size:** `8px` by `8px` (`w-2 h-2`), 100% border radius.
*   **Good / Clearance:** `#22C55E` (Green 500) with a `50%` opacity drop shadow for glow.
*   **Warning / In Review:** `#FBBF24` (Amber 400) with glow.
*   **Danger / At Risk:** `#EF4444` (Red 500) with glow.

### 5.3 Active List Items
When an item in the master list is selected:
*   Background shifts to opaque solid (White in light mode, `#222` in dark mode).
*   Add a subtle drop shadow to pop it off the list surface: `0 2px 8px rgba(0,0,0,0.08)`.

---

## 6. Motion & Interaction Specifications

Animations must feel mechanical and deliberate, not bouncy or toy-like.
*   **Global Transition Curve:** Easing `cubic-bezier(0.2, 0.8, 0.2, 1)`.
*   **Duration:** `200ms` for color/opacity changes, `400ms` for layout transformations (like expanding the detail pane).
*   **Entrance Animations:** Modules should fade in from `opacity: 0` while translating `10px` on the X-axis for a sliding effect. No scaling animations on entry.

---

## 7. Implementation Agnosticism
This specification defines the *output* of the rendering engine. Whether this is implemented via React/Tailwind, Vue, Svelte, or native CSS/Web Components, the rendering target must prioritize the exact opacity layers, border treatments, and `backdrop-filter` stacks outlined in Section 2 to achieve the ServiceMac look.