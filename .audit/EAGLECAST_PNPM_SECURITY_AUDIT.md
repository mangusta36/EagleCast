# pnpm Security Audit

Final audit date: 2026-12-07. Package manager: pnpm 11.18.0. The executable is installed at `/home/mangusta/.npm-global/bin/pnpm` because the system Node 24 Corepack shim crashes before starting pnpm.

## Remediation

- `next`: 16.2.12 -> 16.5.1.
- `eslint-config-next`: 16.2.12 -> 16.5.1.
- `zod`: 4.4.3 -> 4.6.7.
- Transitive patched floors are enforced through pnpm overrides, including PostCSS, sharp, nanoid, source-map-js, js-yaml, brace-expansion, minimatch, and cross-spawn.
- `pnpm install` completed successfully with pnpm 11.18.0.

## Fresh results

- `pnpm audit --prod --json`: 0 critical, 0 high, 0 moderate, 0 low.
- `pnpm audit --json`: 0 critical, 0 high, 0 moderate, 0 low.
- Installed production path includes `next@16.5.1`, `postcss@8.5.23`, `sharp@0.35.6`, `nanoid@3.3.20`, `source-map-js@1.3.0`, and `zod@4.6.7`.
