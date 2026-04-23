---
title: Staggered Entrance Sequences
impact: HIGH
impactDescription: guides the user's eye from the brand to the action
tags: motion, stagger, UX, sequencing
---

## Staggered Entrance Sequences

A cinematic hero must load in a specific hierarchy: **Navigation -> Headline -> Subtext -> CTA.** Never animate all elements at once.

**Incorrect (Uniform Animation):**
```tsx
// Everything moving together feels overwhelming and "cheap"
<div className="animate-all-at-once">
  <Nav />
  <Title />
  <Button />
</div>
```

**Correct (The Narrative Stagger):**
```tsx
// Apply incremental delays to create a flow
const sequence = {
  nav: 0.1,
  badge: 0.3,
  headline: 0.4,
  subtext: 0.6,
  cta: 0.8
};

return (
  <>
    <Navbar delay={sequence.nav} />
    <Badge delay={sequence.badge} />
    <Headline delay={sequence.headline} />
    <CTA delay={sequence.cta} />
  </>
);
```

**Key Specs:**
- **Step Interval:** `0.1s` to `0.2s` between elements.
- **Priority:** The Navigation or Logo usually leads, followed by the H1.
- **Duration:** Keep entrance animations between `0.6s` and `1.2s`.
