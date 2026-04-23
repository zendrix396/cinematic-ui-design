---
title: High-Contrast Font Pairing
impact: MEDIUM
impactDescription: creates a premium, "editorial" brand feel
tags: type, typography, tailwind-config, serif
---

## High-Contrast Font Pairing

The core of the cinematic look is pairing a technical Sans-Serif (for UI/Nav) with an elegant Serif (for headlines and emphasis).

**Incorrect (Single Font Usage):**
```tsx
// Using Inter for everything looks like a standard SaaS dashboard
<h1 className="font-sans font-bold">Build the Future</h1>
<p className="font-sans">Our platform helps you scale.</p>
```

**Correct (The Cinematic Pair):**
```ts
// tailwind.config.ts
export default {
  theme: {
    extend: {
      fontFamily: {
        display: ["'Instrument Serif'", "serif"],
        sans: ["Inter", "sans-serif"],
      },
    },
  },
}
```

```tsx
// Usage in Hero
<h1 className="font-display italic text-8xl">
  Beyond <span className="font-sans not-italic text-sm tracking-widest uppercase">The Surface</span>
</h1>
```

**Key Specs:**
- **Display:** Instrument Serif (always include the Italic variant).
- **Sans:** Inter or Barlow (weights 300, 400, 500).
- **Mixing:** Use the Sans font for "UI Labels" (badges, nav) and the Serif for "Emotional Hooks."
