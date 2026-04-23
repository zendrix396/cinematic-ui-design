---
title: Editorial Spacing & Offsets
impact: HIGH
impactDescription: adds premium "breathing room" to typography
tags: layout, spacing, padding
---

## Editorial Spacing & Offsets

High-fidelity designs avoid "perfect centering" in favor of intentional offsets. Large top padding and bottom-aligned content create a more cinematic, magazine-like hierarchy.

**Incorrect (Default Centering):**

```tsx
// Items are just centered, feeling generic
<div className="flex h-full items-center justify-center">
  <div className="text-center">
    <h1>Centered Title</h1>
  </div>
</div>
```

**Correct (Editorial Offset):**

```tsx
// Use specific padding values (200px+) or justify-end
<div className="flex h-full flex-col justify-end pb-24 pt-48 lg:pb-32 lg:pt-64">
  <div className="max-w-4xl px-6 lg:px-12">
    <span className="mb-4 block text-xs tracking-[0.3em] uppercase">Private Collection</span>
    <h1 className="text-6xl lg:text-9xl leading-[0.85] tracking-tighter">
      Beyond the <br/> Surface.
    </h1>
  </div>
</div>
```

**Key Specs:**
- **Desktop:** `pt-48` to `pt-64` for a strong "Header-to-Content" gap.
- **Mobile:** Scale down to `pt-32` but maintain the `justify-end` or `justify-start` logic.
- **Gap:** Use `gap-12` or `gap-16` between major blocks (Headline to CTA).
