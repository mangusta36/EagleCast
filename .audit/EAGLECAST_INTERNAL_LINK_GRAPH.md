# Internal-Link Graph

Final local crawl target: `http://127.0.0.1:4131`. Scope: 43 sitemap content URLs, normalized internal `href` paths, fragment/query removed.

- Internal link instances: 1,055.
- Unique source-to-destination edges: 1,055.
- Broken internal links: 0.
- Redirecting internal links: 0.
- Intended indexable orphan pages: 0.
- Maximum click depth from `/`: 2.
- New picture article contextual incoming edges: service-status article plus relevant new/article graph edges.
- New accessibility article contextual incoming edge: existing Apple setup article.
- Rendered branded homepage anchors: one `EagleCast TV` to `/` in each new article.

The one invalid `/blog/iptv-streaming-device` target found in the first local crawl was corrected to `/blog/best-devices-for-iptv`. The retained machine-readable crawl is `/tmp/opencode/eaglecast-final-local-crawl.json`; this report excludes header, footer, breadcrumb, TOC and repeated related-card links from the new-article contextual-link counts, while the total graph intentionally measures all internal anchors.
