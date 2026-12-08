# Historical SEO Regression

Git history was inspected through 2026-12-07. The principal EagleCast migration is commit `69c1950` dated 2026-09-18 12:45 -0400. It removed legacy commerce routes/components, changed sitemap and metadata architecture, added permanent redirects, and converted image assets. This is temporally after the 2026-09-13 to 15 GSC step, so it cannot explain that earlier step. It plausibly relates to later URL coverage changes, but the aggregate export cannot prove causation.

There are no EagleCast commits in the 2026-10-22 to 23 or 2026-11-06 to 16 windows. Later commits in the repository belong to other projects despite being reachable in the repository history. No source evidence establishes a deployment in those windows. The October step therefore remains an unresolved deployment/GSC correlation, not a confirmed regression.

The migration did remove `/checkout`, `/product/[slug]`, and `/shop` page implementations while adding permanent redirects for legacy commerce paths. That is a known architectural change, not proof that any reported GSC URL was one of those paths. See redirect and 404 audits.
