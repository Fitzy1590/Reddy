# Architecture (proposed)
Next.js App Router, TypeScript strict.

    src/core/reddit   RedditSource interface: sample | oauth (devvit needs its own design)
    src/core/auth     OAuth session, server side
    src/features      feed, video, media, subreddits
    src/ui/theme      CSS variables per theme

UI depends only on RedditSource, so the data decision does not block layout work.
