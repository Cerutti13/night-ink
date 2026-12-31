# night-ink — the waitlist page

A static waitlist page for Inkless, a nightly journal. ("Night ink" was its
working title; the repo keeps the name.) One `index.html`, no build step. Private context (the test it serves, the name
decision, pass lines) lives in Shane's vault, in the stub note
`Hobbies & Projects/Night Ink Waitlist.md`, never in this public repo.

## How it works

- Signups go to a Tally form. Each button opens it with a hidden field
  `intent` = `waitlist` or `would-pay`. The "I'd pay" click takes no money.
- Source tracking: the buttons also send `utm_source`, `utm_campaign` (from
  the page's link) and `ref` (the referring site's host), each only when
  present. The Tally form must declare hidden fields with those names.
- Two settings at the bottom of `index.html`: `NAME` and `TALLY_FORM` (the id
  after `tally.so/r/`). Renaming = change `NAME` plus the `<title>` and footer.
- Privacy and Health data live in the app (`app.inkless.page/privacy` and
  `/health-data`). This page links to them, each by its own name, and never
  carries its own copy.

## Rules

- This repo is public. Nothing private goes in it: no name strategy, no legal
  or business notes, no real journal content.
- Never "Bullet Journal" or "BuJo" anywhere: they're registered trademarks of
  their owner. Describe the method ("the paper-notebook method").
- The ritual card is drawn in HTML with example content, never a screenshot.
- Claims must be true of the shipped app. Don't promise an iPhone app or a date.
- Inkless is a trademark (TM, never ®). Use it as a brand, never as a word:
  "Inkless, a nightly journal", never "go inkless". The wordmark and the
  footer carry TM. No "available now" claims while sign-up is invite-only.
- The page is in search since 2026-12-14 (served at www.inkless.page, the
  canonical). Don't put `noindex` back without a reason.
- Colours and `paper-grain.png` match the app's look; keep them in step.

## Run and publish

- Preview: `python3 -m http.server 4310` here, then http://127.0.0.1:4310.
- Published by GitHub Pages from `main` (root). A push to `main` deploys.
