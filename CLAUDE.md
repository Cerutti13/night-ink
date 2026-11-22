# night-ink — the waitlist page

A static waitlist page for a nightly journal. "Night ink" is a working title.
One `index.html`, no build step. Private context (the test it serves, the name
decision, pass lines) lives in Shane's vault, in the stub note
`Hobbies & Projects/Night Ink Waitlist.md`, never in this public repo.

## How it works

- Signups go to a Tally form. Each button opens it with a hidden field
  `intent` = `waitlist` or `would-pay`. The "I'd pay" click takes no money.
- Two settings at the bottom of `index.html`: `NAME` (the working title) and
  `TALLY_FORM` (the id after `tally.so/r/`). Renaming = change `NAME` plus the
  `<title>`, description and FAQ line that mention it.

## Rules

- This repo is public. Nothing private goes in it: no name strategy, no legal
  or business notes, no real journal content.
- Never "Bullet Journal" or "BuJo" anywhere: they're registered trademarks of
  their owner. Describe the method ("the paper-notebook method").
- The ritual card is drawn in HTML with example content, never a screenshot.
- Claims must be true of the shipped app. Don't promise an iPhone app or a date.
- `noindex` stays until the name is settled.
- Colours and `paper-grain.png` match the app's look; keep them in step.

## Run and publish

- Preview: `python3 -m http.server 4310` here, then http://127.0.0.1:4310.
- Published by GitHub Pages from `main` (root). A push to `main` deploys.
