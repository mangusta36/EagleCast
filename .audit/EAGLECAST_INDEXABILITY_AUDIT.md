# Indexability Audit

Local production build: Next 16.2.12, 51 generated Next routes, build passed. EagleCast route checks on isolated port 4130: all 43 sitemap content URLs returned 200, both new articles returned 200, and an unknown blog slug returned 404. The unknown route emits `noindex` through the existing not-found metadata, while intended articles emit canonical metadata and BlogPosting, BreadcrumbList and FAQPage JSON-LD. Production currently returns 404 for both new URLs because it has not received this local build.

Source grep found no unintended `noindex` on intended content routes and no `X-Robots-Tag` configuration. The one GSC noindex count cannot be mapped without the URL export. The local server initially tested on port 3100 was an unrelated existing Zenora process; those results are excluded from measurements.

Remaining P1: obtain URL Inspection for the one noindex row and all redirect/error rows, deploy only after dependency remediation, and re-crawl production. No claim of Google index recovery is made.
