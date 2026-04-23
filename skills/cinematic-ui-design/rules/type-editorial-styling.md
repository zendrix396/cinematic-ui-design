---
title: Tight Leading & Negative Tracking
impact: HIGH
impactDescription: makes massive text feel cohesive and architectural
tags: type, tracking, leading, css
---

## Tight Leading & Negative Tracking

Large display text in cinematic UI must be "compressed." Standard line heights and letter spacing make large fonts look "gappy" and unprofessional.

**Incorrect (Standard Spacing):**
```tsx
// Defaults create too much whitespace at large sizes
<h1 className="text-8xl">Cinematic Design</h1>
```

**Correct (Editorial Compression):**
```tsx
// Use leading-[0.85] and negative tracking for a "locked" look
<h1 className="text-5xl md:text-9xl font-display leading-[0.9] tracking-[-0.04em] lg:tracking-[-2.46px]">
  Beyond silence, <br/>
  we build the <span className="italic opacity-60">eternal.</span>
</h1>
```

**Key Specs:**
- **Leading (Line Height):** Range between `0.85` and `0.95`.
- **Tracking (Letter Spacing):** Use `tracking-tighter` or specific pixel values like `-2px` to `-4px`.
- **Contrast within text:** Dim certain words using `opacity-60` or a muted gray to create visual rhythm.
