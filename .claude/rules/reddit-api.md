---
paths: ["src/core/reddit/**"]
---
- All Reddit data goes through one adapter interface; a sample-data adapter is the default until API access is confirmed.
- Do not rely on unauthenticated .json endpoints or new self-serve API keys.
- Validate every response with Zod. No `any`.
