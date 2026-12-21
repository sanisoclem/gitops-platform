# Storage

- democratic-csi's `freenas-api-iscsi` drivers call TrueNAS's REST API, which TrueNAS deprecated in 25.04 and removes in 26/27; they raise its "deprecated REST API" alert. Upstream's WebSocket rewrite (`:next`) works only with TrueNAS 26+, and `:latest` will move to it, so `DEMOCRATIC_CSI_DRIVER` pins the image by digest and Renovate skips it. Switch to the WebSocket build in the same change that upgrades TrueNAS.
- `services/iscsi-recovery-timeout.yaml` raises every iSCSI session's recovery timeout from 120 s to an hour, so a NAS reboot stalls writes instead of failing them. A failed write makes ext4 abort its journal, and the volume stays read-only (`emergency_ro`) until its pod restarts. Talos has no `iscsid.conf` and writes machine files only under `/var`, so the timeout is set through sysfs.

# Versions

Every version is in `versions/versions.env`: charts, Git sources, images, CI tools and Node. A `# renovate:` line above each one tells Renovate where to look it up, and `depType=chart` marks the charts whose values the update bot fetches. Manifests carry `placeholder` for a chart's `targetRevision` and for an image tag, and `versions/kustomization.yaml` fills them in, so a new chart or image needs a replacement there. Container matchers are anchored (`[name=^seed$]`): kustomize reads `[name=seed]` as a pattern, which also sets a `seed-db` sidecar. A container added by a kustomization's own patch needs its replacement in that kustomization (see `infra/multus`), because components run before the parent's patches. A replacement that matches nothing is silent, so `ci/render` fails on any placeholder left in this repo's own manifests. `KUBERNETES` follows the cluster, which homelab upgrades, so it has no `# renovate:` line.

Two kinds of version stay where they are. Multus's manifest URL and image tag stay in `infra/multus/kustomization.yaml`, since kustomize cannot fill a resource URL. GitHub Actions versions stay in the workflow, since `uses:` takes no variables.

# Updates

`.github/workflows/update-bot.yml` runs weekly, like gitops-home's: Renovate reports in local mode, an opencode agent on DeepSeek applies the updates to `versions/versions.env`, and one PR labelled `update-bot` comes out.
