# Shopify Bug Bounty Learning Journal

This repository is a responsible learning project for understanding Shopify's public HackerOne bug bounty workflow, scope review, and safe browser-only observation.

## Important Safety Rule

No active testing was performed against Shopify. This project does not include scanning, fuzzing, request replay, request modification, exploit attempts, account abuse, payment testing, checkout testing, or private data access.

Program page:

- https://hackerone.com/shopify

## Learning Goal

- Practice reading a real public bug bounty scope.
- Separate eligible and ineligible assets.
- Build a safe target-decision workflow before touching a live site.
- Observe a public ecommerce landing page using only normal browser behavior.
- Document evidence, limitations, and stopping boundaries clearly.

## Repository Contents

- `REPORT.md` - GitHub-ready report summary.
- `scope-review.md` - Shopify HackerOne scope notes captured on 2026-07-01.
- `safe-testing-plan.md` - Conservative beginner-safe workflow.
- `target-decision-shopify-public-homepage.md` - Target decision before public site observation.
- `site-observation-log.md` - Browser-only observation notes.
- `screenshots/README.md` - Screenshot evidence guide.
- `portfolio/project-card.md` - Portfolio project card text.
- `linkedin/linkedin-post.md` - LinkedIn post draft.
- `assets/shopify-bug-bounty-learning-cover.png` - Safe generated cover image.

## Current Decision

Stop live Shopify observation here. The activity is complete as a learning artifact:

- Scope reviewed.
- Public homepage observed.
- No forms submitted.
- No sign-up flow tested.
- No partner/store/admin area tested.
- No scanners or automated tools used.
- No vulnerability identified.

## Findings Summary

| ID | Finding | Severity | Status |
| --- | --- | --- | --- |
| OBS-001 | Shopify HackerOne scope reviewed before observation | Informational | Documented |
| OBS-002 | Public Shopify homepage observed with browser-only methods | Informational | Documented |
| OBS-003 | Clear stopping boundaries documented before testing | Informational | Documented |

No reportable vulnerability was identified.

Read the full report: [`REPORT.md`](REPORT.md)

## Disclaimer

This project is an independent educational portfolio artifact. It is not affiliated with, endorsed by, or sponsored by Shopify or HackerOne.
