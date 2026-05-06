# ServiceMac Design Spec Sheet
> A dark-first, fintech-style UI system. Use this as a reference to build visually consistent apps.

---

## 1. Color Palette

### Core Backgrounds
| Token | Hex | Usage |
|---|---|---|
| `darkBg` | `#0D0F12` | Page background |
| `darkSurface` | `#1C1E22` | Cards, panels, sidebars |
| `shark-700` | `#2D3139` | Hover states, dividers |
| `shark-800` | `#1C1E22` | Table headers, borders |
| `shark-900` | `#0D0F12` | Deepest layer (inputs) |

### Brand
| Token | Hex | Usage |
|---|---|---|
| `brandBlue` | `#3B82F6` | Primary actions, links, highlights |
| `brandRed` | `#EF4444` | Errors, destructive actions |

### Text
| Token | Tailwind | Usage |
|---|---|---|
| Primary | `slate-900` / `slate-100` | Body text (light/dark) |
| Secondary | `slate-500` / `slate-400` | Subheadings, labels, hints |
| Muted labels | `slate-400` | Section headers, empty states |

### Status Colors
| Status | Background | Text |
|---|---|---|
| Active / Success | `green-100` / `green-500/10` | `green-700` / `green-400` |
| Pending / Warning | `amber-500/10` | `amber-500` |
| Delinquent / Error | `red-100` / `red-500/10` | `red-700` / `red-400` |
| Info / Selected | `blue-50` / `blue-600/10` | `blue-600` / `blue-400` |

### Borders
- Light mode: `border-gray-200`
- Dark mode: `border-shark-700` / `border-shark-800`

### Data Visualization (Charts)
| Token | Hex | Tailwind | Usage |
|---|---|---|---|
| `chart-1` | `#6366F1` | `indigo-500` | Primary metric (e.g., Portfolio Value) |
| `chart-2` | `#8B5CF6` | `violet-500` | Secondary metric (e.g., Deposits) |
| `chart-3` | `#D946EF` | `fuchsia-500` | Tertiary metric |
| `chart-4` | `#0EA5E9` | `sky-500` | Quaternary metric |
| `chart-5` | `#14B8A6` | `emerald-500` | Quinary metric (Distinct from success) |

---

## 2. Typography

**Font Family:** `Inter` — weights 300, 400, 500, 600, 700
```
font-family: 'Inter', sans-serif;
```

| Role | Size | Weight | Style |
|---|---|---|---|
| Page Title | `text-2xl` (24px) | `font-bold` (700) | — |
| Section Title | `text-lg` (18px) | `font-bold` (700) | — |
| Stat Number | `text-2xl` (24px) | `font-bold` (700) | — |
| Body / Table | `text-sm` (14px) | `font-medium` (500) | — |
| Secondary Body | `text-sm` (14px) | `font-normal` (400) | `text-slate-500` |
| Section Label | `10px` | `font-bold` (700) | `uppercase`, `tracking-widest` |
| Table Header | `text-xs` (12px) | `font-semibold` (600) | `uppercase`, `tracking-wider` |
| Badge / Tag | `10px` | `font-bold` (700) | `uppercase` |
| Financial Data | `tabular-nums` | `font-medium` | Balances, percentages, metrics. Ensures decimal alignment. |
| Monospace values | `font-mono` | `font-bold` | IDs, tokens, routing numbers |

---

## 3. Spacing & Layout

### Page Structure
- **Sidebar width:** `256px` (w-64)
- **Sidebar padding:** `24px` (p-6)
- **Main content padding:** `32px` (p-8)
- **Header bottom margin:** `32px` (mb-8)
- **Section gap:** `24px` (gap-6)

### Card / Panel
- **Padding:** `20px` (p-5) or `24px` (p-6)
- **Border radius:** `16px` (rounded-2xl)
- **Border:** 1px solid border token
- **Shadow:** `shadow-sm`

### Table Cells
- **Padding:** `px-6 py-4` (24px horizontal, 16px vertical)

### Form Inputs
- **Padding:** `p-2.5` (10px)
- **Border radius:** `rounded-lg` (8px)
- **Background:** `gray-50` / `shark-900`
- **Border:** 1px solid border token

### Buttons (Primary)
- **Padding:** `py-3 w-full`
- **Border radius:** `rounded-xl` (12px)
- **Background:** `blue-600` → hover `blue-700`
- **Text:** white, `font-bold`
- **Shadow:** `shadow-lg shadow-blue-500/20`

