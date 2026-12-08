# Content Originality

Method: paragraph-level normalized 5-gram Jaccard comparison at threshold 0.80, run against all 25 rendered blog routes. The comparison used the primary article content through the related-guides boundary, excluded navigation/card boilerplate, and retained paragraphs of at least 20 words. It analyzed 819 paragraphs. Exact duplicate paragraph count: 0. Near-duplicate count at or above 0.80: 0. Within-article and cross-article comparisons both returned zero. Repeated introductions, conclusions and FAQ answers were manually reviewed for the two new articles; no unjustified repetition was found.

This is a local rendered-content comparison, not an internet-wide originality claim. The retained machine-readable result is `/tmp/opencode/eaglecast-originality-main.json`; rerun the method in CI if editorial volume grows.
