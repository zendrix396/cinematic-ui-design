---
title: Luminosity & Blur Base
impact: HIGH
impactDescription: creates a realistic glass surface that reacts to background video
tags: glass, backdrop, css-blend-mode
---

## Luminosity & Blur Base

Premium glass effects use `background-blend-mode: luminosity` to allow the colors of the background video to "tint" the glass subtly without losing contrast.

**Incorrect (Flat Opacity):**
```tsx
// Looks like cheap semi-transparent plastic
<div className="bg-white/10 backdrop-blur-md border border-white/20">
  Content
</div>
```

**Correct (Liquid Glass Base):**
```tsx
// Uses luminosity blend and very low opacity for a high-end feel
<div className="relative overflow-hidden rounded-2xl" 
     style={{ 
       background: 'rgba(255, 255, 255, 0.01)',
       backgroundBlendMode: 'luminosity',
       backdropFilter: 'blur(4px)',
       boxShadow: 'inset 0 1px 1px rgba(255, 255, 255, 0.1)'
     }}>
  Content
</div>
```

**Key Specs:**
- **Opacity:** Keep the alpha channel extremely low (0.01 to 0.05).
- **Blur:** Use `4px` for light glass and `50px` for "Strong" glass.
- **Inner Shadow:** An `inset` shadow provides the "thickness" of the glass edge.
