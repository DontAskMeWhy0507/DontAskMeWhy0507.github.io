# DontAskMeWhy0507.github.io

Personal blog and direct CV host powered by **GitHub Pages** (free, static, zero build step).

- **Website:** https://dontaskmewhy0507.github.io
- **Direct CV (inline PDF):** https://dontaskmewhy0507.github.io/cv.pdf

## How to add a new blog post

1. Create a Markdown file in `posts/`, e.g. `posts/my-first-note.md`.
2. Add an entry at the top of `posts/posts.json`:

```json
{
  "slug": "my-first-note",
  "title": "My First Note",
  "date": "2026-12-25",
  "tag": "AI/ML",
  "summary": "Short summary shown on the homepage."
}
```

3. Commit & push — GitHub Pages updates automatically in ~1 minute.
