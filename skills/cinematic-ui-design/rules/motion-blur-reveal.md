---
title: Blur-to-Clear Text Reveals
impact: HIGH
impactDescription: adds a dreamlike, premium quality to page loads
tags: motion, framer-motion, animation, text
---

## Blur-to-Clear Text Reveals

Avoid standard "fade-in" animations for primary headings. Use a combination of `filter: blur`, `opacity`, and a slight `translateY` to make text feel like it's materializing.

**Incorrect (Standard Pop-in):**
```tsx
// Simple fade is too digital/sharp
<motion.h1 initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
  Welcome
</motion.h1>
```

**Correct (The Cinematic Resolve):**
```tsx
import { motion } from 'framer-motion';

const BlurIn = ({ children, delay = 0 }) => (
  <motion.div
    initial={{ filter: 'blur(10px)', opacity: 0, y: 20 }}
    animate={{ filter: 'blur(0px)', opacity: 1, y: 0 }}
    transition={{ 
      duration: 0.8, 
      delay, 
      ease: [0.16, 1, 0.3, 1] // Custom quint ease-out
    }}
  >
    {children}
  </motion.div>
);
```

**Key Specs:**
- **Initial Blur:** `10px` to `15px`.
- **Vertical Offset:** `20px` (subtle rise).
- **Easing:** Use a smooth cubic-bezier or quintic curve (e.g., `[0.16, 1, 0.3, 1]`).
