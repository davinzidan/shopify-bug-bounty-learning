# Shopify HackerOne Scope Review

Program page: https://hackerone.com/shopify

Review date: 2026-07-01

## Program Metadata Observed

- Program: Shopify
- Platform: HackerOne
- Program highlights observed: Gold Standard Safe Harbor, Platform Standards, Collaboration Enabled, Includes Retesting
- Rewards summary last updated: February 11, 2026
- Scope tab last updated: June 6, 2026
- Scope rows observed: 30

## In-Scope / Eligible Examples Observed

| Asset | Type | Max Severity | Bounty | Notes |
| --- | --- | --- | --- | --- |
| `your-store.myshopify.com` | Domain | Critical | Eligible | Researcher-created development store hosted at `*.myshopify.com` |
| `shopify.plus` | Domain | Critical | Eligible | Core environment |
| Shopify Mobile Applications | Other | Critical | Eligible | Third-party services require proof of Shopify user impact |
| `shop.app` | Domain | Critical | Eligible | Core environment |
| `partners.shopify.com` | Domain | Critical | Eligible | Core environment |
| Authentication & ATO | Other | Critical | Eligible | High-risk area; not tested in this project |
| `arrive-server.shopifycloud.com` | Domain | Critical | Eligible | Core environment |
| `admin.shopify.com` | Domain | Critical | Eligible | Core environment; not tested |
| `accounts.shopify.com` | Domain | Critical | Eligible | Core environment; not tested |
| `*.shopifycs.com` | Wildcard | Critical | Eligible | Credit card data handling service; do not test payment/PCI workflows as a beginner |
| `*.pci.shopifyinc.com` | Wildcard | Critical | Eligible | PCI-related; not tested |
| Shopify Developed Apps | Other | Medium | Eligible | Shopify-developed apps and sales channels |
| `linkpop.com` | Domain | Medium | Eligible | Non-core |
| `https://github.com/Shopify/*` | Source code | Medium | Eligible | Public repositories under Shopify organization |
| `*.shopifykloud.com` | Wildcard | Medium | Eligible | May include test/third-party apps; ask Shopify if unsure |
| `*.shopifycloud.com` | Wildcard | Medium | Eligible | May include dev/test/third-party apps; ask Shopify if unsure |
| `*.shopify.io` | Wildcard | Medium | Eligible | May include test/third-party apps; ask Shopify if unsure |
| `*.shopify.com` | Wildcard | Medium | Eligible | Reviewed case by case; third-party services need impact on `.myshopify.com` users |

## In-Scope But Ineligible / High-Caution Examples

| Asset / Category | Notes |
| --- | --- |
| Shopify Third Party Store | Only shops created by the researcher may be tested; listed ineligible |
| Shopify Third Party Apps | Report to responsible developer first unless response is unsatisfactory; listed ineligible |

## Out-of-Scope / Ineligible Examples Observed

| Asset / Category | Notes |
| --- | --- |
| `supplier-portal.shopifycloud.com` | Includes invoice-related domains |
| Other | Out of scope catch-all |
| `livechat.shopify.com` | Contacting Shopify Support about HackerOne reports is not allowed |
| `investors.shopify.com` | Operated by a third party |
| `community.shopify.dev` | Third-party service; do not test |
| `community.shopify.com` | Third-party service; do not test |
| `cdn.shopify.com` | Merchant file upload is intended functionality |
| `academy.shopify.com` | Operated by a third party |
| `*.email.shopify.com` | Operated by a third party |

## Beginner Decision

For this project:

- Do not run scanners against Shopify.
- Do not test `admin.shopify.com`, `accounts.shopify.com`, partner flows, mobile apps, payment/PCI services, checkout, or store creation.
- Do not test third-party stores or apps.
- Do not test support, investor, community, CDN, academy, or email assets.
- Only observe the public Shopify homepage using normal browser behavior.
- Stop after documentation and public-page observation.
