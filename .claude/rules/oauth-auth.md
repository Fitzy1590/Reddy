---
paths: ["src/core/auth/**"]
---
- Authorization code flow. Confirm from Reddit docs that PKCE is supported before relying on it.
- Tokens in httpOnly cookies, never in localStorage or client bundles. Redact tokens in logs.
