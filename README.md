# Personality hub (Opinodo)

Clickable prototype of a personality hub: profile, 4 chapters of 3 quizzes each (chapters unlock at 25/50/75%), result screens with ads, chapter card to share.

- Live prototype: https://claude.ai/artifact/YZKryp193kcL9anbG7u1JJ (slug `ff8eb919-75cd-4741-ae35-3f501bb838cb`)
- Landing page: https://claude.ai/artifact/Gs6nXMGCYKaefBYwvZZJwt (slug `8077d55d-b650-464e-a78d-16b7e743a5f3`)
- Source: `prototype.html` (single file; published as `index.html`)

## Folder map
- `prototype.html` - current app (= published artifact)
- `privacy.html` - plain privacy policy page (separate artifact, first version)
- `landing.html` - wrapper with width switcher; `landing-design.html` - owner's landing page file, shown inside it (separate artifact)
- `CLAUDE.md` - working rules for Claude sessions in this folder
- `docs/decisions-and-open-topics.md` - decisions and what is still open
- `backups/` - older versions of the prototype (`app-v4.bakNN`, oldest to newest)
- `mockups/` - design explorations (icons, glow, chapters, redesign, side tiles, result cards, fonts, end-screen actions)
- `old/` - earlier prototype versions (`app.html`, `app-v2.html`, `app-v3.html`, `index.html`)
- `tools/scratch/` - helper scripts and fragments from earlier edits
- `proto_test.html` - working copy for testing before publishing
- `.claude/launch.json` - local server config, `tools/serve.ps1` - alternative server

## Page status
Built: First login popups: name, welcome and tour (inside `prototype.html`), Sign in and Sign up pages (`signin.html`, `signup.html`), About page (`about.html`, curriculum), Privacy policy (`privacy.html`), Terms (`terms.html`), Cookies (`cookies.html`), FAQ (`faq.html`, not linked yet), dashboard (bold header, accordion chapters, "On the side" tiles; desktop layout from 1000px with side navigation), quiz start, 5 questions, end screen, "Learn more" result page (layout B), chapter-complete popup with share card, full chapter result page, daily check in, fun quizzes (4), guides (4, paged reader), real content for all 12 main quizzes and 108 chapter profiles.
Not built: real push notifications, 31 of 35 suggested articles, Create a quiz, real share card export, desktop layout.
