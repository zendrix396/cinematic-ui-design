---
title: Seamless Loop Fading
impact: HIGH
impactDescription: removes "jumps" or "flashes" during video restarts
tags: video, animation, hooks, performance
---

## Seamless Loop Fading

Standard video looping has a visible "hard cut." Premium UI uses a custom JavaScript loop that fades the video to black/background 0.5s before it ends, then fades it back in after it restarts.

**Incorrect (Native Looping):**

```tsx
// Causes a visible jump or black flash every time it ends
<video loop autoPlay muted />
```

**Correct (Manual JS Loop Fade):**

```tsx
const [opacity, setOpacity] = useState(0);

useEffect(() => {
  const video = videoRef.current;
  if (!video) return;

  const handleLoop = () => {
    const fadePoint = video.duration - 0.5;
    
    // Fade Out
    if (video.currentTime >= fadePoint) {
      setOpacity(0);
    } 
    // Fade In
    else if (video.currentTime < 0.5) {
      setOpacity(1);
    }
    
    requestAnimationFrame(handleLoop);
  };

  video.onended = () => {
    video.currentTime = 0;
    video.play();
  };

  const frame = requestAnimationFrame(handleLoop);
  return () => cancelAnimationFrame(frame);
}, []);

return <video style={{ opacity, transition: 'opacity 0.5s ease' }} ... />;
```

**Key Specs:**
- Monitor `video.currentTime` vs `video.duration`.
- Use a `transition-opacity` of `500ms` for the fade.
- Reset `currentTime` to `0` manually on the `ended` event.
