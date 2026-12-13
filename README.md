# Family Guardrail — update binaries

Public (or shared) **binary-only** channel for Family Guardian in-app updates.

- **No source code** lives here.
- Release assets are `parent.apk`, `child.apk`, and `windows.zip`.
- Clients download them from release URLs listed in  
  `https://family-guardrail-mh.web.app/updates/version.json`  
  (Firebase Hosting holds only that signed JSON on Spark).

## Current release

Tag **v1.1.0** — see [Releases](https://github.com/mhussain0077/family-guardrail-updates/releases).

Asset URLs look like:

`https://github.com/mhussain0077/family-guardrail-updates/releases/download/v1.1.0/parent.apk`

## Publishing

From the private source repo, with a PAT that can write releases here (`UPDATES_REPO_TOKEN`):

```bash
export FG_UPDATE_SIGNING_KEY=/path/to/update-signing-private.pem
export UPDATES_REPO=mhussain0077/family-guardrail-updates
export UPDATES_REPO_TOKEN=ghp_...
scripts/publish-update.sh parent.apk child.apk windows.zip
```

That uploads the three assets to a GitHub Release and writes a signed `version.json` for Firebase Hosting.
