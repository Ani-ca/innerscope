# Personality hub (Opinodo) - working rules

A personality hub for an ad-revenue site: visitors take short quizzes, finish chapters and get shareable results. The whole product is one clickable, mobile-first prototype: `prototype.html` (single file, vanilla HTML/CSS/JS), published as an Artifact. Read `docs/` before working: decisions and open topics live there.

## How to work with the owner
- Change ONLY what is named. Do not touch layout, copy or styling that was not mentioned (a start-screen change once broke "Back to home" and the owner noticed).
- When the owner says something looks off without saying what, show 3-4 options side by side in chat visual previews (not only separate files) and let them pick with a survey (AskUserQuestion, one question per item, recommended option first). Do not guess in rounds.
- Proofread every word of copy. Sentence case, no exclamation marks, short concrete sentences.
- Mobile first (390px, check 320). Desktop comes later: do not design it yet.
- The owner reviews in the Artifacts pane (no URL bar). Publish after every change to the same artifact.
- NEVER write a markdown link to a local file (prototype.html, mockups) in a reply: clicking it opens a Windows "Open this file?" dialog. Point to the Artifact link or say where a file is in plain text (in backticks). Mockups are shown in the browser pane or chat previews, not as file links.
- After every change, append the decision to `docs/decisions-and-open-topics.md` in the same turn, and update README page status when something new is built.
- No pastel side cards, no per-chapter colours, no flip cards, no button animations (parked), no streak on the dashboard.

## Design system (use only these values)
- Font: Manrope. Sizes 12, 14, 16, 18, 22, 28, 34 px. Radii 12 / 20 / 28 / pill.
- Side padding `--pad: 20px`, card padding 16px (rows 12px 16px). App width `--w` (390px default), same on every screen.
- Brand gradient `--grad: linear-gradient(135deg,#22b5a2,#8f78f0)`; start/end screens use `--tint` background; the dashboard is white.
- Hero icon is the 12-petal flower (lotus kept as fallback).

## Technical rules
- Class-name clashes have broken screens: `.hl` is the "Back to home" link, `.sheet` is the modal, `.sheetx` the dashboard sheet, `.hhl` the header hero. Check before adding short class names.
- Do not name a JS const `top` (clashes with window.top).
- Progress: pct = round(done/12*100); chapters unlock at 25/50/75%. State in localStorage key `profile-home-v3`.
- Scenarios panel (bottom left) jumps to screens and sets the screen width: keep it working.

## Workflow
1. Copy `prototype.html` to `proto_test.html`, patch the test file with a script (assert the match count), serve it (`tools/serve.ps1 proto_test.html 8123` or `py -m http.server 5173`), test with real clicks in the browser pane at 390 and 320, then close the test tabs.
2. Back up `prototype.html` to `backups/`, copy the tested file over `prototype.html`, publish it as `index.html` to the same artifact.
3. Append decisions to `docs/decisions-and-open-topics.md`.

Artifact: https://claude.ai/artifact/YZKryp193kcL9anbG7u1JJ
