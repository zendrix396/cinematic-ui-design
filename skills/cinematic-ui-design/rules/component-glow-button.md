---
title: High-Tactile Glow Button
impact: HIGH
impactDescription: makes the primary action feel "physical" and premium
tags: components, cta, buttons, shadows
---

## High-Tactile Glow Button

Primary buttons shouldn't just be flat colors. They should have an internal "glow," a subtle outer shadow, and a scale-based interaction.

**Incorrect (Flat Button):**
```tsx
<button className="bg-blue-600 px-6 py-2 rounded-full text-white">
  Get Started
</button>
```

**Correct (The Cinematic CTA):**
```tsx
<motion.button
  whileHover={{ scale: 1.03 }}
  whileTap={{ scale: 0.98 }}
  className="relative px-8 py-4 rounded-full bg-white text-black font-medium overflow-hidden shadow-[0_0_20px_rgba(255,255,255,0.3)]"
>
  {/* Inner Glass Highlight */}
  <span className="absolute inset-0 bg-gradient-to-b from-white/20 to-transparent pointer-events-none" />

  <span className="relative flex items-center gap-2">
    Begin Journey
    <ArrowRight className="w-4 h-4" />
  </span>
</motion.button>
```

**Key Specs:**
- **Shadow:** Use a large, low-opacity spread (`blur-lg`) that matches the button color.
- **Inner Detail:** Use a top-down `white/20` gradient to simulate a "beveled" or "glassy" top edge.
