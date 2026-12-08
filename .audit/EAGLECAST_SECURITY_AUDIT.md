# Security Audit

Source review confirms CSP, X-Content-Type-Options, Referrer-Policy and X-Frame-Options in `next.config.ts`; form action is restricted by CSP and JSON-LD escapes `<`. No public backup or audit report was added under `public`. pnpm frozen-lockfile verification passed. `pnpm audit --json` found 38 advisories and `pnpm audit --prod --json` found 33, including critical Next.js advisories; see `EAGLECAST_PNPM_SECURITY_AUDIT.md`. A compatible update was attempted but registry timeouts prevented package or lockfile changes. No forced fix was attempted.
