---
title: Delayed processing of submitted fingerprints
date: 2026-12-01 01:00:00
resolved: true
resolvedWhen: 2026-12-01 22:55:00
severity: disrupted
affected:
  - Import
section: issue
---

**Resolved.** The backlog cleared at around 22:55 UTC, and new submissions
are being processed as they arrive again. It peaked at around 219,000 queued
submissions, about 17 hours behind. Nothing was lost — every submission was
queued and has been processed.

Fingerprints submitted since early on December 1 took longer than usual to
appear in the database. We found and fixed the cause, after which processing
ran several times faster than before.

Progress during the evening:

- **22:30 UTC** — about 27,000 waiting. Expected to be caught up within the hour.
- **22:00 UTC** — about 57,000 waiting, about 6 hours behind.
- **21:30 UTC** — about 87,000 waiting, about 8 hours behind.
- **21:00 UTC** — about 116,000 waiting, about 9 hours behind.
- **20:30 UTC** — about 143,000 waiting, about 11 hours behind. Processing
  has sped up further, to around 90,000 per hour, but a burst of new
  submissions is slowing the catch-up a little. Still expected to finish
  later this evening.
- **20:00 UTC** — about 155,000 submissions waiting, about 12 hours behind,
  processing around 50,000 per hour. We expect to be caught up within about
  three hours.

Lookups and the website were not affected at any point.
