# ServiceMac: Enterprise "Medusa Glass" Design Spec

> **AI System Prompt:** You are an expert frontend developer and designer. Your goal is to build a single-file React application (using Babel standalone, Tailwind CSS via CDN, and Lucide icons) following this exact design specification. Do not deviate from these aesthetic rules.

## 1. Core Aesthetic: "Medusa UI meets Glassmorphism"
The design language is highly utilitarian, professional, and dense (B2B Enterprise), combined with subtle, high-end Apple-like glassmorphism.
- **No heavy glows or "gamer" lighting.** Soft ambient gradients only.
- **Tight border radiuses.** Containers are `rounded-xl` (12px), inner elements are `rounded-lg` or `rounded-md`.
- **Master-Detail Navigation** over Modals. Clicking an item shrinks the list to a left-side column and expands a detailed workspace on the right.
- **Monochromatic base + Status Colors.** UI is mostly blacks, whites, and slates, using colors strictly for statuses or primary actions.

---

## 2. Technical Stack (Single File HTML)
Include these in the `<head>`:
```html
<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<script src="https://cdn.tailwindcss.com"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<script src="https://unpkg.com/lucide@latest"></script>
```

**Tailwind Setup:**
```javascript
tailwind.config = { darkMode: 'class' };
```

---

## 3. Essential Global CSS
Add these custom classes to the `<style>` block. These are the lifeblood of the glassmorphic aesthetic.

```css
body { 
    font-family: 'Inter', sans-serif; 
    background: #F9FAFB;
    color: #111827;
    overflow: hidden;
    -webkit-font-smoothing: antialiased;
}
.dark body { 
    background: #0A0A0A; 
    color: #EDEDED;
} 

/* Scrollbars */
.custom-scrollbar::-webkit-scrollbar { width: 4px; height: 4px; }
.custom-scrollbar::-webkit-scrollbar-thumb { background: rgba(156, 163, 175, 0.4); border-radius: 4px; }

/* The Core "Medusa Glass" Surface */
.medusa-glass {
    background: rgba(255, 255, 255, 0.6);
    backdrop-filter: blur(24px) saturate(120%);
    -webkit-backdrop-filter: blur(24px) saturate(120%);
    border: 1px solid rgba(0, 0, 0, 0.06);
    box-shadow: 0 1px 3px rgba(0,0,0,0.02), 0 1px 2px rgba(0,0,0,0.01);
}
.dark .medusa-glass {
    background: rgba(20, 20, 20, 0.55);
    border: 1px solid rgba(255, 255, 255, 0.08); /* Crisp, thin white edge */
    box-shadow: 0 4px 12px rgba(0,0,0,0.2), inset 0 1px 0 rgba(255, 255, 255, 0.04);
    backdrop-filter: blur(32px) saturate(120%);
}

/* Sidebar Glass */
.medusa-sidebar-glass {
    background: rgba(255, 255, 255, 0.8);
    backdrop-filter: blur(24px);
    border-right: 1px solid rgba(0, 0, 0, 0.06);
}
.dark .medusa-sidebar-glass {
    background: rgba(10, 10, 10, 0.7);
    backdrop-filter: blur(24px);
    border-right: 1px solid rgba(255, 255, 255, 0.08);
}

/* Ambient Background Glow (Replaces moving orbs) */
.ambient-glow {
    position: absolute;
    top: -10%; right: -10%;
    width: 50vw; height: 50vw;
    background: radial-gradient(circle, rgba(59,130,246,0.15) 0%, rgba(0,0,0,0) 70%);
    filter: blur(60px);
    pointer-events: none;
    z-index: -1;
}
.dark .ambient-glow {
    background: radial-gradient(circle, rgba(99,102,241,0.05) 0%, rgba(0,0,0,0) 70%);
}

/* Split Pane Transitions */
.split-transition { transition: all 0.5s cubic-bezier(0.2, 0.8, 0.2, 1); }
.fade-enter { animation: fadeIn 0.4s cubic-bezier(0.2, 0.8, 0.2, 1) forwards; }
@keyframes fadeIn {
    from { opacity: 0; transform: translateX(10px); }
    to { opacity: 1; transform: translateX(0); }
}
```

---

## 4. Typography & Layout Rules

### Fonts
- **Primary:** `text-sm` (14px) for most UI elements.
- **Headers:** `text-xl` to `text-2xl` with `font-semibold` and `tracking-tight`.
- **Labels/Tags:** `text-[10px]` with `uppercase font-bold tracking-wider`.
- **Numbers/Money:** Must ALWAYS enforce `tabular-nums` so columns align perfectly.
- **IDs/Dates:** `font-mono text-xs` to distinguish system data from user data.

### Tailwind Layout
- Maintain an outer skeleton of `<div className="flex h-screen w-full relative z-10">`.
- Put `.ambient-glow` directly behind it (`z-index: -1`).
- Sidebar: Fixed width (e.g., `w-64`), non-shrinking (`shrink-0`), utilizing `.medusa-sidebar-glass`.
- Main Workspace: Flex column, routing content into a central flex grid.

---

## 5. UI Components

### Buttons
**Secondary/Filter Button:**
```jsx
<button className="text-xs font-semibold px-4 py-2 rounded-lg bg-white/60 dark:bg-white/5 border border-black/10 dark:border-white/10 text-slate-700 dark:text-slate-300 shadow-[0_2px_4px_rgba(0,0,0,0.02)] hover:bg-white dark:hover:bg-white/15 transition-all flex items-center backdrop-blur-md">
    <Icon name="filter" className="w-3.5 h-3.5 mr-2 opacity-70" />
    Filter View
</button>
```

**Primary/Action Button:**
```jsx
<button className="text-xs font-semibold px-4 py-2 rounded-lg bg-slate-900 dark:bg-blue-600 text-white shadow-[0_2px_8px_rgba(0,0,0,0.08)] dark:shadow-[0_2px_12px_rgba(37,99,235,0.2)] hover:bg-slate-800 dark:hover:bg-blue-500 transition-all flex items-center border border-transparent dark:border-blue-400/30">
    <Icon name="plus" className="w-3.5 h-3.5 mr-2 opacity-90" />
    New Record
</button>
```

### Table / Data Rows
- Container: `.medusa-glass rounded-xl border border-black/10 dark:border-white/10`.
- Hover interactions: `hover:bg-white/60 dark:hover:bg-white/5 transition-all cursor-pointer`.
- Selected/Active row state: `bg-white dark:bg-[#222] border-black/10 dark:border-white/10 shadow-[0_2px_8px_rgba(0,0,0,0.08)]`.

### Status Indicators
- **Performing/Good:** `bg-green-500 shadow-green-500/50`
- **At Risk/Bad:** `bg-red-500 shadow-red-500/50`
- **In Review/Warning:** `bg-amber-400 shadow-amber-400/50`
*(Rendered as a small `w-2 h-2 rounded-full shadow-sm` dot)*

---

## 6. The Lucide Icon Fix (CRITICAL)
Whenever using Lucide icons inside React state changes, standard `<i>` tags will break because Lucide destroys the DOM node. **Always use this exact wrapper component:**

```jsx
const Icon = ({ name, className = "w-4 h-4" }) => {
    const spanRef = React.useRef(null);
    React.useEffect(() => {
        if (spanRef.current && window.lucide) {
            spanRef.current.innerHTML = `<i data-lucide="${name}" class="${className}"></i>`;
            window.lucide.createIcons({ root: spanRef.current });
        }
    }, [name, className]);
    return <span ref={spanRef} className="contents"></span>;
};
```