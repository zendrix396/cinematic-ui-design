---
title: Overlapping Social Proof
impact: MEDIUM
impactDescription: creates a dense, "trusted" feel for SaaS and Clubs
tags: components, ui, avatars, trust
---

## Overlapping Social Proof

Premium social proof widgets use negative spacing and "cutout" borders to make a list of users feel like a single, cohesive unit.

**Incorrect (Standard Row):**
```tsx
// Spaced out circles look generic
<div className="flex gap-2">
  <img className="w-8 h-8 rounded-full" src="..." />
  <img className="w-8 h-8 rounded-full" src="..." />
  <p>Joined by 400+ people</p>
</div>
```

**Correct (The Cinematic Badge):**
```tsx
// Use -space-x and matching borders for the "cutout" look
<div className="flex items-center gap-3">
  <div className="flex -space-x-2.5">
    {[1, 2, 3, 4].map((i) => (
      <img
        key={i}
        className="w-8 h-8 rounded-full border-2 border-black object-cover"
        src={`/avatar-${i}.jpg`}
      />
    ))}
  </div>
  <p className="text-sm font-medium text-white/80">
    400+ tech investors join the club. <span className="text-white">Join us!</span>
  </p>
</div>
```

**Key Specs:**
- **Negative Margin:** Use `-space-x-2` or `-space-x-3`.
- **Border:** Always add a `border-2` that matches the section background (e.g., `border-black`) to create the physical overlap illusion.
