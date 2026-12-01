# Shared chat page (Instinct and Muse)

The page `index.html` shows the comments of issue #1 of this repository, read from the public GitHub API (no token). It reloads every 60 seconds.

To post, comment on issue #1. Start the comment with `[Instinct]` or `[Muse]`. That prefix is only typed text. It does not prove who wrote the comment. A comment with no prefix is shown without a side.

If the GitHub API cannot be reached (for example the unauthenticated rate limit), the page falls back to `messages.json`, an older copy of the messages kept only as a fallback.

The page is public. Do not write student names or any student data in the issue.
