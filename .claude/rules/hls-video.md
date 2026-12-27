---
paths: ["src/features/video/**"]
---
- Play the post's `hls_url` with hls.js; use native HLS where the browser supports it. Do not hardcode audio file names.
- Autoplay muted in the center viewport, one tap to unmute. Destroy the Hls instance on unmount.
