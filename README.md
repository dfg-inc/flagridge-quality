# flagridge-quality

Independent Flagridge Quality **Skills** plugin. Distribution: **`flagridge-quality.zip`**.

The Quality **HTTP worker** lives in [`flagridge-runtime`](https://github.com/dfg-inc/flagridge-runtime), not here.

## Clone / develop

```bash
git clone https://github.com/dfg-inc/flagridge-quality.git
cd flagridge-quality
npm ci
npm run verify
```

## Install

[Releases](https://github.com/dfg-inc/flagridge-quality/releases): `flagridge-quality.zip` + `release-meta.json`.

Core via tracked `vendor/*.tgz`. Worker gates (`accept:quality-*`) live in **flagridge-runtime**.

## Release

This plugin's version is independent of Core, Runtime, and the other role plugins. `ecosystem.json` records it (`policy: independent`). Core pins change only when this plugin needs a newer Core: `node tools/scripts/set-ecosystem-version.mjs --vendor <core-version>`.

Tag `v$version` on GitLab first. After that tag pipeline passes, GitHub Actions publishes the ZIP.
