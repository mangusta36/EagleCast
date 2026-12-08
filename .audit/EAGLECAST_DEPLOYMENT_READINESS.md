# Deployment Readiness Checklist

- [x] Backup integrity verified.
- [x] Exactly two new articles and 18 SVG assets preserved.
- [x] Local 43-entry sitemap valid; all entries returned 200 locally.
- [x] Local internal graph corrected to zero broken links after replacing the invalid device-guide target.
- [x] Local Lighthouse targets passed.
- [x] 258 screenshots captured for 43 routes × 6 viewports using Chromium 147.
- [x] pnpm frozen-lockfile verification passed.
- [ ] Production deployment contains the two new articles; current production returns 404 for both.
- [ ] Critical dependency advisories remediated with a compatible pnpm update.
- [ ] URL-level GSC exports supplied and remediated.
- [ ] Complete production crawl completed without timeout.
- [ ] Production redirect two-hop apex HTTP chain normalized.

Status: NOT READY FOR DEPLOYMENT. Stop for supervisor review.
