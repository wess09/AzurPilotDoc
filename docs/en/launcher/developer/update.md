---
title: Update Pipelines & Mirrors
description: Launcher 3.x component bootstrap, core deploy scripts, Stable/Canary updates, mTLS payloads and mirror failover.
updated: 2026-12-03
---

# Update Pipelines & Mirrors

There are **three distinct processes**: deploying Git/ADB bootstrap components, updating the AzurPilot core, and updating the launcher itself.

## Components and core

The public `stable.json` manifest includes `runtime` schema 2 with Git/ADB component metadata and `deploy/**` bootstrap files. Components live under `.azurpilot/tools/`. **Deploy** only installs these bootstrap files.

**Start** uses embedded uv for Python 3.14.x, then deploy scripts to update the core, synchronize Python dependencies and build the WebUI. The deploy implementation uses `uv sync --no-dev --no-install-project` with mirror fallbacks; the old claim that it always runs `uv sync --frozen` is incorrect. Explicit **Repair** redownloads tools and rebuilds `.venv` while retaining user configuration.

## Stable, Canary and mirrors

The build-time `LAUNCHER_UPDATE_URL` selects the public manifest URL; `https://launcher-api.azurpilot.com/updata/stable.json` is a fallback. **The manifest does not require mTLS.** Non-GitHub payload downloads may present an embedded client identity and are checked with SHA-256.

`updateChannel` is `stable` (default) or `canary`. `updateSource` is `auto`, `official`, `github`, `cloudflare`, `cnb`, `gitcode` or `mirrorchyan`, and changes payload priority only. In Auto mode the launcher tries available URLs in this order: Cloudflare → CNB → GitCode → EdgeOne (official) → GitHub. HTTP 429 can trigger reduced concurrency and Retry-After backoff; partial transfers can resume.

Launcher checks for new versions periodically (roughly every 10 minutes). The manifest's runtime, stable launcher and Canary fields are independently updated.

See [First Run](/en/launcher/user/first-run) and [Build & Release](/en/launcher/developer/build-release).

## MirrorChyan update sources

On Launcher 3.1.3 or newer, open **Settings → Update download source**, choose **MirrorChyan (stable)** and enter your existing MirrorChyan CDK. This applies to stable launcher self-updates, not Canary. The launcher still checks the version and SHA-256 against its official manifest and tries other sources if the CDK is invalid, the quota is exhausted or the mirror lacks a matching package.
