# Stalwart configuration (`stalwart-configs`)

This base holds the Stalwart server settings shared by all Thundermail
deployments, and the Job that applies them. Changes do **not** ship through the
main `tb-<env>-thundermail` Argo CD Applications that deploy the rest of the
repo on merge. Kargo promotes them, using the `tb-stalwart-configs` project in
platform-infrastructure. See [How Deployments Work](../../docs/deployments.md)
for how the two paths compare.

> **Stalwart 0.16.x only.** The template's object model (`'@type'`
> upsert/reconcile documents) and the `stalwart-cli` `apply`/`create action/...`
> commands the Job uses are written for Stalwart 0.16.x. Every deployment
> currently runs 0.16.x (`stalwartlabs/stalwart:v0.16` in
> `bases/stalwart-mail`, pinned to `v0.16.27` on tb-stage and tb-prod). Before
> upgrading any deployment past 0.16.x, check the template, the Job, and the
> `ghcr.io/stalwartlabs/cli` image against the new release. Expect to change
> them.

For how the pipeline itself works (the Kargo Project, Warehouses, Stages, the
render PromotionTask, and how to add a target), see the platform-infrastructure
README:
[`argocd/kargo/tb-stalwart-configs/README.md`](https://github.com/thunderbird/platform-infrastructure/blob/main/argocd/kargo/tb-stalwart-configs/README.md).

## What's in this directory

| File | Purpose |
| --- | --- |
| `config/stalwart-config-base-tpl.yaml` | Multi-document template of Stalwart objects (`'@type': upsert`, `object: ...`). It holds `__PLACEHOLDER__` tokens that are filled from each overlay's values. |
| `job.yaml` | `stalwart-config-apply`, an Argo CD `Sync` hook Job (sync wave 2). It renders the template, dry-runs it, applies it, then reloads TLS certificates and settings. |
| `kustomization.yaml` | Generates the immutable `stalwart-config-base-tpl` ConfigMap and includes the Job. Overlays set the namespace. |

Each deployment has its own overlay, which adds the `stalwart-config-values`
ConfigMap (`config/values.yaml`) and any per-environment resources:

| Target | Overlay | Kargo Stage | Freight before merge? | Promotion |
| --- | --- | --- | --- | --- |
| tb-dev | `overlays/tb-dev/stalwart-configs` | `deploy-thundermail-alpha-tb-dev01` | Yes (PR open/update) | Automatic |
| tb-stage | `overlays/tb-stage-thundermail/stalwart-configs` | `deploy-thundermail-beta-tb-stage01` | No, merge only | Automatic |
| tb-prod | `overlays/tb-prod/stalwart-configs` | `deploy-thundermail-tb-prod01` | No, merge only | **Manual** in Kargo |

## How a change reaches a cluster

1. Open a PR in this repo that changes `bases/stalwart-configs/**` or
   `overlays/**/stalwart-configs/**`. The PR must come from a branch in this
   repo. Fork PRs get a read-only token, so they publish nothing.
2. The `Stalwart configuration preview` workflow
   (`.github/workflows/stalwart-config-preview.yaml`) runs `kustomize build` on
   each affected overlay. It fails if any `${VAR}` placeholder is left. Then it
   copies just the overlay and `bases/stalwart-configs` into that target's
   preview branch, `env/<target>-thundermail-stalwart-configs-preview`:
   - **PR opened, updated, or reopened:** only **tb-dev** is updated, so you can
     test the change in dev before review.
   - **PR merged:** every affected target is updated. A change under
     `bases/stalwart-configs/` affects all targets. An overlay change affects
     only its own target.
   - **PR closed without merging:** tb-dev's preview branch is restored from the
     PR base.
3. Each target's Kargo Warehouse watches its preview branch and creates Freight.
   tb-dev and tb-stage promote it automatically, so you don't need to do
   anything for them. tb-prod must be promoted by hand. See
   [Promoting to production](#promoting-to-production).
4. Promotion runs `kustomize build` on the overlay and writes the output to the
   rendered branch `env/<target>-thundermail-stalwart-configs`. It then syncs
   the `<target>-thundermail-stalwart-configs` Argo CD Application.
5. The sync runs the `stalwart-config-apply` Job, which applies the settings to
   the running Stalwart through `https://stalwart-admin:443`.

### Promoting to production

Kargo doesn't enforce an order between environments. Prod Freight comes
straight from the prod preview branch, so you can promote prod before stage
has applied or been checked. An overlay change only affects its own
environment. A change in this base reaches all three: dev at PR time, then
stage and prod Freight from the same merge. If the change affects stage too,
check it there before you promote prod.

After your PR merges:

1. Open the Kargo project:
   <https://kargo.pi.thunderbird.net/project/tb-stalwart-configs>
2. On the Production stage (`deploy-thundermail-tb-prod01`), click
   **Promote** and select the new Freight.

The dev (`deploy-thundermail-alpha-tb-dev01`) and stage
(`deploy-thundermail-beta-tb-stage01`) stages promote automatically. Don't
promote them by hand.

Only one PR preview at a time is supported. Each new PR event overwrites the
tb-dev preview branch, so coordinate if two people are testing Stalwart config
in dev at once.

### Re-running the dev deploy

To redeploy your PR's config to tb-dev, re-run the `Stalwart configuration
preview` workflow run for your PR in GitHub Actions. You might need this, for
example, after someone else's PR has overwritten the dev preview branch. The
run writes your PR's config back to
`env/tb-dev-thundermail-stalwart-configs-preview`. Kargo creates new Freight
and auto-promotes it to dev.

The workflow only commits when the preview branch differs from your PR. If the
branch already holds exactly your config, the re-run logs `Preview branch
already contains the selected configuration.` and nothing is redeployed. To
re-apply identical config, promote the existing Freight again on the dev stage
in [Kargo](https://kargo.pi.thunderbird.net/project/tb-stalwart-configs).

Do not push to the `env/*-stalwart-configs-preview` or
`env/*-stalwart-configs` branches by hand. The workflow and Kargo own them.

## What the apply Job does

All steps run in order as init containers, in one Pod:

1. **`render-config`** (yq): checks that `dnsManagement` is `Manual` or
   `Automatic`. Then it replaces every `__PLACEHOLDER__` in the template with a
   value from `values.yaml` or a mounted Secret, and writes NDJSON to an
   `emptyDir`. It fails if any placeholder is left unrendered.
2. **`validate`**: `stalwart-cli apply --dry-run`.
3. **`apply`**: `stalwart-cli apply`.
4. **`reload-tls-certificates`**: `create action/ReloadTlsCertificates`.
5. **`reload-settings`** (main container): `create action/ReloadSettings`.

Some objects are included only when a value turns them on:

| Object(s) | Included when |
| --- | --- |
| `DataRetention` | `dataRetention` is set |
| `SpamSettings`, `SpamTag`, `SpamRule` | `spamPolicy` is set |
| `DnsServer` (upsert) and `Domain` automatic DNS | `dnsManagement: Automatic`. Otherwise the empty `DnsServer` reconcile document is kept, which removes any DNS servers, and `Domain` DNS management is forced to `Manual`. |
| `WebHook` | `webhookURL` is set |

The Job reads these Secrets in the target namespace. Their values never go into
Git or the rendered branch:

| Secret | Used for | Required |
| --- | --- | --- |
| `stalwart-recovery-admin` | `STALWART_USER`, `STALWART_PASSWORD` for the CLI | Yes |
| `ssl-certificate` | `tls.crt` and `tls.key` → `__TLS_CERTIFICATE__` and `__TLS_PRIVATE_KEY__` | Yes |
| `stalwart-cloudflare-api-token` | `__CLOUDFLARE_API_TOKEN__` when `dnsManagement: Automatic` | Optional |
| `stalwart-webhook-secret` | `__WEBHOOK_SECRET__` when `webhookURL` is set | Optional |

The completed Job stays in the cluster until the next sync replaces it, so you
can check its logs there:

```sh
kubectl -n thundermail logs job/stalwart-config-apply --all-containers
```

## Making common changes

**Change a setting for every deployment:** edit
`config/stalwart-config-base-tpl.yaml`. Merging updates all three preview
branches, so prod will have Freight waiting for
[promotion](#promoting-to-production).

**Change a setting for one deployment:** edit that overlay's
`config/values.yaml`, if the value is already a placeholder.

**Add a new per-environment value:**

1. Use a new `__MY_VALUE__` token in the template.
2. Add a matching `sub(...)` (for strings and keys) or an assignment (for whole
   values) to the yq expression in `job.yaml`.
3. Add `myValue` to **every** overlay's `values.yaml`. Check that every overlay
   supplies it; a missing value can replace the token with `null`, which the
   `unrendered placeholder` check does not catch.

**Pin a Stalwart CLI version for one deployment:** use the commented `images:`
block in the overlay's `kustomization.yaml`. The image name must stay
`ghcr.io/stalwartlabs/cli`.

**Check locally before opening a PR:**

```sh
kustomize build overlays/tb-dev/stalwart-configs > /dev/null
kustomize build overlays/tb-stage-thundermail/stalwart-configs > /dev/null
kustomize build overlays/tb-prod/stalwart-configs > /dev/null
```
