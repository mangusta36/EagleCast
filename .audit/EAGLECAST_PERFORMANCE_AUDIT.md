# Performance Audit

The optimized local build completed successfully with Next 16.2.12/Turbopack. Lighthouse 13.7.0 completed 36 sequential local runs across six representative routes and mobile/desktop profiles. Mobile medians: Performance 98, Accessibility 96, Best Practices 100, SEO 100, LCP 1,596 ms, TBT 165 ms, CLS 0, bytes 341,319. Desktop medians: Performance 100, Accessibility 96, Best Practices 100, SEO 100, LCP 532 ms, TBT 11 ms, CLS 0, bytes 383,305. These are lab results, not field CWV; full detail is in `EAGLECAST_LIGHTHOUSE_AUDIT.md`.

Required follow-up: run three sequential Lighthouse mobile and desktop passes against the isolated EagleCast server or deployed preview, record versions and throttling, and retain JSON reports.
