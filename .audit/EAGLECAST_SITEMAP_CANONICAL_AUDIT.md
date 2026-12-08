# Sitemap and Canonical Audit

Source `app/sitemap.ts` builds absolute URLs from `https://www.eaglecastv.online`, includes 15 static routes, 3 tutorials, and all 25 blog posts after remediation: 43 intended content URLs. Local XML was valid and every one of the 43 entries returned HTTP 200 with a self canonical and no unintended robots restriction. Blog lastmod values come from `updatedAt`; static routes have no source last-modified date and therefore do not receive invented dates. The two new article URLs are included through `blogPosts`. Production currently exposes 41 entries, exactly the local inventory minus the two not-yet-deployed articles.

`app/robots.ts` allows `/*` and points to `https://www.eaglecastv.online/sitemap.xml`. `lib/seo.ts` emits self-referencing canonicals; root is normalized with a terminal slash and non-root paths without one. New route HTML on port 4130 contained the expected canonical. Production sitemap returned 200 application/xml with 41 entries. A complete production URL-by-URL crawl remains unavailable after later controlled requests timed out.

Legacy redirects are permanent and target relevant destinations where known. Internal contextual links added in this change point directly to final paths. Host/protocol redirects remain deployment-level behavior and require live header verification.