### Sidebar Nav Item
- **Padding:** `p-3`
- **Border radius:** `rounded-xl` (12px)
- **Gap:** `space-x-3`, `mb-1`
- **Active:** `bg-blue-600/10 text-blue-400`
- **Hover:** `hover:bg-shark-800`

### Z-Index & Elevation System
- **`z-0`**: Base content / Pages
- **`z-10`**: Sticky Table Headers (`sticky top-0 bg-darkBg/90 backdrop-blur-sm z-10`)
- **`z-20`**: Floating Action Buttons (FABs)
- **`z-30`**: Sidebars and Drawers
- **`z-40`**: Dropdowns / Popovers
- **`z-50`**: Modals / Overlays
- **`z-50` + `shadow-2xl`**: Toasts / Notifications

### Breakpoints & Responsive Behavior
- **`sm` (640px)**: Mobile constrained. Cards stack. Tables overflow horizontally.
- **`md` (768px)**: Tablet.
- **`lg` (1024px)**: Sidebar locks to the left. Form + Table grids enable.
- **`xl` (1280px)**: Content max-width constrained inside `max-w-7xl mx-auto`.

---

## 4. Component Patterns

### Stat Card
```
rounded-2xl | border | shadow-sm | p-5
Label: 10px, font-bold, uppercase, text-slate-500
Value: text-2xl, font-bold
```

### Status Badge
```
px-2 py-1 | rounded-full | 10px | font-bold | uppercase
```
Use status color pairs from the Color Palette section.

### Data Table
**Standard Density (Comfortable)**
```
Container: rounded-2xl, border, overflow-hidden, shadow-sm
Header row: bg-gray-50 / shark-800/50, text-slate-500, text-xs uppercase tracking-wider
Body rows: divide-y, text-sm, hover:bg-gray-50/50 / white/5, py-4 px-6
Data cells: tabular-nums for aligned financials
```

**High Density (Compact)**
```
Container: rounded-xl, border, overflow-hidden, shadow-sm
Body rows: py-2 px-4, text-xs
```

### Form / Panel
```
bg-white / darkSurface | rounded-2xl | border | shadow-sm | p-6
Label above input: text-xs, text-slate-400, font-semibold, uppercase, mb-1
```

### Logo Mark
```
w-8 h-8 | bg-blue-600 | rounded-lg
Inner shape: w-4 h-4 bg-white rounded-sm rotate-45
```

### Avatar / Monogram
```
w-10 h-10 | rounded-full | bg-gradient-to-tr from-blue-500 to-indigo-600
Text: white, font-bold, text-xs
```

### Icon Row Item (sidebar, list)
```
flex | items-center | space-x-3
Icon: w-5 h-5
Label: text-sm, font-medium
```

### Loading States / Skeletons
Use these for slow endpoints or heavy visualizations to maintain structural stability.
```
Light Skeleton: animate-pulse bg-gray-200 rounded-md
Dark Skeleton: animate-pulse bg-shark-800 rounded-md
```

### Accessibility (A11y) & Focus States
All interactive elements (buttons, inputs, links) must have robust keyboard focus states that do not rely solely on color.
```
Universal Focus: focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2
Dark Offset: focus-visible:ring-offset-[#0D0F12]
Light Offset: focus-visible:ring-offset-white
```

---

## 5. Effects & Motion

### Blur / Frosted Glass
```css
backdrop-filter: blur(8px);
```
Use on floating panels, overlays, modals.

### Theme Transition (all interactive elements)
```css
transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
```

### Scrollbar (custom)
```css
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-thumb { background: #374151; border-radius: 10px; }
```

### Hover States
- Sidebar items: background tint
- Table rows: `hover:bg-white/5` (dark) / `hover:bg-gray-50/50` (light)
- Icon buttons: color shift (`text-slate-400` → `text-red-500`)
- Links/actions: opacity or color change

### Primary Button Shadow
```
shadow-lg shadow-blue-500/20
```

---

## 6. Dark / Light Mode

### Mechanism
- **Default:** Dark mode ON
- **Toggle:** Add/remove `dark` class on `<html>` element
- **Tailwind config:** `darkMode: 'class'`
- Every surface, text, and border value must have both a `default` (light) and `dark:` variant.

---

### Full Token Comparison Table

