# Reddy spec

## Blocker: Reddit data access
Secondary sources (not yet confirmed on reddit.com) report that self-serve API keys closed in Nov 2025,
unauthenticated `.json` was shut off in 2026, new public API requests stopped Oct 31 2026, and public API
access ends Mar 2027, with apps moving to Devvit.
- https://ppc.land/reddit-to-halt-public-data-api-access-in-march-2027-as-14-000-apps-register/
- https://www.cpomagazine.com/digital/reddits-2026-api-changes-what-enterprise-data-and-privacy-teams-need-to-know/
Until settled, the app runs on a sample-data adapter.

## Scope (Option A)
- Layouts: Collage (subreddit list + grid + post pane), Masonry, Classic card, Compact, Reader, Reels.
- Themes: Obsidian, OLED, Swiss, Tokyo, Bento.
- Auth (OAuth), HLS video, lightbox, custom categories and pinned subreddits.
- Diagnostics: off by default, redacts tokens/cookies, one-tap export to a .txt file.

## Acceptance
- Choosing a subreddit updates the grid on the same page; choosing a tile shows the post.
- 44px touch targets, usable at 390px width, no `any`, tests pass, no secrets in the client bundle.
