# Family Guardrail — update binaries

**Binary-only** channel for Family Guardian in-app updates (no source).

This repository should stay **Public** so child devices can download release assets without auth.

## How it works

1. Release assets: `parent.apk`, `child.apk`, `windows.zip` on a version tag (e.g. `v1.1.0`).
2. Signed manifest (Firebase Hosting, Spark-compatible JSON only):  
   `https://family-guardrail-mh.web.app/updates/version.json`  
   Each component URL points at  
   `https://github.com/mhussain0077/family-guardrail-updates/releases/download/<tag>/<file>`.

## Current release

- Tag: **[v1.1.0](https://github.com/mhussain0077/family-guardrail-updates/releases/tag/v1.1.0)**
- Assets:
  - https://github.com/mhussain0077/family-guardrail-updates/releases/download/v1.1.0/parent.apk
  - https://github.com/mhussain0077/family-guardrail-updates/releases/download/v1.1.0/child.apk
  - https://github.com/mhussain0077/family-guardrail-updates/releases/download/v1.1.0/windows.zip

## Publishing

From the private source repo:

```bash
export FG_UPDATE_SIGNING_KEY=/path/to/update-signing-private.pem
export UPDATES_REPO_TOKEN=ghp_...   # write releases here
export FG_DEPLOY_HOSTING=1          # optional: deploy version.json to Firebase Hosting
scripts/publish-update.sh parent.apk child.apk windows.zip
```
