---
title: Full-Viewport Containment
impact: CRITICAL
impactDescription: creates an "app-like" immersive feel
tags: layout, viewport, responsive
---

## Full-Viewport Containment

Cinematic heroes should occupy exactly the viewport height (`100vh`) to prevent "peeking" content from below and to ensure background videos fill the frame perfectly.

**Incorrect (Standard Scrolling Layout):**

```tsx
// Content determines height, causing inconsistent framing
<section className="w-full py-20">
  <div className="container">
    <video src="..." />
    <h1>Title</h1>
  </div>
</section>
```

**Correct (Cinematic Locked Layout):**

```tsx
// Force 100vh and hide overflow to lock the "shot"
<section className="relative h-screen w-full overflow-hidden bg-black">
  {/* Video fills absolute container */}
  <div className="absolute inset-0 z-0">
    <video className="h-full w-full object-cover" autoPlay loop muted playsInline src="..." />
  </div>
  
  {/* Content layers on top */}
  <div className="relative z-10 flex h-full flex-col justify-between px-8 py-12">
    <Navbar />
    <HeroContent />
    <FooterStats />
  </div>
</section>
```

**Key Specs:**
- Use `h-screen` (100vh) for the outer wrapper.
- Use `overflow-hidden` to clip background video scaling/transformations.
- Use `object-cover` on video to ensure no black bars regardless of aspect ratio.
