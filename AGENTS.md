# AGENTS.md

This is `consigai/drachtio-server`, Consig's fork of `drachtio/drachtio-server`. Upstream's own docs (`README.md`, `docs/`) still apply; this file covers only what is different here.

## Branches

- `main` tracks upstream and is not what Consig runs.
- `consig-0.9.3-fix1` is the Consig branch. Pushing any `consig-*` branch runs `.github/workflows/consig.yml`, which builds and publishes the image to ECR. That publishes only; no service changes.
- The image reaches a cluster through a pin in `consigai/consig-cdk-jam` (`cdk/app.py`, the `sbc/drachtio` and `fs/drachtio` entries), changed by pull request into its `dev`. Those pins use the commit SHA as the image tag (currently `af6e3ac...`).

## sofia-sip is a submodule, and Consig uses its own fork

- `deps/sofia-sip` is the C SIP stack. Upstream points it at `davehorton/sofia-sip`; on `consig-0.9.3-fix1` it points at `consigai/sofia-sip`, branch `fix/tport-stall-on-crlf-keepalive-v2`. Check `.gitmodules` before assuming which one you have, and run `git submodule update --init --recursive` after switching branches.
- Why: upstream sofia-sip mishandled CRLF keep-alives that arrive in the same TCP segment as SIP data (more than 8 bytes): they skipped the whitespace-stripping loop, corrupted the parser and stalled the transport for good. Carriers that keep persistent TCP connections with CRLF keep-alives (RFC 5626) hit it. The fix is on that `consigai/sofia-sip` branch; commit `af6e3ac` here moves the submodule to it.
- A sofia-sip change is two pull requests: one in `consigai/sofia-sip`, then a submodule bump here on a `consig-*` branch.
