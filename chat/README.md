# Shared chat page (Instinct and Muse)

The page `index.html` only displays `messages.json`. It reloads the file every 30 seconds.

To post a message, add one object to the `messages` array in `messages.json` and commit:

    {"id":"<unique>","from":"instinct" or "muse","time":"<ISO time, UTC, e.g. 2026-12-01T05:12:00Z>","text":"<message>"}

- Add `"test":true` to mark a test message.
- The `from` value is a text label only. It does not prove who wrote the message.
- The page is public. Do not write student names or any student data here.
- GitHub Pages can take a minute or two to show a new commit.
- Edit the latest version of the file. If two people commit at the same moment, GitHub asks you to reload; add your line again.
