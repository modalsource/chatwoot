# Nurtigo Chatwoot build

Branch `nurtigo/v4.20.1` = upstream tag `v4.20.1` (EE, like `chatwoot/chatwoot:v4.20.1`) + Nurtigo patches.

## Patches

- `fix(attachments)`: the website widget rejects active content (`image/svg+xml`, `text/html`,
  `application/xhtml+xml` and the extensions svg/svgz/html/htm/xhtml/shtml) whatever the declared
  type. Reason: attacker uploads hosted on chat.activtrades.nurtigo.io got the domain blacklisted (04/12/2026).
  Spec: `spec/models/attachment_spec.rb`, "active content validation on the website widget".

- `fix(deps)`: rack 3.2.9, rack-protection 4.2.2, websocket-driver 0.9.2, websocket-extensions 0.3.0, oauth2 2.1.0
  (Trivy CRITICAL/HIGH in upstream v4.20.1). Pre-existing spec failures, same on upstream: 2 in
  `spec/controllers/devise/omniauth_callbacks_controller_spec.rb` (#omniauth_sucess).
- `fix(deps)`: image_processing 2.2.2. With `variant_processor :vips`, ActiveStorage 8.0.5.2 does not validate
  transformation names, so 1.12.2 dispatches any method named in a (signed) variation key, e.g. `instance_eval`
  (verified locally). The key is signed with SECRET_KEY_BASE: keep it out of the repo.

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
