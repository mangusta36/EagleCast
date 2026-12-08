# Production Connectivity Findings

Checks run 2026-12-07 with low-concurrency curl requests. DNS resolved `www.eaglecastv.online` to Vercel `64.29.17.1` and the apex to `216.198.79.1`. HTTPS certificate negotiation succeeded. Preferred `https://www.eaglecastv.online/` returned HTTP 200, `server: Vercel`, `x-vercel-cache: HIT`, HSTS, and a 0.99s time-to-first-byte / 1.46s total sample.

`https://eaglecastv.online/` returns one 308 to the preferred www HTTPS host. `http://www.eaglecastv.online/` returns one 308 to HTTPS www. `http://eaglecastv.online/` returns two hops: HTTP apex to HTTPS apex, then HTTPS apex to HTTPS www. This is a deployment/DNS normalization issue, not a source Next.js redirect loop.

`/robots.txt` returned 200 text/plain; `/sitemap.xml` returned 200 application/xml with 41 production entries; `/blog` returned 200. Production currently returns 404 for both new article URLs because the deployed Vercel build predates the local changes. Controlled sequential production crawling later encountered connection timeouts after initial successful requests, so a complete production route crawl is not claimed. No rate-limit response was observed in the initial headers; the later timeouts are recorded as production verification required.
