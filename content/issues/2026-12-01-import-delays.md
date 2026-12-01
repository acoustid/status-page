---
title: Delayed processing of submitted fingerprints
date: 2026-12-01 01:00:00
resolved: false
severity: disrupted
affected:
  - Import
section: issue
---

Fingerprints submitted since early on December 1 are taking longer than usual
to appear in the database. At the worst point, new submissions were waiting
around 17 hours before being processed. Nothing has been lost: every
submission is queued and will be processed.

We found and fixed the cause, and processing is now running several times
faster than before, so the queue is shrinking quickly.

- **20:00 UTC** — about 155,000 submissions waiting, about 12 hours behind,
  processing around 50,000 per hour. We expect to be caught up within about
  three hours.

Lookups and the website are not affected.
