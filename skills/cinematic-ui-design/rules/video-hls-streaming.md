---
title: Robust HLS Streaming
impact: CRITICAL
impactDescription: ensures high-quality video playback on all browsers
tags: video, hls, streaming, mux
---

## Robust HLS Streaming

High-end cinematic sites use Adaptive Bitrate Streaming (HLS) to ensure the video background loads instantly and never buffers. You must use `hls.js` for non-Safari browsers.

**Incorrect (Basic MP4/M3U8 tag):**

```tsx
// Will fail to play .m3u8 in Chrome/Firefox
<video src="https://stream.mux.com/abc.m3u8" autoPlay loop muted />
```

**Correct (hls.js with Safari Fallback):**

```tsx
import Hls from 'hls.js';

const VideoBackground = ({ src }: { src: string }) => {
  const videoRef = useRef<HTMLVideoElement>(null);

  useEffect(() => {
    const video = videoRef.current;
    if (!video) return;

    if (Hls.isSupported()) {
      const hls = new Hls({ enableWorker: false }); // Stable for sandboxes
      hls.loadSource(src);
      hls.attachMedia(video);
    } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
      video.src = src; // Native Safari support
    }
  }, [src]);

  return <video ref={videoRef} autoPlay muted loop playsInline className="object-cover" />;
};
```

**Key Specs:**
- Use `hls.js` library.
- Set `muted`, `autoPlay`, `playsInline` (required for mobile autoplay).
- Use `object-cover` to fill the 100vh container.
