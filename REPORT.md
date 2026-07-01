# Shopify Bug Bounty Scope Review and Browser-Only Observation Report

Date: 2026-07-01

## Executive Summary

This project documents a beginner-safe review of Shopify's public HackerOne bug bounty scope and a browser-only observation of Shopify's public homepage.

No vulnerability was identified. No exploit attempt was performed. No scanner, fuzzing, request replay, request modification, checkout testing, admin testing, app testing, or transaction testing was used.

The goal was to practice responsible bug bounty process: scope validation, rules-of-engagement interpretation, safe target selection, evidence handling, and clear reporting.

## Authorization and Scope Basis

Shopify's public HackerOne program was reviewed on 2026-07-01. The Scope tab showed 30 assets and was listed as last updated on June 6, 2026.

Important scope notes observed:

- `your-store.myshopify.com` is in scope for researcher-created development stores.
- `shopify.plus`, `shop.app`, `partners.shopify.com`, `admin.shopify.com`, `accounts.shopify.com`, and several Shopify-controlled wildcard domains were listed as in scope with eligibility conditions.
- Shopify Third Party Store was listed as in scope but ineligible, with the note that only shops created by the researcher may be tested.
- Shopify Third Party Apps were listed as in scope but ineligible, with reports normally going to the responsible developer first.
- Several assets were explicitly out of scope or ineligible, including support chat, investor/community domains, CDN upload behavior, academy, and email-related third-party domains.

## Methodology

The methodology was intentionally limited:

1. Opened Shopify's public HackerOne page.
2. Captured the Scope tab and program highlights.
3. Documented in-scope and out-of-scope assets.
4. Selected only Shopify's public marketing homepage for passive observation.
5. Opened `https://www.shopify.com/`, which redirected to `https://www.shopify.com/in`.
6. Captured a public homepage screenshot.
7. Recorded visible public navigation and page structure.
8. Stopped before sign-up, login, store creation, checkout, payment, partner, admin, app, or merchant workflows.

## Tools Used

- Chrome browser
- Chrome page observation
- Markdown documentation
- Git

Tools intentionally not used against Shopify:

- Nmap
- Nikto
- Nuclei
- ffuf / dirsearch
- sqlmap
- Burp active scan / Intruder
- Automated crawling
- API probing

## Scope Review Summary

### Beginner-Safe Target Decision

This project did not choose an authenticated Shopify target. The only live page observed was the public Shopify homepage.

Reasoning:

- Development store testing requires creating and owning a development store.
- Admin, partner, app, checkout, and payment areas can create real operational impact.
- Wildcard Shopify infrastructure includes caution notes about third-party and test applications.
- A beginner-safe portfolio artifact should show scope discipline before live testing.

### In-Scope Examples Observed

| Asset | Type | Eligibility / Notes | Beginner Decision |
| --- | --- | --- | --- |
| `your-store.myshopify.com` | Domain | In scope, eligible, development store hosted at `*.myshopify.com` | Do not test until a researcher-owned dev store is created |
| `shopify.plus` | Domain | In scope, eligible | No active testing |
| Shopify Mobile Applications | Other | In scope, eligible, third-party services need Shopify user impact | No mobile testing |
| `shop.app` | Domain | In scope, eligible | No active testing |
| `partners.shopify.com` | Domain | In scope, eligible | No login or partner flow testing |
| `admin.shopify.com` | Domain | In scope, eligible | No admin testing |
| `accounts.shopify.com` | Domain | In scope, eligible | No auth testing |
| `*.shopifycs.com` | Wildcard | In scope, eligible, credit-card handling service | Do not test payment/PCI workflows |
| `*.shopify.com` | Wildcard | In scope, eligible, case-by-case bounty review | Public homepage observation only |

### Excluded / High-Caution Examples Observed

| Asset / Category | Scope Status | Notes |
| --- | --- | --- |
| Shopify Third Party Store | In scope, ineligible | Only test shops created by the researcher |
| Shopify Third Party Apps | In scope, ineligible | Report to responsible developer first unless response is unsatisfactory |
| `supplier-portal.shopifycloud.com` | Out of scope, ineligible | Includes invoice-related domains |
| `livechat.shopify.com` | Out of scope, ineligible | Do not contact support about reports |
| `investors.shopify.com` | Out of scope, ineligible | Operated by a third party |
| `community.shopify.dev` | Out of scope, ineligible | Third-party service; do not test |
| `community.shopify.com` | Out of scope, ineligible | Third-party service; do not test |
| `cdn.shopify.com` | Out of scope, ineligible | Merchant file upload behavior is intended functionality |
| `academy.shopify.com` | Out of scope, ineligible | Operated by a third party |
| `*.email.shopify.com` | Out of scope, ineligible | Operated by a third party |

## Public Homepage Observation

Observed target:

- `https://www.shopify.com/in`
- Page title: `Shopify: Your Commerce Platform to Sell Online & In Person - Shopify India`

Observed public navigation examples:

- Why Shopify
- Products
- Website Builder
- Themes
- Domains
- Customer Accounts
- Online
- Shop App
- Point of Sale
- Checkout
- Payments
- Analytics

No forms were submitted. No sign-up, login, payment, checkout, app installation, store creation, admin, partner, or account workflow was tested.

## Findings Summary

| ID | Finding | Severity | Status |
| --- | --- | --- | --- |
| OBS-001 | Scope reviewed before any live page observation | Informational | Documented |
| OBS-002 | Public homepage observed without interaction with sensitive workflows | Informational | Documented |
| OBS-003 | Ineligible and high-caution areas documented as stopping boundaries | Informational | Documented |

No reportable vulnerability was identified.

## Evidence Handling

Safe public image:

- `assets/shopify-bug-bounty-learning-cover.png`

Screenshots captured for the repository:

- `screenshots/01-hackerone-shopify-scope.png`
- `screenshots/02-shopify-public-homepage.png`
- `screenshots/03-hackerone-shopify-program-highlights.png`

Before public posting, avoid exposing browser state, login banners, account-specific details, or unnecessary address-bar data.

## Conclusion

This project is a responsible learning exercise. The activity ended after scope review and public homepage observation. No vulnerability should be submitted to Shopify from this activity.

## Disclaimer

This project is an independent educational portfolio artifact. It is not affiliated with, endorsed by, or sponsored by Shopify or HackerOne.
