---
title: Masked Gradient Borders
impact: HIGH
impactDescription: creates a sharp, light-reflective edge on components
tags: glass, borders, mask-composite, pseudo-elements
---

## Masked Gradient Borders

Standard Tailwind borders look flat. High-fidelity UI uses a `::before` pseudo-element with a linear gradient and a `mask-composite` to create a border that is bright at the top and fades at the bottom.

**Incorrect (Standard Border):**
```tsx
<div className="border border-white/20">...</div>
```

**Correct (The "Liquid Border" Utility):**
```css
/* Add to global CSS or Tailwind utilities layer */
.liquid-border {
  position: relative;
}

.liquid-border::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1.4px; /* The border width */
  background: linear-gradient(
    180deg,
    rgba(255, 255, 255, 0.45) 0%,
    rgba(255, 255, 255, 0.15) 20%,
    transparent 40%,
    transparent 60%,
    rgba(255, 255, 255, 0.15) 80%,
    rgba(255, 255, 255, 0.45) 100%
  );
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}
```

**Key Specs:**
- **Padding:** `1.4px` creates a "retina-thin" line.
- **Mask-Composite:** `exclude` is critical-it hides the middle of the pseudo-element so only the padded edge (the border) is visible.
- **Gradient:** Always use a vertical gradient (180deg) to simulate top-down lighting.
