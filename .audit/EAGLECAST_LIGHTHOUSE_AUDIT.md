# Lighthouse Audit

Lighthouse 13.7.0 ran sequentially against the local production server at `http://127.0.0.1:4130`. Six representative routes were tested: home, pricing, devices article, blog listing, picture-quality article, and accessibility article. Three runs per route/profile were completed for 18 mobile and 18 desktop runs.

Median mobile results: Performance 98, Accessibility 96, Best Practices 100, SEO 100, LCP 1,596 ms, TBT 165 ms, CLS 0, transferred bytes 341,319, JavaScript transfer 169,739 bytes. Median desktop results: Performance 100, Accessibility 96, Best Practices 100, SEO 100, LCP 532 ms, TBT 11 ms, CLS 0, transferred bytes 383,305, JavaScript transfer 169,739 bytes.

These are lab measurements from a local production build, not real-user Core Web Vitals. All stated targets passed in this run.
