# Security review — 2026-12-10

This updates the existing security PR. These changes have not been merged into the default branch. OSV advisory ranges were matched locally against lockfiles; no dependency inventory was uploaded to npm. Counts are advisory matches per package path, including development dependencies, not unique CVEs. High/moderate/low findings remain.

## angular-beginners

Critical matches: 2 → 0. Remaining counts: {"HIGH": 121, "MODERATE": 148, "LOW": 13}.
Updates: cross-spawn, websocket-driver, tar.

- Resolved `cross-spawn` match: https://github.com/advisories/GHSA-ghv9-86vm-4v8m
- Resolved `websocket-driver` match: https://github.com/advisories/GHSA-v36f-rjg3-3v46

Build result: `{   "project": "angular-beginners",   "manifest_sha256": "a4ae9544daa89e7dba13080325b458cd97b5c0ded84c8509482e90e1822c3b87",   "lock_sha256": "3eda403b466454830efd2a14fd847559b899d608ea71f7fb90e017058770a21f",   "install_exit": 0,   "build_exit": 0 }`.

Validation uses npm installs with --ignore-scripts --legacy-peer-deps --no-audit. Legacy web builds use Node.js 24 and NODE_OPTIONS=--openssl-legacy-provider. Private applications are tested without publishing inventory data. Browser E2E, signed native releases and real external email/API delivery are not certified.
