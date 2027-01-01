# night-ink: the landing page

The public page for Inkless, a nightly journal. ("Night ink" was its working
title; the repo keeps the name.) One `index.html`, no build step. Private
context lives in Shane's vault, in the stub note
`Hobbies & Projects/Night Ink Waitlist.md`, never in this public repo.

## How it works

- Every button is a plain link to `https://app.inkless.page/signup`. No form,
  no scripts from anyone else, no source tracking.
- Terms, Privacy, Refunds and Health data live in the app
  (`app.inkless.page/terms` and so on). This page links to them, each by its own
  name, and never carries its own copy.
- `NAME`, at the bottom of `index.html`, is the product's name. Renaming =
  change it plus the `<title>` and footer.
- It was a waitlist until sign-up opened; that version is in the history.

## Rules

- This repo is public. Nothing private goes in it: no name strategy, no legal
  or business notes, no real journal content.
- Never "Bullet Journal" or "BuJo" anywhere: they're registered trademarks of
  their owner. Describe the method ("the paper-notebook method").
- The ritual card is drawn in HTML with example content, never a screenshot.
- Claims must be true of the shipped app. The apps are "on the way"; never give a date for them.
- Inkless is a trademark (TM, never ®). Use it as a brand, never as a word:
  "Inkless, a nightly journal", never "go inkless". The wordmark and the
  footer carry TM.
- The page is in search since 2026-12-14 (served at www.inkless.page, the
  canonical). Don't put `noindex` back without a reason.
- Colours and `paper-grain.png` match the app's look; keep them in step.

## Run and publish

- Preview: `python3 -m http.server 4310` here, then http://127.0.0.1:4310.
- Published by GitHub Pages from `main` (root). A push to `main` deploys.
