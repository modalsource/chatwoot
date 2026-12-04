# Nurtigo Chatwoot build

Branch `nurtigo/v4.20.1` = upstream tag `v4.20.1` (EE, like `chatwoot/chatwoot:v4.20.1`) + Nurtigo patches.

## Patches

- `fix(attachments)`: the website widget rejects active content (`image/svg+xml`, `text/html`,
  `application/xhtml+xml` and the extensions svg/svgz/html/htm/xhtml/shtml) whatever the declared
  type. Reason: attacker uploads hosted on chat.activtrades.nurtigo.io got the domain blacklisted (04/12/2026).
  Spec: `spec/models/attachment_spec.rb`, "active content validation on the website widget".

## Publish

`.github/workflows/nurtigo-publish.yml`: spec -> amd64 build + Trivy gate -> amd64/arm64 push to
`ghcr.io/modalsource/chatwoot:<tag>`.

```bash
git tag nurtigo-v4.20.1-r1 && git push origin nurtigo-v4.20.1-r1   # publishes v4.20.1-r1
```

Use only `nurtigo-v*` tags: plain `v*` tags fire upstream's `publish_*_docker` workflows.

## Local scan

```bash
IMAGE_SRC=docker SBOM=1 ./nurtigo/scripts/scan.sh chatwoot-scan:local   # reports in nurtigo/reports/
```

`scan.sh` and `summarize.mjs` come from `modalsource/n8n-container`.

## Rebase on a new upstream release

```bash
git fetch --depth 1 upstream tag vX.Y.Z && git checkout -b nurtigo/vX.Y.Z vX.Y.Z && git cherry-pick <patch commits>
```
