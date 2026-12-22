# platform-limits-tests

Structural guards on the Cloudflare per-account limits the fleet deploys under

Verification suite for `platform-limits`.

A verify-only component: its lane runs this suite on every plan that includes it. Nothing deploys from here — a red lane blocks the convergence, which is the point.

## Depended on by

- (none)