| Element | Light Mode | Dark Mode |
|---|---|---|
| **Page background** | `bg-gray-50` (`#F9FAFB`) | `bg-[#0D0F12]` |
| **Sidebar / panel background** | `bg-white` (`#FFFFFF`) | `bg-[#1C1E22]` |
| **Card / surface background** | `bg-white` | `bg-[#1C1E22]` |
| **Table header row** | `bg-gray-50` | `bg-[#1C1E22]/50` |
| **Input background** | `bg-gray-50` | `bg-[#0D0F12]` |
| **Row hover** | `hover:bg-gray-50/50` | `hover:bg-white/5` |
| **Sidebar item hover** | `hover:bg-gray-100` | `hover:bg-[#1C1E22]` |
| **Sidebar item active** | `bg-blue-50 text-blue-600` | `bg-blue-600/10 text-blue-400` |
| **Primary text** | `text-slate-900` | `text-slate-100` |
| **Secondary text** | `text-slate-500` | `text-slate-400` |
| **Border** | `border-gray-200` | `border-[#1C1E22]` / `border-[#2D3139]` |
| **Dividers (table rows)** | `divide-gray-100` | `divide-[#1C1E22]` |
| **Status: Active** | `bg-green-100 text-green-700` | `bg-green-500/10 text-green-400` |
| **Status: Pending** | `bg-amber-100 text-amber-700` | `bg-amber-500/10 text-amber-500` |
| **Status: Error/Delinquent** | `bg-red-100 text-red-700` | `bg-red-500/10 text-red-400` |
| **Search bar** | `bg-white border-gray-200` | `bg-[#1C1E22] border-[#2D3139]` |
| **Theme toggle button** | `border-gray-200 hover:bg-gray-50` | `border-[#2D3139] hover:bg-[#1C1E22]` |

---

### Light Mode Specifics

The light mode palette is clean and minimal — white surfaces on a light gray page background. Keep it airy, not flat. Shadows and borders carry the depth instead of dark fills.

| Surface Layer | Light Value |
|---|---|
| Page | `#F9FAFB` (gray-50) |
| Card / Sidebar | `#FFFFFF` |
| Input / Table header | `#F9FAFB` (gray-50) |
| Deepest input bg | `#F9FAFB` |

**Light mode borders:** Always `border-gray-200` (`#E5E7EB`) — 1px solid.

**Light mode shadows:** `shadow-sm` on all cards/tables. Do not remove shadows in light mode — they replace the contrast that dark borders provide in dark mode.

**Text contrast in light mode:**
- Headings/values: `text-slate-900` (`#0F172A`)
- Body: `text-slate-700` (`#334155`) where needed
- Labels / hints: `text-slate-500` (`#64748B`)
- Section caps: `text-slate-400` (`#94A3B8`)

**Brand blue in light mode:** Use `text-blue-600` (`#2563EB`) for active states and links — slightly darker than the dark mode `blue-400` to maintain contrast on white.

**Status badges in light mode** use solid pastel backgrounds (e.g. `bg-green-100`) instead of the transparent `bg-green-500/10` used in dark mode, so they remain visible on white cards.

---

### Toggle Button Pattern
```
border | rounded-xl | p-3 | flex items-center space-x-2
Light:  border-gray-200  hover:bg-gray-50
Dark:   border-shark-700  hover:bg-shark-800
Icon:   sun (when in dark mode) / moon (when in light mode)
Label:  "Light Mode" / "Dark Mode"
```

---

## 7. Grid System

| Layout | Columns | Usage |
|---|---|---|
| Stats row | 3 equal cols | `grid-cols-3 gap-4` |
| Form + Table | 1:2 ratio | `lg:grid-cols-3`, form = `col-span-1`, table = `col-span-2` |
| Full page | sidebar + main | `flex`, sidebar fixed width, main `flex-1` |

---

## 8. Quick-Reference Token Summary

```
Background layers:   #0D0F12  →  #1C1E22  →  #2D3139
Brand:               #3B82F6 (blue)   #EF4444 (red)
Text:                slate-100 (primary)  slate-400 (secondary)
Border:              shark-800 (#1C1E22)
Radius scale:        lg (8px) → xl (12px) → 2xl (16px) → full (pill)
Font:                Inter 400/500/600/700
Transition:          all 200ms cubic-bezier(0.4, 0, 0.2, 1)
```
